# FridgeFlow — AWS Amplify Your Ideas Submission Checklist

**App:** FridgeFlow
**Category:** Daily Life Enhancement — `#daily-life-enhancement`
**Deadline:** 2027-01-15 23:59 PT (2027-01-16 16:59 KST)
**Status key:** ✅ Ready · 🟡 In progress · 🔴 Needs user account / not started

> Do not submit until every item below is ✅ Ready and the live URL has been opened in a clean browser window. Actual sign-up and submission have NOT been done in this package.

## Official requirements

- Amplify skill proof — installed 2026-12-10, deployment log in `skill-proof.md`:
  - **Requirement:** Proof that the Amplify skill was installed in the AWS Agent Toolkit and used to build the app.
  - **Status:** Skill installed 2026-12-10 into Claude Code (`~/.claude/skills/aws-amplify/`, v3) from the official Agent Toolkit repo; deployment log in `skill-proof.md` (create + deploy commands, DeploymentID bh1nn7nz4p, live URL). The exact proof format the submission form wants (file/screenshot/link) still needs confirmation on Builder Center.
  - **What is needed from the user:** Confirm the proof format on the submission page before submitting.

### 2. Web app deployed on AWS Amplify, free tier, with a live public URL — ✅ Ready

- **Requirement:** A web app deployed on AWS Amplify, built on the Amplify free tier, reachable at a public URL during judging. Apps that are not live do not move on to judging.
- **Status:** ✅ Deployed on 2026-12-10 with the Amplify skill (Gen 3): `aws amplifygen3 create --name fridgeflow`, `aws amplifygen3 deploy --prebuilt public`, DeploymentID bh1nn7nz4p, preview environment, succeeded in 4.4s (exit 0). Production deployed the same day after the submitter's yes: `aws amplifygen3 deploy -e production --prebuilt public`, DeploymentID raqo7k60zt, 3.9s, exit 0. **Submitted URL (production): https://fridgeflow.amplify.app** (CLI check "answers 200 after 1s", confirmed with curl HTTP 200). Preview URL also live: https://preview-j4zk--fridgeflow.amplify.app (region ap-southeast-2, account 129405805515). Verified live in a clean browser on 2026-12-10: 14 ingredients, 20 recipes, 9 urgent worth $16.10, 12 ready recipes, $0.00 saved on load; Kimchi Fried Rice "Rescues cooked rice, green onions, and pork (expiring soon) · saves $7.40"; after Mark as cooked: toast confirmed, $7.40 saved, 3 rescued, ~0.8 kg avoided, fridge 14 → 9, urgent 9 → 6 ($8.70), ready 12 → 0, no errors. The demo resets to the initial state on refresh.
- **What is needed from the user:** Nothing. Both environments are live; the production URL is the submitted one.

### 3. GitHub repository with code and README — ✅ Ready

- **Requirement:** A link to a public GitHub repository with the app code and a README, under an approved OSI open-source license.
- **Status:** ✅ Created on 2026-12-10: public repository https://github.com/jooyounghun/fridgeflow (username jooyounghun). All 7 files uploaded in one commit ("Add files via upload", ee04446): `DEPLOY.md`, `README.md`, `article.md`, `audit-report.md`, `demo-video-script.md`, `index.html`, `submission-checklist.md`. README renders on the repository page.
- **What is needed from the user:** After the Amplify deployment, update the README's live-app link to the public Amplify URL.
- **Before submission:** Update the README's live-app link and project-structure section to match the actual repository layout and the deployed Amplify URL. — Done 2026-12-10 (commit e751691). License: ✅ MIT LICENSE (Copyright 2026 Henry Joo) added to the repo 2026-12-10 (commit 9caf769, "Add MIT License"); repo page shows MIT license.

### 4. Demo video under 3 minutes — ✅ Done

