# YA2026 Refund Planner

A one-page calculator for Malaysian resident individuals filing Form BE. Slide each tax relief up to its limit and see chargeable income, tax payable and the refund (PCB minus tax payable) update live.

Plain HTML, CSS and JavaScript in a single `index.html`. No build step, no server, no tracking. Figures are saved only in the visitor's own browser (localStorage).

## Put it on GitHub Pages

1. Create a new repository on GitHub, e.g. `refund-planner`.
2. Upload `index.html`, `README.md` and `.nojekyll` to the repository root (Add file → Upload files, then Commit).
3. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and Save.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/` (for this repo: https://arefique.github.io/LHDN-2026/).

GitHub Pages on a free account needs the repository to be **public**. The page holds no personal figures, so that's safe.

Command-line alternative:

```bash
git init && git add index.html README.md .nojekyll
git commit -m "Add refund planner"
git branch -M main
git remote add origin https://github.com/<your-username>/refund-planner.git
git push -u origin main
```

## Assumptions

- Tax rates: YA2025 resident rate schedule, assumed unchanged for YA2026 (HASiL hadn't published YA2026 rates when this was built).
- Reliefs: YA2025 limits plus the YA2026 changes in HASiL's 2026 PCB specification (tourism and culture relief, CCTV and food-waste grinders in the green pool, childcare up to age 12, child life policies, RM10,000 learning-disability limit).
- RM400 rebate applied when chargeable income is RM35,000 or less. Zakat is a rebate capped at tax payable. Approved donations are capped at 10% of income.
- Planning estimate only. Not tax advice and not affiliated with HASiL.

To update rates or limits, edit the `BANDS` and `GROUPS` arrays near the top of the `<script>` in `index.html`.
