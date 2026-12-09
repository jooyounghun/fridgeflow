# FridgeFlow — Deployment and Submission Runbook

**App:** FridgeFlow
**Hackathon:** AWS Amplify Your Ideas (AWS Builder Center)
**Category:** Daily Life Enhancement — `#daily-life-enhancement`
**Deadline:** 2027-01-15 23:59 PT (2027-01-16 16:59 KST)
**Repository contents:** `index.html`, `README.md`, `article.md`, `demo-video-script.md`, `submission-checklist.md`, `audit-report.md`, `DEPLOY.md` (this file). No build step, no backend, no API key is needed to run the app.

No URLs are invented in this runbook. Where a URL would be created by the deployment itself (the Amplify public URL, the GitHub repository URL), the step tells you to copy it from the console instead. Confirm the exact proof formats and export formats on the official Builder Center rules page before submitting — do not assume a screenshot or a file format is sufficient.

## Step 1 — Create a public GitHub repository

- [ ] Create a new **public** repository on GitHub, under the submitter's own account.
- [ ] Upload every file in this folder to the repository root, including `index.html` and `README.md`.
- [ ] Open the repository page in a clean browser and confirm the README renders and the file list matches the list at the top of this runbook.
- [ ] Copy the repository URL — you will need it for Amplify and for the submission.

## Step 2 — Confirm the Builder Center profile

- [ ] Sign in to AWS Builder Center (`builder.aws.com`) with the submitter's own account and confirm the profile is complete.
- [ ] Confirm the submitter is 18 or older.
- [ ] Read the official Rules on the hackathon page and confirm the submitter's country of residence is not on the exclusion list. Do not submit under another person's name or account.

## Step 3 — Install the Amplify skill in the AWS Agent Toolkit and keep proof

- [ ] Open the AWS Agent Toolkit and install the Amplify skill.
- [ ] Use the Amplify skill while working on this app (for example, when deploying it), as the submission requires proof that the skill was installed **and used**.
- [ ] Save the proof of installation and use in the exact format the official rules page requires. Confirm the format on the rules page first — do not assume a screenshot is enough.

## Step 4 — Deploy on AWS Amplify (free tier)

- [ ] In the AWS Amplify console, create a new app and connect the GitHub repository from Step 1.
- [ ] Deploy the static app on the Amplify free tier. The app is a single static `index.html` with no build step; confirm the build settings match that (no `npm run dev`, no server).
- [ ] Wait for the deployment to finish and copy the public Amplify URL from the Amplify console.

## Step 5 — Verify the live URL in a clean browser

- [ ] Open the public Amplify URL in a clean browser window (no cached demo state).
- [ ] Confirm the demo loads with 14 ingredients in the fridge and 20 recipes.
- [ ] Run the full flow: fridge → recipe → **Mark as cooked** on Kimchi Fried Rice.
- [ ] Confirm on the live URL: $7.40 saved (cooked rice $1.40 + green onions $1.10 + pork $4.90, the three ingredients expiring within two days), 3 ingredients rescued, and the fridge dropping from 14 items to 9.
- [ ] Confirm the URL stays live and reachable — apps that are not live do not move on to judging.

## Step 6 — Record the demo video (2:50)

- [ ] Record against the **live Amplify URL** (not the prototype preview), following `demo-video-script.md`.
- [ ] Use English voiceover and English subtitles. The narration and subtitles must match the on-screen numbers: $7.40 saved, 3 ingredients rescued, fridge 14 → 9.
- [ ] Check that the live public URL is visible at least once and that the total video is under 3 minutes (script target: 2 minutes 50 seconds).
- [ ] Export the video in a format accepted by Builder Center — confirm the accepted format on the submission page before exporting.

## Step 7 — Put the live URL in the README

- [ ] Replace the live-app placeholder in `README.md` with the public Amplify URL from Step 4.
- [ ] Push the updated `README.md` to the GitHub repository and confirm it renders with the live link.
- [ ] Re-read `article.md` and update any deployment or cost detail that changed after deployment. Do not add claims about AWS services that were not actually used.

## Step 8 — Submit on Builder Center

- [ ] Open the Amplify Your Ideas hackathon page on AWS Builder Center and start the submission under the submitter's own name.
- [ ] Attach: the live Amplify URL, the GitHub repository link, the demo video, and the article (`article.md`, 1,363 words).
- [ ] Apply exactly one category tag: `#daily-life-enhancement`. Do not add a second tag.
- [ ] Confirm the work is original and has not been published before.
- [ ] Submit before **2027-01-15 23:59 PT (2027-01-16 16:59 KST)** and save a copy of the submission confirmation.

## What this runbook does not do

No AWS account, GitHub repository, Builder Center profile, deployment, video recording, or submission has been done in this package. Every step above needs the submitter's own accounts and, for the final step, the submitter's own click.
