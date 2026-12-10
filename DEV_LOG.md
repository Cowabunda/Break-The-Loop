# Development Log

## 09/12/2026
- What's worked already
  - Architecture.md done, mostly finished.
  - Chose ZOD for validation and incoming requests, most popular and dont see a problem implementing it.
  - Argon2 for password hashing
  - Numbered .sql files with small runner migrations, so when database changes from local device to servers, no need to backtrack every database entry and change; Just run the file.
  - shared/api.d.ts for types used by both server and web, incase variables or names change later on, its still agreed on by both server and web.
  - Added docs folder for references 
  - Decided on craving severity score:


  **Craving severity score**

score = intensity + min( Σ (weight × personal_factor), 6 )

* intensity: 1 to 10, rated by the user once per craving
* weight: 1 (mild), 2 (medium) or 3 (strong), set per trigger as a starting estimate
* personal_factor: 1 is the standard value, per trigger, using the last 20 cravings with a recorded outcome. For fewer than 5 of those cravings it doesnt change, if its 5 or more it's 0.5 + (times smoked ÷ cravings counted) which gives 0.5 to 1.5.
* Σ: add this up for every trigger on the craving
* min(..., 6): the triggers can add at most 6 points
* Why a cap: coffee while stressed is riskier than coffee alone, but piling on triggers shouldn't outweigh how strong the craving is

Example: intensity 6, Stressed (3) + Coffee (2)
score = 6 + min(5, 6) = 11


- What i learned
  -What Zod is.
  -How important a numbered SQL file is.
  -How to weigh triggers by adding weights
  -In the process of learning how to document the development process.

## 10/12/2026
  - fixed personal factor
  - added a 20 minute timer after a craving is logged in, then asks the user if they smoked, also counts cigarettes logged within the 20 minutes window.
  - raised the of the score formula cap to 6.
  - adding suggestions for after cigarettes or for triggers later.
  - deciding on the suggestions score table later (how strong the craving is = which suggestions pop up).
  - changed the initial tools to build the website to React, TypeScript, and vitest for testing.

