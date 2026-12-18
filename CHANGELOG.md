# Changelog

## 2.2.1 (2026-12-18, requested by koonei-yuvraj)
- **Added:** a 🧾 Jira line in every step report, naming the Jira sprint task of the step just finished (sub-steps point to their parent task, e.g. 5a/5b/5c → "<Product> 5 · Build in Claude Code + test + handover pack") and reminding to log the step's total time there. Closes the tracker item "Add a mapping table to the skill and show the Jira step in each step report" together with 2.2.0.

## 2.2.0 (2026-12-18, requested by koonei-yuvraj)
- **Changed:** steps renumbered to match the official workflow and the Jira sprint tasks (New MVP Workflow v3, SaaS space): 1a Intake · 1b Competitor mapping · 2 MVP + product document · 3a Name and domain · 3b Brand file · 4 Design · 5a Build · 5b Test · 5c Handover pack · 6 Devs integrate, then launch (Jira 6a–6e). Old step N maps to: 1→1a, 2→1b, 3→2, 4→3a, 5→3b, 6→4, 7→5a, 8→5b, 9→5c, 10→6.
- **Added:** a table mapping each Jira step (0–7) to the skill's steps and owners, and a rule to always use Jira step numbers in step reports, `00_status.md` and team messages.
- **Changed:** the optional zip at the end of step 2 is now `<Competitor>_steps_1-2.zip` ("Steps 1-2 zip" in the status).
- No change to what the steps do. Projects already in progress: an old `00_status.md` that says "step 6" means the new step 4 (use the mapping above).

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
