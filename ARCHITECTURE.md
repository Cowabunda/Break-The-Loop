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

- Email + hashed password.
- On login, the server creates a random session token, stored in a `sessions` table.
- Web sends it as an httpOnly cookie; mobile will send it as a header. Same table, same check.
- Logging out or revoking a session deletes its row.

## 4. Data Model

Conventions: every table has `id` and `created_at`. User-owned tables have `user_id`. All times are `timestamptz`, stored in UTC. The browser sends the user's time zone with dashboard requests, so days are counted in local time.

| Table | Purpose | Key columns |
|---|---|---|
| `users` | Accounts | `email`, `password_hash` |
| `sessions` | Login sessions | `user_id`, `token_hash`, `expires_at` |
| `baselines` | Smoking baseline and goal | `cigarettes_per_day`, `pack_price`, `cigarettes_per_pack`, `currency`, `goal_type` (`quit` / `reduce`), `quit_date` (nullable), `target_per_day` (nullable) |
| `triggers` | Built-in and user-created triggers | `name`, `default_weight`, `category` (nullable), `parent_id` (nullable), `user_id` (nullable, empty for built-in) |
| `cravings` | An urge, whether or not the user smoked | `occurred_at`, `intensity` (1–10), `outcome` (`resisted` / `smoked` / null), `followed_up_at` (nullable), `notes` |
| `craving_triggers` | Triggers for a craving (many per craving) | `craving_id`, `trigger_id` |
| `cigarettes` | A cigarette actually smoked | `smoked_at`, `craving_id` (nullable), `trigger_id` (nullable), `notes` |
| `suggestions` | Seeded coping strategies | `text`, `min_score`, `max_score` |
| `suggestion_triggers` | Triggers a suggestion addresses | `suggestion_id`, `trigger_id` |
| `suggestion_feedback` | Whether a shown suggestion helped | `suggestion_id`, `craving_id`, `score_at_time`, `helpful` |

Rules this model enforces:

- **Cravings and cigarettes are separate records, linked when one leads to the other.** Cigarette counts, spending, and smoke-free progress come only from `cigarettes`. Craving stats and `personal_factor` come only from `cravings`.
- **One urge = one craving row**, regardless of how many triggers it has.
- A cigarette's trigger and a craving's outcome are both optional, so quick logging stays fast.

### Craving follow-up

- A cigarette logged within 20 minutes of a craving is linked to it (the latest one, if several) and marks it `smoked`.
- After 20 minutes the app asks, in the app, how many cigarettes were smoked, pre-filled with the number already linked. If the user is away, it asks on their next visit. Real notifications wait for semester 2.
- The answer is the total for that craving: linked cigarettes are added or removed to match. `0` means `resisted`; 1 or more means `smoked`.
- A logged cigarette gets the time it was logged. Cigarettes added by a follow-up answer get the end of that craving's 20-minute window.
- A craving counts once toward `personal_factor`, however many cigarettes followed it.
- No answer and no linked cigarette leaves the outcome empty.

### Cigarettes without a craving

A dismissible prompt at the top right offers to record what triggered the cigarette, saved in `cigarettes.trigger_id`. These do not affect `personal_factor`: only cravings can show both smoking and resisting.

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
- Logging a cigarette makes some leaves fall and weakens one branch. Changes of state animate instead of jumping.
- The page colour follows the tree, from a green-tinted beige toward a dimmer brown. It darkens enough to notice, never close to black.
- The darkest state (a black tree) is shown only on a day when the user resisted no craving. Provisional, may change.
- The background moves slowly so the tree feels alive. Motion must stay cheap on weak devices (CSS transforms, no continuous script work) and stops when the user's system asks for reduced motion.

Not decided yet: what sets the other states, where the state is calculated (server or web), how the tree moves (continuously, or a still camera with wind in gusts), and what happens on devices that can't show 3D.

## 8. Privacy

Craving and smoking logs are sensitive.

- Collect only what the features above need.
- Every query for user data is scoped by the authenticated `user_id`.
- Passwords and session tokens are stored only as hashes.

## 9. Undecided

- Chart rendering for the dashboard.
- Hosting and deployment.
- What sets the tree's state, where it is calculated, how it moves, and what happens on devices that can't show 3D (see §7).
