# Architecture — Break the Loop

Source of truth for technical decisions. Product scope lives in `PROJECT.md`.
Anything marked **Undecided** must be discussed before it is implemented.

## 1. Stack

| Layer | Choice | Reason |
|---|---|---|
| Language | TypeScript (server and web) | Catches data-shape mismatches between API and clients; carries into React Native. |
| Backend | Node.js + Express, JSON API only | One API serves web now and mobile in semester 2. The server never renders HTML. |
| Database | PostgreSQL via `pg`, plain SQL | Relational data; schema stays visible and explainable. No ORM. |
| Web | React + Vite | Component model for forms and dashboard; same mental model as React Native. |
| Mobile (semester 2) | React Native (planned) | Reuses the API and TypeScript types. |

## 2. Repository Layout

```
server/   Express API, database access, scoring and suggestion engine
web/      React + Vite client
mobile/   added in semester 2
```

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

Conventions: every table has `id` and `created_at`. User-owned tables have `user_id`. All times are `timestamptz`, stored in UTC.

| Table | Purpose | Key columns |
|---|---|---|
| `users` | Accounts | `email`, `password_hash` |
| `sessions` | Login sessions | `user_id`, `token_hash`, `expires_at` |
| `baselines` | Smoking baseline and goal | `cigarettes_per_day`, `pack_price`, `cigarettes_per_pack`, `currency`, `goal_type` (`quit` / `reduce`), `quit_date` (nullable), `target_per_day` (nullable) |
| `triggers` | Seeded trigger list | `name`, `default_weight` |
| `cravings` | An urge, whether or not the user smoked | `occurred_at`, `intensity` (1–5), `outcome` (`resisted` / `smoked` / null), `notes` |
| `craving_triggers` | Triggers for a craving (many per craving) | `craving_id`, `trigger_id` |
| `cigarettes` | A cigarette actually smoked | `smoked_at`, `trigger_id` (nullable), `notes` |
| `suggestions` | Seeded coping strategies | `text`, `min_score`, `max_score` |
| `suggestion_triggers` | Triggers a suggestion addresses | `suggestion_id`, `trigger_id` |
| `suggestion_feedback` | Whether a shown suggestion helped | `suggestion_id`, `craving_id`, `score_at_time`, `helpful` |

Rules this model enforces:

- **Cravings and cigarettes are separate actions.** Cigarette counts, spending, and smoke-free progress come only from `cigarettes`. Trigger and craving stats come from `cravings`. Neither inflates the other.
- **One urge = one craving row**, regardless of how many triggers it has.
- A cigarette's trigger and a craving's outcome are both optional, so quick logging stays fast.

## 5. Craving Severity Score

Hidden from the user and calculated when a craving is logged. Built from three inputs:

1. **Reported intensity (1–5)**: the base and the only direct measure of severity.
2. **Trigger weights**: each trigger on the craving adds its `default_weight`.
3. **Personal history**: once the user has enough cravings with a recorded outcome for a trigger, that trigger's weight is scaled by how often it led to smoking *for that user*.

Initial form, to be tuned during implementation:

```
score = intensity + Σ (default_weight × personal_factor)
```

`personal_factor` is 1 until there is enough outcome history for that trigger. After that, it rises above 1 for triggers this user usually smokes after and drops below 1 for ones they usually resist.

The score is **calculated, not stored** on the craving, because weights change as history grows. A snapshot is saved in `suggestion_feedback.score_at_time` for evaluation.

## 6. Suggestion Engine

For a new craving:

1. Calculate the score.
2. Select suggestions whose score range contains it and that address at least one of the craving's triggers.
3. Rank by this user's past feedback on each suggestion (helpful ratio), then by overall feedback.
4. Show the top suggestions; record feedback when the user rates one.

Rules-based and explainable by design. Machine learning stays out of scope unless revisited in semester 2 (see `PROJECT.md`).

## 7. Privacy

Craving and smoking logs are sensitive.

- Collect only what the features above need.
- Every query for user data is scoped by the authenticated `user_id`.
- Passwords and session tokens are stored only as hashes.

## 8. Undecided

- Password hashing library.
- Request validation approach.
- Migration tooling (plain SQL files with a small runner vs. a library).
- Chart rendering for the dashboard.
- Sharing TypeScript types between `server/` and `web/`.
- Hosting and deployment.
- Exact trigger list, default weights, and history threshold for `personal_factor`.
