# FridgeFlow — Pre-Submission Audit Report

**Audit date:** 2026-12-10
**Hackathon:** AWS Amplify Your Ideas
**Category:** Daily Life Enhancement — `#daily-life-enhancement`
**Deadline:** 2027-01-15 23:59 PT (2027-01-16 16:59 KST)
**Scope:** The four files in this folder — `article.md`, `demo-video-script.md`, `README.md`, `submission-checklist.md`. Every file was read in full and cross-checked line by line with `grep` / word counts.
**Out of scope:** The FridgeFlow app source was not read or edited in this audit; app behaviour is checked by a separate inspection. No sign-up, deployment, or submission was done.

## Canonical numbers used as the source of truth

These figures come from the inspection evidence supplied with this audit task. They are the standard every file was checked against:

| Fact | Value |
|---|---|
| Demo fridge | 14 ingredients |
| Demo recipes | 20 recipes |
| Kimchi Fried Rice saving | $7.40 — cooked rice $1.40 + green onions $1.10 + pork $4.90, the 3 ingredients expiring within 2 days |
| Ingredients used by Kimchi Fried Rice | 5 (the 3 above + kimchi $3.20 and eggs $2.60, which are used but not counted as rescued) |
| All 5 used ingredients, total value | $13.20 |
| Fridge after cooking Kimchi Fried Rice | 14 → 9 items |
| Ingredients rescued | 3 |
| Urgent items on load | 9 items worth $16.10 |
| Article length | 1,363 words (after audit fixes; requirement is 500+) |
| Demo video length | 2 minutes 50 seconds (requirement is under 3:00) |
| Category tag | `#daily-life-enhancement` (only one tag) |
| Currency / language | English UI and copy, USD throughout |

## Checks performed — all passed after fixes

1. **Language:** 0 Hangul characters in all 4 files; only Latin transliterations of dish names (Kimchi Fried Rice, Kimchi-jjigae, Doenjang) remain. No Korean sentences.
2. **Currency:** 0 `₩` / won references in all 4 files. Every money figure is USD (`$7.40`, `$1.40`, `$1.10`, `$4.90`, `$0` hosting estimate).
3. **Kimchi Fried Rice saving:** `$7.40` with the same $1.40 + $1.10 + $4.90 breakdown in `article.md`, `demo-video-script.md`, and `README.md`. Narration ("Seven dollars and forty cents saved") matches the subtitle and the on-screen figure.
4. **Demo counts:** 14 ingredients and 20 recipes are stated consistently in `article.md`, `demo-video-script.md`, and `README.md`. (`submission-checklist.md` does not repeat demo counts; no contradiction.)
5. **Fridge drop:** 14 → 9 items after cooking Kimchi Fried Rice is stated identically in `article.md`, `demo-video-script.md`, and `README.md`.
6. **Deadline:** `README.md` states 2027-01-15 23:59 PT; `submission-checklist.md` states the same plus the KST conversion 2027-01-16 16:59 KST, which is arithmetically correct (PT is UTC−8, KST is UTC+9). `article.md` and `demo-video-script.md` state no deadline — no contradiction.
7. **Category tag:** `#daily-life-enhancement` is identical in all 4 files; the checklist states to apply exactly one tag.
8. **Video timing:** The script's sections (0:00–0:12, 0:12–0:30, 0:30–0:55, 0:55–1:20, 1:20–1:45, 1:45–2:15, 2:15–2:35, 2:35–2:50) sum to exactly 2:50, under the 3:00 limit. The problem is clear in the first 30 seconds.
9. **Article requirements:** 1,363 words; covers overview, problem and why it matters, aha moment, tip/community resource, what was learned and what would be done differently, and cost to run. Cost is stated as an estimate ("close to $0" for a low-traffic demo, "not a guarantee") in both `article.md` and `README.md`.
10. **Recipe examples:** "Frittata" search example matches a real demo recipe (Spinach Frittata); "Under 15 minutes" filter is named identically in `article.md`, `demo-video-script.md`, and `README.md`.

## Inconsistencies found and fixed — 6

