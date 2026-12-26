# Architecture — Break the Loop

Source of truth for technical decisions. Product scope lives in `PROJECT.md`.
Anything marked **Undecided** must be discussed before it is implemented.

## 1. Stack

| Layer | Choice | Reason |
|---|---|---|
| Language | TypeScript (server and web) | Catches data-shape mismatches between API and clients; carries into React Native. |
| Backend | Node.js + Express, JSON API only | One API serves web now and mobile in semester 2. The server never renders HTML. |
| Database | PostgreSQL via `pg`, plain SQL | Relational data; schema stays visible and explainable. No ORM. |
| Password hashing | `argon2` | Slow by design and handles salting, so we don't write that security code ourselves. |
| Request validation | `zod`, in routes | Checks incoming data at runtime, which TypeScript can't; one schema also gives the type. |
| Migrations | Numbered `.sql` files and our own small runner | Keeps a repeatable history of schema changes. Each file runs in a transaction; mistakes are fixed with a new file, not a rollback. |
| Web | React + Vite | Component model for forms and dashboard; same mental model as React Native. |
| Tree graphics | Three.js | Draws a stylised 3D tree, easier on older devices than a realistic one. |
| Workspaces | npm workspaces | Links `server/`, `web/` and `shared/`; built into npm. |
| Dev runner | `tsx` | Runs TypeScript in development without a build step. |
| Tests | Vitest | One test tool for both server and web. |
| Mobile (semester 2) | React Native (planned) | Reuses the API and TypeScript types. |

## 2. Repository Layout

```
server/   Express API, database access, scoring and suggestion engine
web/      React + Vite client
shared/   API types used by server and web (api.d.ts)
mobile/   added in semester 2
prototypes/  experiments, not production code
```

`shared/` holds type declarations only, no running code.

Server code is split by responsibility:

- **routes**: HTTP handling and input validation. No business logic.
- **services**: application logic (logging, dashboard stats, suggestions).
- **db**: SQL queries and migrations.
- **engine**: craving score and suggestion ranking as pure functions (data in, result out, no database access), so they can be unit-tested and explained.

## 3. Authentication

- Email + hashed password. Emails are trimmed and lowercased, and each can have only one account. Passwords need at least 12 characters, with at least one letter and one number.
- Set up saves nothing until its last step. The user, their baseline and their session are then created in one transaction.
- On login, the server creates a random session token, stored in a `sessions` table. It lasts 7 days from login.
- Web sends it as an httpOnly cookie; mobile will send it as a header. Same table, same check.
- Logging out or revoking a session deletes its row.
- Deleting an account deletes all of that user's data.
- Sending emails and resetting passwords wait for semester 2.

## 4. Data Model

Conventions: every table has `id` and `created_at`. User-owned tables have `user_id`. All times are `timestamptz`, stored in UTC. Days are counted in the user's own time zone, which is saved from the browser at signup, so past days don't move when they travel.

| Table | Purpose | Key columns |
|---|---|---|
| `users` | Accounts | `email`, `password_hash`, `name`, `time_zone`, `tree_seed`, `tree_version` (the last three set at signup) |
| `sessions` | Login sessions | `user_id`, `token_hash`, `expires_at` |
| `baselines` | Smoking baseline and goal, one row per change | `cigarettes_per_day`, `pack_price`, `cigarettes_per_pack`, `currency`, `goal_type` (`quit` / `reduce`), `quit_date` (nullable, the day the user plans to stop smoking), `target_per_day` (nullable) |
| `triggers` | Built-in and user-created triggers | `name`, `default_weight`, `category` (nullable), `parent_id` (nullable), `user_id` (nullable, empty for built-in) |
| `cravings` | An urge, whether or not the user smoked | `occurred_at`, `intensity` (1–10), `outcome` (`resisted` / `smoked` / null), `followed_up_at` (nullable), `notes` |
| `craving_triggers` | Triggers for a craving (many per craving) | `craving_id`, `trigger_id` |
| `cigarettes` | A cigarette actually smoked | `smoked_at`, `time_estimated`, `craving_id` (nullable), `trigger_id` (nullable), `notes` |
| `day_checkins` | The user's answer for a day with no logged cigarettes | `date`, `answer` (`smoke_free` / `smoked` / `unknown`), `cigarette_count` (nullable); one row per user and date |
| `suggestions` | Seeded coping strategies | `text`, `min_score`, `max_score` |
| `suggestion_triggers` | Triggers a suggestion addresses | `suggestion_id`, `trigger_id` |
| `suggestion_feedback` | Whether a shown suggestion helped | `suggestion_id`, `craving_id`, `score_at_time`, `helpful` |

Rules this model enforces:

