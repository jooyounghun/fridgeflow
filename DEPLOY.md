# FridgeFlow — Deployment and Submission Runbook

**App:** FridgeFlow
**Hackathon:** AWS Amplify Your Ideas (AWS Builder Center)
**Category:** Daily Life Enhancement — `#daily-life-enhancement`
**Deadline:** 2027-01-15 23:59 PT (2027-01-16 16:59 KST)
**Repository contents:** `index.html`, `README.md`, `article.md`, `demo-video-script.md`, `submission-checklist.md`, `audit-report.md`, `DEPLOY.md` (this file), `LICENSE` (MIT), `skill-proof.md`. No build step, no backend, no API key is needed to run the app.

No URLs are invented in this runbook. Where a URL would be created by the deployment itself (the Amplify public URL, the GitHub repository URL), the step tells you to copy it from the console instead. Confirm the exact proof formats and export formats on the official Builder Center rules page before submitting — do not assume a screenshot or a file format is sufficient.

## Step 1 — Create a public GitHub repository — ✅ Done 2026-12-10

- [x] Create a new **public** repository on GitHub, under the submitter's own account. — Done: https://github.com/jooyounghun/fridgeflow
- [x] Upload every file in this folder to the repository root, including `index.html` and `README.md`. — Done in one commit ("Add files via upload", ee04446).
- [x] Open the repository page in a clean browser and confirm the README renders and the file list matches the list at the top of this runbook. — Done; README renders.
- [x] Copy the repository URL — you will need it for Amplify and for the submission. — https://github.com/jooyounghun/fridgeflow

## Step 2 — Confirm the Builder Center profile — ✅ Done 2026-12-10

- [x] Sign in to AWS Builder Center (`builder.aws.com`) with the submitter's own account and confirm the profile is complete. — Done: https://builder.aws.com/community/@jooyounghun (display name Henry, alias @jooyounghun, country South Korea; signed in with Google account jymk04130@gmail.com).
- [x] Confirm the submitter is 18 or older. — Graduate student (Theology, expected graduation 2030/02), so 18+.
- [x] Read the official Rules on the hackathon page and confirm the submitter's country of residence is not on the exclusion list. — Done 2026-12-10: South Korea is NOT on the exclusion list (eligible). Do not submit under another person's name or account.

## Step 3 — Install the Amplify skill in the AWS Agent Toolkit and keep proof — ✅ Done 2026-12-10

- [x] Open the AWS Agent Toolkit and install the Amplify skill. — Done: `aws-amplify` skill v3 installed into Claude Code (`~/.claude/skills/aws-amplify/`) from the official Agent Toolkit repo via `npx skills add`.
- [x] Use the Amplify skill while working on this app (for example, when deploying it), as the submission requires proof that the skill was installed **and used**. — Done: the skill's Gen 3 workflow drove the deployment in Step 4.
- [x] Save the proof of installation and use in the exact format the official rules page requires. — Done: no dedicated proof field exists on Builder Center (confirmed 2026-12-10); proof is documented in `skill-proof.md` (install + deployment log) and in the article's "How it was built" section.

## Step 4 — Deploy on AWS Amplify (free tier) — ✅ Done 2026-12-10

- [x] Create the Amplify app with the skill's CLI (`aws amplifygen3 create --name fridgeflow`) and deploy the static site (`aws amplifygen3 deploy --prebuilt public`). — Done: preview DeploymentID bh1nn7nz4p (4.4s); production DeploymentID raqo7k60zt (3.9s), after the submitter's yes.
- [x] Deploy the static app on the Amplify free tier. The app is a single static `index.html` with no build step. — Done.
- [x] Wait for the deployment to finish and copy the public Amplify URL. — Production URL: https://fridgeflow.amplify.app (submitted URL). Preview: https://preview-j4zk--fridgeflow.amplify.app.

## Step 5 — Verify the live URL in a clean browser — ✅ Done 2026-12-10

- [x] Open the public Amplify URL in a clean browser window (no cached demo state). — Done: preview URL verified live.
- [x] Confirm the demo loads with 14 ingredients in the fridge and 20 recipes. — Done.
- [x] Run the full flow: fridge → recipe → **Mark as cooked** on Kimchi Fried Rice. — Done.
- [x] Confirm on the live URL: $7.40 saved (cooked rice $1.40 + green onions $1.10 + pork $4.90, the three ingredients expiring within two days), 3 ingredients rescued, and the fridge dropping from 14 items to 9. — Done; also urgent 9 → 6 ($8.70), ready 12 → 0, ~0.8 kg avoided, no errors.
- [x] Confirm the URL stays live and reachable. — Done: production URL https://fridgeflow.amplify.app returns HTTP 200.

## Step 6 — Record the demo video — ✅ Done 2026-12-10

- [x] Record against the **live Amplify URL** (not the prototype preview), following `demo-video-script.md`. — Done: single continuous Playwright screen recording of https://fridgeflow.amplify.app.
- [x] Use English voiceover and English subtitles. The narration and subtitles must match the on-screen numbers: $7.40 saved, 3 ingredients rescued, fridge 14 → 9. — Done; closing narration also discloses "I built it with the AWS Amplify skill in the AWS Agent Toolkit."
- [x] Check that the live public URL is visible at least once and that the total video is under 3 minutes. — Done: 2:56 (176.0s), URL banner in the closing scene.
- [x] Export the video in a format accepted by Builder Center. — Confirmed on Builder Center: the submission takes a video LINK (YouTube/Vimeo/Facebook/Youku, public). Uploaded to Vimeo (public): https://vimeo.com/1254095493; description starts with #AWSAmplifyCompetition.

## Step 7 — Put the live URL in the README — ✅ Done 2026-12-10

- [x] Replace the live-app placeholder in `README.md` with the public Amplify URL from Step 4. — Done: https://fridgeflow.amplify.app (commit e751691).
- [x] Push the updated `README.md` to the GitHub repository and confirm it renders with the live link. — Done.
- [x] Re-read `article.md` and update any deployment or cost detail that changed after deployment. — Done: added a "How it was built" section documenting the skill install, deployment steps, AWS services used, and cost; article is now 1,539 words.

## Step 8 — Submit on Builder Center — ✅ Done 2026-12-10

- [x] Open the Amplify Your Ideas hackathon page on AWS Builder Center and start the submission under the submitter's own name. — Done.
- [x] Attach: the live Amplify URL, the GitHub repository link, the demo video, and the article (`article.md`, 1,539 words). — Done: live https://fridgeflow.amplify.app, repo https://github.com/jooyounghun/fridgeflow, video https://vimeo.com/1254095493, full article in the project Body.
- [x] Apply exactly one category tag: `#daily-life-enhancement`. — Done.
- [x] Confirm the work is original and has not been published before. — Confirmed by the submitter before publishing.
- [x] Submit before **2027-01-15 23:59 PT (2027-01-16 16:59 KST)** and save a copy of the submission confirmation. — Published 2026-12-10: https://builder.aws.com/project/3NGGWlWrkKmS6JPoL7G26AacC3a/fridgeflow-turn-whats-expiring-into-tonights-dinner

## Status

All steps are done. The project was published on Builder Center on 2026-12-10: https://builder.aws.com/project/3NGGWlWrkKmS6JPoL7G26AacC3a/fridgeflow-turn-whats-expiring-into-tonights-dinner

Remaining: keep the live app URL reachable during judging; finalists get feedback and one revision week (Gate 2). Root MFA registration is due by about 2026-12-24.