1. **Button label — "Cooked it" vs the real button "Mark as cooked".** The app's button is "Mark as cooked" (per the app inspection), but the files said "Cooked it" in 6 places: `article.md` ×2, `demo-video-script.md` ×3 (on-screen direction, subtitle, recording checklist), `README.md` ×1. Fixed all of them to "Mark as cooked"; the video subtitle now reads "Marked as cooked. Fridge: 14 → 9 items. Saved: 3 ingredients, $7.40."
2. **Article aha moment — "removed three ingredients".** It said cooking Kimchi Fried Rice "removed three ingredients … dropped the fridge count from 14 items to 9". Removing 3 would leave 11, not 9. Fixed to "used five ingredients and removed them from the fridge, dropping the fridge count from 14 items to 9".
3. **README demo paragraph — implied only 3 ingredients are involved.** It said cooking "rescues 3 ingredients, drops the fridge from 14 items to 9" without saying 5 ingredients are used, which could be read as 3 removed = 14 → 11. Fixed to "uses five ingredients, rescues 3 of them, drops the fridge from 14 items to 9".
4. **Demo script missing-ingredient example — eggs.** The 1:20–1:45 scene told the narrator to add a missing ingredient "for example eggs or cheese" while showing the Kimchi Fried Rice recipe — but eggs are already in the fridge and are one of that recipe's 5 ingredients. Fixed to a conditional direction: open a recipe that lists a missing ingredient (for example, one that needs cheese) and add it.
5. **Checklist article item — vague word count and a dangling reference.** It said the article is "over 600 words" and "See word count in the final report", but no final report existed in the package. Fixed to the exact checked count, 1,363 words, and a pointer to this `audit-report.md`. The video item now also states the exact pre-submission check: $7.40 saved (cooked rice $1.40 + green onions $1.10 + pork $4.90), 3 ingredients rescued, fridge 14 → 9.
6. **README project structure — a local workspace path in a GitHub README.** It listed `article.md` with the path `~/workspace/hackathons/amplify-fridgeflow/article.md`, which is meaningless inside a public repository. Fixed to neutral wording: the article is kept with the submission package and added to the repository or Builder Center submission as required.

Re-verified after fixing: `grep` finds no "Cooked it", no `₩`, no "removed three", and no Hangul in any of the 4 files. Final word counts: article.md 1,363; demo-video-script.md 878; README.md 745; submission-checklist.md 1,016.

## Remaining gaps and unconfirmed items

- **Home-stats figures are absent from the package.** "9 urgent items worth $16.10" and the post-cook "About 0.8 kg of food waste avoided" line appear in none of the 4 files. There is no contradiction, but if the video or article cites home stats, add "9 urgent items worth $16.10" and verify it against the live app first. These figures are taken from the inspection evidence supplied with this audit, not from a direct observation inside this file audit — the app itself was not tested here.
- **Video export format** is marked "to be confirmed on the submission page" in the script's recording checklist. Confirm it on Builder Center before exporting.
- **Amplify skill proof format** is unconfirmed — the checklist says the exact proof format must be confirmed on the official rules page. Do not assume a screenshot is sufficient.
- **Builder Center eligibility exclusions** (country list) are unconfirmed in the package; the submitter must check the official Rules.
- **Exact Amplify deployment steps** in the README are an overview only ("exact steps should be confirmed in the AWS account used for submission").
- **Article honesty note:** the article says the app was first drafted in Korean and translated later. That is true and consistent with the build history; it was left as is.

## Deployment runbook — in order

### Phase A — no login needed (do this first)

1. Export the FridgeFlow static files (`index.html` plus assets) from the prototype into a clean folder. Open `index.html` locally and confirm the demo loads with 14 ingredients and 20 recipes.
2. Assemble the repository folder: exported static files + `README.md` + `article.md` + `demo-video-script.md`. Check that the README's live-app link is still a placeholder and that the project-structure section matches the actual folder layout.
3. Re-check the numbers once against the live prototype: cook Kimchi Fried Rice and confirm $7.40 saved, 3 ingredients rescued, fridge 14 → 9, and the named ingredients (cooked rice, green onions, pork).
4. Do not record the video yet — it must show the live Amplify URL, so recording comes after deployment.

### Phase B — account steps, in order

1. **GitHub account:** create a public repository, push the folder from Phase A, confirm the README renders, and copy the repository URL.
2. **AWS account + Builder Center profile:** create the profile under the submitter's own name, confirm age 18+, and check the country against the official exclusion list. Install the Amplify skill in the AWS Agent Toolkit and keep proof of installation and use in the exact format the rules page requires.
3. **Amplify deployment:** in the Amplify console, connect the GitHub repository and deploy the static app on the Amplify free tier. Open the public URL in a clean browser, run the full fridge → recipe → Mark as cooked flow, and confirm $7.40 / 3 rescued / 14 → 9 on the live URL. Confirm the URL stays live during judging.
4. **Demo video:** record against the live Amplify URL using `demo-video-script.md` (2:50). Check that the voiceover and subtitles match the on-screen $7.40, and that the live URL is visible at least once.
5. **Final polish:** paste the live Amplify URL into the README, re-read `article.md` and update any deployment or cost detail that changed, and re-run the checks in this report.
6. **Submit on Builder Center** before 2027-01-15 23:59 PT (2027-01-16 16:59 KST): live URL, GitHub repository link, demo video, article, and exactly one category tag, `#daily-life-enhancement`. Confirm the work is original and unpublished, and submit under the submitter's own name only.

**Not done in this audit:** no AWS account was created, no GitHub repository was created, no Amplify deployment was made, no video was recorded, and no submission was made.