- **Requirement:** A demo video under 3 minutes, showing the app in action.
- **Status:** ✅ Recorded and edited 2026-12-10: `demo-video.mp4`, exactly 2:50 (170.0s), 16.5 MB, 1280×720 H.264 + AAC. Single continuous Playwright screen recording of the real live production app (https://fridgeflow.amplify.app), following the script's 8 scenes; English TTS narration (script verbatim) and burned-in English subtitles; live URL visible in the closing scene. Verified from extracted frames: home 9 urgent $16.10 / 12 ready / $0.00; after Mark as cooked 6 urgent $8.70 / 0 ready / 3 rescued / $7.40 saved / ~0.8 kg avoided / fridge 14 → 9, toast confirmed; ffprobe confirms 170.000s, full decode passes. Working files in `video-work/`. ⚠️ Builder Center check 2026-12-10 found the video must be a LINK (YouTube/Vimeo/Facebook/Youku, public), not a file upload, and must verbally disclose AWS AI tool use + put #AWSAmplifyCompetition at the start of the video description. v1 lacked the verbal disclosure → v2 re-rendered with the disclosure sentence in the closing narration (2:56, 176.0s). Final video: https://vimeo.com/1254095493.
- **What is needed:** ✅ Uploaded to Vimeo (public) 2026-12-10: https://vimeo.com/1254095493 — 2:56, title and description as prepared (starts with #AWSAmplifyCompetition), plays without login, no payment (free plan; uploaded via Vimeo library after the /video-uploader route pushed a paid-plan popup). The YouTube draft was deleted instead (never published). Submit this Vimeo link in the Builder Center project Body.
- **Before submission:** Confirm the on-screen savings amount and currency match the narration and subtitles: $7.40 saved (cooked rice $1.40 + green onions $1.10 + pork $4.90), 3 ingredients rescued, fridge 14 → 9 items.

### 5. Article, 500+ words — ✅ Ready (draft)

- **Requirement:** An article of 500+ words covering an overview of the build, why it matters and the problem it solves, an "aha" moment, a tip or community resource that helped, what was learned and what would be done differently, and what the app costs to run.
- **Status:** ✅ Submitted 2026-12-10. `article.md` is 1,539 words and covers all required sections plus a "How it was built" section documenting the Amplify skill install, deployment steps, AWS services used, and cost. The full article text is the published project's Body on Builder Center.
- **Before submission:** Re-read the article after the Amplify deployment and update any deployment or cost details if they change. Do not add claims about AWS services that were not actually used.

### 6. Category tag — ✅ Ready (to apply)

- **Requirement:** One category tag on the project in Builder Center.
- **Status:** Ready to apply: `#daily-life-enhancement`
- **Before submission:** Apply exactly this tag on the Builder Center project. Do not add a second category tag.

### 7. Original, unpublished work — ✅ Ready (to be confirmed by submitter)

- **Requirement:** An app that has not been published before.
- **Status:** FridgeFlow was created for this hackathon and, based on the work in this conversation, has not been published before. The submitter must confirm this before submission.
- **Before submission:** Confirm no earlier public version of FridgeFlow exists under the same name or code.

### 8. Eligible entrant: 18+ with a Builder Center profile — ✅ Ready

- **Requirement:** Builders 18 or older with a builder.aws.com profile. Some countries and all Amazon and AWS employees cannot enter. See the official Rules for the full list of exclusions.
- **Status:** ✅ Created on 2026-12-10: https://builder.aws.com/community/@jooyounghun — display name Henry, alias @jooyounghun, country South Korea, student (graduate, Theology, expected graduation 2030/02). Signed in with Google account jymk04130@gmail.com. Age 18+ follows from graduate-student enrollment.
- **What is needed from the user:** Confirm the submitter's country of residence (South Korea) is not on the exclusion list in the official Rules before submission. Do not submit under another person's name or account.

## Judging — what to keep in mind

- **Gate 1 (AI + human scoring):** Top 100 become semi-finalists.
- **Gate 2 (human judging by AWS experts):** 50 finalists, then judge feedback and one week to refine.
- **Gate 3 (human judging):** 10 winning projects, two per category.
- **Scoring (25% each):** Technical innovation and originality · Craft and execution · Usefulness and impact · Creativity and storytelling.

The live URL, README, video, and article all count toward these criteria. A broken or private URL fails the submission regardless of how good the app is.

## Remaining items (summary)

1. 🔴 Amplify skill proof — installed 2026-12-10 (see skill-proof.md); "used" proof is the deployment log in the same file. The exact proof format the submission form wants still needs confirmation on Builder Center.
2. ✅ Demo video — recorded, edited and verified (2:50, mp4, live production URL).

**Done so far:** AWS account created and console login confirmed (2026-12-10), GitHub repository created and all 7 files uploaded (2026-12-10), Builder Center profile created (2026-12-10), Amplify skill installed (2026-12-10), Amplify deployed to preview and production, production URL https://fridgeflow.amplify.app live and verified in a clean browser (2026-12-10). README updated with the production URL in both local copies and on GitHub (commit e751691). MIT LICENSE added (commit 9caf769). Demo video recorded, edited, verified and uploaded to Vimeo (public, https://vimeo.com/1254095493, 2:56, disclosure included). Article updated with a 'How it was built' section (1,539 words). Joined the hackathon on Builder Center 2026-12-10 (project draft opened, nothing published); South Korea confirmed eligible; deadline confirmed 2027-01-15 23:59 PT. **Submitted 2026-12-10:** https://builder.aws.com/project/3NGGWlWrkKmS6JPoL7G26AacC3a/fridgeflow-turn-whats-expiring-into-tonights-dinner — title, one tag #daily-life-enhancement, repo link, live demo link, full article with Links section (live demo, Vimeo video, code). **Still to do:** keep the live app reachable during judging; Gate 2 finalists get feedback and one revision week. Root MFA registration due by about 2026-12-24.
