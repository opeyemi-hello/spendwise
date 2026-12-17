# Spendwise UI design

Screen designs for the MVP in `PRD_Personal_Finance_Management_System.md`, exported from the design canvas.

## What is here

`design/canvas/` holds one file per screen plus `canvas.json` (board positions and sizes).

| Size | Files | Notes |
|---|---|---|
| Phone, 390 wide | `Welcome`, `SignUp`, `SetUp`, `Home`, `AddTransaction`, `Transactions`, `Budgets`, `Reports`, `Goals`, `Alerts`, `Settings` | Bottom bar: Home, Activity, Add, Budgets, Goals |
| Tablet, 768 wide | `Tab_*` (9 screens) | Icon rail on the left |
| Laptop, 1440 wide | `Lap_*` (9 screens) | Full sidebar |
| Overview | `AllScreens` | Every screen on one board, with a light/dark switch |
| Flow | `Flow` | Onboarding, add transaction, budget alert, reports, goals |

Breakpoints: phone under 700px, tablet 700 to 1099px, laptop 1100px and up.

## Design decisions

- **Palette: Forest.** Primary `#0F6B4A` (light) and `#4FBF8F` (dark). Page `#F6F4EE` / `#0C1511`, card `#FFFFFF` / `#14211A`, text `#14211A` / `#EAF2EC`. Text and button pairs meet WCAG AA contrast.
- **Light and dark themes** on every screen (PRD 3.8).
- **Status colours** follow one rule, always with words: red needs you now, amber due soon, grey waiting, green done, blue information.
- **Money in and out** is shown with a + or − sign, not red and green, so red stays for over-budget and similar.
- **Currency** in the samples is naira. The PRD lets each user choose one (FR-1.3).
- **Out of scope:** investments, bank linking and money transfers (PRD section 1.4).

## Not designed yet

Budget detail, goal detail, category management, forgot password, empty states, and loading and error pages.

## Using the files

The `.dc.html` files are source for the design canvas and need its runtime to render. They are a reference for building the real screens, not production code. Colours and sizes are written inline in each file.
