## Decisions and proposals

- Decided to use Three.js for the tree
    - The tree is a sycamore fig; the Nile acacia looked too empty (saved in prototypes/tree/acacia-backup.html)
    - Brown palette for the bark
    - Maybe start with 3d, then transition into a 2d view 

- Decided how the pages work (26/12/2026)
    - The dashboard is the main page, and everything sits over the tree, at the sides
    - Logged in, the app opens on the dashboard. Logged out, it opens on the log in page (log in or set up), then clouds animate into the dashboard
    - Buttons are bubbles that open into smaller ones, such as logging a craving into its categories
    - Settings is a semi-transparent sidebar over half the screen, with graphics options for older devices and reduced motion
    - The account bubble at the top right has sign out, change name, and manage or delete account. It expands and the background blurs
    - On phones, menus take over the whole screen
    - The tree draws its own blur instead of using a CSS background blur
    - A "how it works" page in plain words, with no equations
