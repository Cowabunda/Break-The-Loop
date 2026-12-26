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

## 16/12/2026
 - Start doing prototypes for the website, added an idea for a tree for a visual to how the user is doing on his journey.
 - instead of photo realistic for the picture, ive decided a stylized tree using Three.js, so its easier on older devices, might change it into hyperrealistic later on using blender.

## 22/12/2026
 - Updated Architecture.md, added Three.js for the tree and the prototypes folder, how the tree moves and what happens on devices that cant show 3D is still undecided.

## 23/12/2026
 - Changed the tree from a Nile acacia to a sycamore fig, the acacia looked too empty even with 7000 leaves. Saved the old one in prototypes/tree/acacia-backup.html.
 - Fig has slimmer leaves and 4400 of them instead of 7000, so the branches inside can be seen and its lighter to draw.
 - Zoomed in on the tree and made the camera 2x slower.
 - Trunk now has roots and uneven bark, and leaves are lighter on the sunny side and darker underneath.
 - Added a shadow that follows the shape of the tree, it gets thinner when leaves fall.
 - Added sunlight and sun rays that come through the leaves, drawn in a small image so its not heavy.
 - Branches can go outside the lens now, blurred like the rest of the background.
 - Made the ground larger.
 - After a cigarette the leaves turn gold then brown, then fall, instead of falling green and changing color on the ground.
 - Changed the flowers and pods idea to figs, numbers are still to be decided.
 - Testing on an old device is paused for now, still needs to be done.
 - Tested the tree by slowing down the CPU, graphics and memory on my mac to act like older devices. Old laptops and mid range phones should get 30 fps, very cheap phones got 24 fps, and with no graphics chip its 2-3 fps. Still needs a real old device.
 - If a device stays slow for 5 seconds the tree gets a little less sharp by itself, which brought the slow phone test back to 30 fps.
 - Made a prototype for the log in page, Break the Loop in bold Raleway at the top, green blurred dashes moving across the screen, and two bubbles for log in and set up. Each bubble opens into its form, on phones it takes over the screen.
 - Set up asks how many cigarettes a day, the pack price, the goal (quit or cut down), then the account. Nothing is saved yet, its only a prototype.
 - Made a page that explains how the app works in simple words without any equations.

## 26/12/2026
 - Decided how the tree's condition works and updated Architecture.md. It looks at the last 7 days compared to the user's goal, and a slip damages it on top of that.
 - Resisting a craving now heals the damage, stronger cravings heal more, up to half per day.
 - The tree turns black after 3 days in a row of smoking as much as before or more without resisting any craving, and days before the quit date dont count.
 - Added check-ins for days with no logs, editing logs, price and goal history, and deleting an account to the architecture.
 - Cigarettes added after the 20 minute question now use the craving's time instead of the end of the 20 minutes, so they stay on the right day.
 - Tested the rules with a small simulator on 60,000 random histories, numbers might still change after testing with users.
 - Decided the sign up and log in rules: the account is made after the last set up step, passwords need 12 characters with a letter and a number, and a log in lasts a week.
 - Days are counted in the time zone from sign up, what to do when someone moves to another country is still undecided.
 - Keeping the 3D motion for the tree.
 - Planned the first part of the website (project and database, server, then the pages), starting on it tomorrow.
