# Changelog

## 2.1.0 (2026-12-18, requested by koonei-yuvraj)
- **Added:** an "Updating this skill (always saved to GitHub)" section. Whenever Claude changes this skill, it also commits the new version to this repo: a new `versions/` folder, the plugin pointed at it, a changelog entry, a push to `main` and a `release/vX.Y.Z` branch.

## 2.0.0
Skill renamed to `koonei-product-factory-v2`.
- **Added:** a "Do you want a zip of everything so far?" question at the end of step 3. It builds `<Competitor>_steps_1-3.zip` with steps 1-3 and never includes `00_test_account.md`.
- **Added:** `resources.md`, which holds the Figma link and is saved automatically in step 6.
- **Changed:** the design copy and pages in step 6 are always written in English; launch-language translations move to step 7.
- **Removed:** Vercel deployment and connecting the domain. Step 8 is now "Test" (tested and pushed to GitHub), and hosting moves to the developers' hand-off list. Vercel Pro is no longer a requirement.
- **Changed:** API keys go in a local `.env` instead of Vercel.
- The resume prompts now name `koonei-product-factory-v2`.

## 1.0.0
- First version: `koonei-product-factory` (9 steps from competitor link to a live product on its own domain, deployed on Vercel).
