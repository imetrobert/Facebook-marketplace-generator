# History and decisions (for free Claude)

Read this only to learn WHY something is the way it is, or before reversing a decision. The current rules and recipes are in `CLAUDE.md` and `docs/common-edits.md`; always open the real file before editing. Condensed on 2026-12-01 from Robert's working notes. This repo is public, so no personal, financial or account details are kept here. When a significant change is made, add one dated line at the end.

## What this is
fbmarket.imetrobert.com (repo imetrobert/Facebook-marketplace-generator): photos in, finished Facebook Marketplace listing out. Static site, no build step; Supabase auth and profiles; the Gemini key lives only in the Supabase Edge Function `generate` (access app id `fb-marketplace`).

## Decisions and why
- js/config.js MODEL_PREFERENCES puts flash-lite first for the free tier; a test asserts that and that no secret is in the client.
- Hardened 2026-11-14: checks.yml runs npm test (Playwright) on pushes and weekly and refreshes docs/code-map.md; docs/common-edits.md recipes.
- The Pages deploy can fail after a merge (artifact not found, seen 2026-11-27): run Actions, Deploy to GitHub Pages, Run workflow by hand. iOS needs the old Home Screen icon deleted and re-added to see a new icon.
- The Edge Function deploys only by hand (Actions, Deploy Supabase function).

## 2026-12-02: change-file robot
- Fixes from free Claude now arrive as change files pasted into changes/ (guide: docs/CHANGE-FILES.md in aiwithrobert-root). .github/workflows/apply-changes.yml calls the shared robot, which runs this repo's checks and restarts its build/deploy workflows. Robert never hand-edits code on the iPhone.
- 2026-12-03: new .github/workflows/red-log.yml: when any workflow here fails, the shared robot in aiwithrobert-root writes its error lines to docs/LAST-RED-RUN.md (free Claude reads that instead of Robert copying logs). Change files may use REPLACE ALL IN (same text in many files).
- 2026-12-04: change-file robot now runs the full npm test (Playwright, about 2 minutes) before keeping a change, as CLAUDE.md requires for js/ edits.
- 2026-12-04: supabase/settings.sql and profiles.sql now end with explicit Data API grants (authenticated as the policies allow, service_role all), so a fresh install works after Supabase's Oct 30 change. The live tables already work; nothing to run.
- 2026-12-04: Pages deploy tries a second time after 30 s when GitHub cannot see the uploaded site yet ("No artifacts named github-pages", seen twice in the marketplace repo).
- 2026-12-04: (clash test, part 2: written directly while the robot was running).
- 2026-12-04: change-file robot test run after its check was made stricter (no site change).
- 2026-12-04: robot clash test (a second commit changed this file while the robot ran; it re-applied on the newest version).
- 2026-12-05: recipe "Change how listings are written" explains that tests check exact prompt sentences and gives one REPLACE ALL block over js/prompts.js and tests/*.mjs (a plain edit of the prompt was refused by the robot; tested).
- 2026-12-05: "Clean merged branches" now also runs by itself every Sunday (same file in every repo) and never deletes restore/* branches; before, it only ran when tapped, so about 30 merged branches had piled up across the repos.