- **Cravings and cigarettes are separate records, linked when one leads to the other.** Cigarette counts, spending, and smoke-free progress come from `cigarettes`, plus `day_checkins` for days answered later. Craving stats and `personal_factor` come only from `cravings`.
- **One urge = one craving row**, regardless of how many triggers it has.
- A cigarette's trigger and a craving's outcome are both optional, so quick logging stays fast.

### Craving follow-up

- A cigarette logged within 20 minutes of a craving is linked to it (the latest one, if several) and marks it `smoked`.
- After 20 minutes the app asks, in the app, how many cigarettes were smoked, pre-filled with the number already linked. If the user is away, it asks on their next visit. Real notifications wait for semester 2.
- The answer is the total for that craving: linked cigarettes are added or removed to match. When some must be removed, the ones marked `time_estimated` go first; if that isn't enough, the user picks which logged ones to remove. `0` means `resisted`; 1 or more means `smoked`.
- A logged cigarette gets the time it was logged. Cigarettes added by a follow-up answer get the craving's own time and are marked `time_estimated`. If the craving's 20 minutes cross midnight, the app asks which day they were smoked; the next day means its first minute.
- A craving counts once toward `personal_factor`, however many cigarettes followed it.
- No answer and no linked cigarette leaves the outcome empty.

### Cigarettes without a craving

A dismissible prompt below the account bubble offers to record what triggered the cigarette, saved in `cigarettes.trigger_id`. These do not affect `personal_factor`: only cravings can show both smoking and resisting.

### Days with no logged cigarettes

- A past day with no logged cigarette and no answer is unknown, even if it has a resisted craving. Today is never unknown: it counts from midnight with what is logged so far.
- On the next visit the app asks about unknown days, after any craving follow-ups. A long absence gets one answer for all its days: all smoke-free, smoked some, or don't remember. "Don't remember" is saved as `unknown`, so the app doesn't ask again.
- "Smoked some" also asks roughly how many a day. The number is saved on the day, not as `cigarettes` rows with invented times. If it is skipped, the day ends a smoke-free streak but is otherwise treated as unknown.
- Unknown days pause streaks and figs, and stay out of averages.
- A day's total is the larger of its logged cigarettes and its `cigarette_count`, so nothing is counted twice.
- Users can change their answer for a day later.

### Changing logs and baselines

- Users can delete a log or change its time, including the estimated time of a cigarette added by a follow-up answer. Totals, spending, `personal_factor` and the tree are calculated from the logs, never stored, so a correction updates all of them.
- Deleting a craving keeps its cigarettes, without the link.
- Changing the time of a craving or cigarette recalculates the links by the 20-minute rule. Cigarettes marked `time_estimated` instead stay linked to their craving and move with it, until the user gives them a time.
- If a craving loses its last linked cigarette through a correction, its outcome becomes empty again.
- Changing the price or goal adds a `baselines` row. Each day uses the latest row saved by the end of that day, so past spending and past days don't change.
- `cigarettes_per_day` is a whole number, 1 or more.
- A `quit` goal has no target, and its quit date is optional. A `reduce` goal has no quit date, and its target is a whole number from 1 to one below the baseline. Someone who smokes 1 a day can only choose `quit`.

## 5. Craving Severity Score

Hidden from the user and calculated when a craving is logged. Built from three inputs:

1. **Reported intensity (1–10)**: rated once per craving. The base and the only direct measure of severity.
2. **Trigger weights**: each trigger on the craving adds its `default_weight`.
3. **Personal history**: once the user has enough cravings with a recorded outcome for a trigger, that trigger's weight is scaled by how often it led to smoking *for that user*.

```
score = intensity + min( Σ (default_weight × personal_factor), 6 )
```

The cap of 6 lets combined triggers count for more than one, without a pile of triggers outweighing the user's own rating.

`personal_factor`, per user and trigger, using the last 20 cravings with a recorded outcome:

- Fewer than 5: `1`.
- 5 or more: `0.5 + (times smoked ÷ cravings counted)`, giving 0.5 to 1.5.

A craving's outcome counts toward each of its triggers.

The score is **calculated, not stored** on the craving, because weights change as history grows. A snapshot is saved in `suggestion_feedback.score_at_time` for evaluation.

### Trigger list and default weights

Starting estimates by judgment, not research findings.

| Category | Weight 3 | Weight 2 | Weight 1 |
|---|---|---|---|
| Emotional | Stressed, Anxious | Sad, Angry, Lonely, Bored | Happy, Excited |
| Routine | Drank alcohol, Woke up | Coffee / Tea, Ate a meal, Break from work or study | Waiting, Driving / Walking, Going to sleep |
| Situation | With other smokers, Offered a cigarette | Trying to socialize | Strangers smoking, Smell of smoke |

