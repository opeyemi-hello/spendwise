# Spendwise UI design

Live design canvas (public, view only):
https://claude.ai/artifact/4sB24mYPSAidGKHQggjaXh#page-dcb81aee8d83

It shows every MVP screen on phone (390 wide), tablet (768 wide) and laptop (1440 wide), with a light/dark switch. Screens follow `PRD_Personal_Finance_Management_System.md`.

## Design decisions

- **Palette: Forest.** Primary `#0F6B4A` (light) and `#4FBF8F` (dark). Page `#F6F4EE` / `#0C1511`, card `#FFFFFF` / `#14211A`, text `#14211A` / `#EAF2EC`.
- **Layout by size:** phone under 700px has a bottom bar (Home, Activity, Add, Budgets, Goals); tablet 700 to 1099px has an icon rail; laptop 1100px and up has a full sidebar.
- **Light and dark themes** on every screen (PRD 3.8).
- **Status colours** always come with words: red needs you now, amber due soon, grey waiting, green done, blue information.
- **Money in and out** uses + and − signs, so red stays for over-budget and similar.
- **Currency** in the samples is naira; the PRD lets each user choose (FR-1.3).
- **Out of scope:** investments, bank linking and transfers (PRD section 1.4).

## Not designed yet

Budget detail, goal detail, category management, forgot password, empty states, loading and error pages.