- **Smoker groups** (e.g. family, friends): user-created triggers under "With other smokers". They start at its weight and build their own history.
- **Other**: a user-typed trigger, saved for reuse, with weight 2.

## 6. Suggestion Engine

For a new craving:

1. Calculate the score.
2. Select suggestions whose score range contains it and that address at least one of the craving's triggers. A smoker group also matches suggestions for "With other smokers".
3. If none match, use the general suggestions: those with no rows in `suggestion_triggers`, shown at any score.
4. Rank by this user's past feedback on each suggestion (helpful ratio), then by overall feedback.
5. Show the top suggestions; record feedback when the user rates one.

Rules-based and explainable by design. Machine learning stays out of scope unless revisited in semester 2 (see `PROJECT.md`).

## 7. The Tree

The web app's background is a tree whose condition reflects how the user is doing. It sits in the centre of the screen and every page is drawn over it.

- Moving between pages does not reload or redraw the tree; only the page content changes.
- Every logged cigarette makes a few leaves fall. Branches weaken only when the condition drops. Changes of state animate instead of jumping.
- When a menu covers the page, the tree draws itself small and blurred, and the page content fades out. There is no CSS background blur, because it is slow on old devices.
- The page colour follows the tree, from a green-tinted beige toward a dimmer brown. It darkens enough to notice, never close to black.
- The darkest state (a black tree) is shown after 3 hard days in a row, and never before the quit date. A hard day is one with at least as many cigarettes as the baseline and no craving resisted. Failed cravings are not counted, so logging them never makes the tree worse. Unknown days are skipped. Resisting a craving ends it at once, on any day, even an unknown one. A finished known day that isn't hard also ends it. The tree then grows back with the condition.
- The tree moves continuously in 3D (a slow camera orbit, wind and water), drawn at no more than 30 frames per second. If a device stays slow, the image gets less sharp. Drawing pauses while the tab is hidden, and the motion stops when the user's system asks for reduced motion.

### Condition

The server calculates two numbers from 0 (smoking as much as the baseline) to 1 (at the goal): `progress` over the last week, and `condition`, which is what the tree shows. Both are pure functions in `engine`.

```
day score = (baseline − cigarettes that day) ÷ (baseline − target), limited to 0–1
progress  = average of the last 7 known days' scores
damage    = 2 ÷ (baseline − target, at least 20) for each cigarette over the target, at most 50%
condition = progress − (damage × progress × progress)
```

- The target is 0 for users who are quitting, also before their quit date, so cutting down early counts.
- The quit date is the start of quitting. Days before it do no damage and are never hard days, and damage left from earlier days is cleared. Without a quit date, and for users cutting down, all the rules apply from signup.
- Each day is scored against the baseline and goal in force that day.
- Until there are 7 known days, the missing ones score 0. A new tree starts at 0 and can only improve.
- Today is one of the 7. It scores the lower of its own score so far and the average of the other six, so logging a cigarette today never improves the tree.
- For a gap of 20 or less, that is 10% per cigarette. A larger gap makes each one count less, so cutting down from a high baseline shows. The minimum of 20 keeps one slip from being too harsh on light smokers.
- Damage has more effect the better the user was doing. It can't turn the tree black.
- Each known day starts with half of the damage left the day before. The damage shown is the larger of that and today's, not the sum.
- The numbers for damage, healing and hard days are starting values, to be tuned in testing.
- **Resisting heals damage.** Each resisted craving multiplies the damage from cigarettes smoked before it, today or on earlier days, by `1 − healing score ÷ 16`.
  - `healing score = intensity + min( Σ default_weight, 6 )`. This is the craving score of §5 without `personal_factor`, because that rises with past smoking, and smoking more must never heal the tree more.
  - However many cravings are resisted in a day, at least half of the damage they started from remains: half of what today's cigarettes would do without healing, and half of what was left from earlier days. This limits the effect of exaggerated ratings.
  - It never raises `progress`.
  - It also works on unknown days, which otherwise leave the damage unchanged.
  - Cigarettes from a check-in have no time, so cravings resisted that day don't heal them.
- A user's tree never changes shape. Changing the generation code makes a new version for new users; the old versions stay in the code, and `tree_version` says which one a user has.

Not decided yet: how the tree looks at each condition, and what happens on devices that can't show 3D.

## 8. Privacy

Craving and smoking logs are sensitive.

- Collect only what the features above need.
- Every query for user data is scoped by the authenticated `user_id`.
- Passwords and session tokens are stored only as hashes.

## 9. Undecided

- Chart rendering for the dashboard.
- Hosting and deployment.
- How the tree looks at each condition, and what happens on devices that can't show 3D (see §7).
- What to do when a user moves to another country or stays there a while. Days are counted in the time zone from signup, so a new day could start in the middle of their day.
