# FridgeFlow — Amplify Skill Proof (installation)

**Hackathon:** AWS Amplify Your Ideas (AWS Builder Center)
**App:** FridgeFlow
**Date:** 2026-12-10
**Status:** Skill installed. "Used" proof pending the Amplify deployment (next step).

## What was installed

- **Skill:** `aws-amplify` (version 3), from the official Agent Toolkit for AWS repository
  (`https://github.com/aws/agent-toolkit-for-aws`, `skills/` directory).
- **Installed into:** Claude Code (AI coding agent) skills directory on the agent machine:
  `~/.claude/skills/aws-amplify/`
- **Contents verified 2026-12-10:** `SKILL.md` plus `references/` (deploy, backend, auth,
  database, and workflow guides). `SKILL.md` header:
  - `name: aws-amplify`, `version: "3"`
  - Covers Amplify Gen 3 (`aws amplifygen3`, free Basic plan) and Gen 2.
- **Tool versions on the agent machine:** AWS CLI `2.43.6`, Claude Code `2.1.337`.

## How it was installed

The direct command `aws agent-toolkit add-skill --skill-name aws-amplify` could not
download the skill in this environment: the VM's egress proxy rejects the AWS CLI's
(botocore) connection attempts (`Failed to connect to proxy URL`), and a direct
connection is blocked by TLS interception (`SSL: WRONG_VERSION_NUMBER`).

So the install used the alternative method from the official Agent Toolkit docs
(https://docs.aws.amazon.com/agent-toolkit/latest/userguide/quick-start.html,
"Kiro / Other agents" section):

```
npx -y skills add aws/agent-toolkit-for-aws/skills --skill aws-amplify --agent claude-code -y -g --json
```

That command cloned the official `aws/agent-toolkit-for-aws` repository (138 skills
found) and installed only `aws-amplify` into Claude Code (`~/.claude/skills/aws-amplify`).
The user explicitly approved proceeding with this install on 2026-12-10 after being
told the skill files come from the official AWS repository.

Note: `aws agent-toolkit list-installed-skills` returns an empty list here. That
command reads the toolkit's own install registry and does not see skills installed
through the `npx skills` path, so it is not used as the proof. The proof is the
installed skill directory itself (verified above) plus the deployment log below
once the skill is used.

## How the skill was used (deployment log)

The skill was used to deploy the app on 2026-12-10, following its Gen 3 workflow
(`getting-started.md` + `deployment-deploy.md`): a plain-HTML site goes in its own
folder (`public/`) and deploys with `aws amplifygen3 deploy --prebuilt public`
to the `preview` environment by default.

Commands run in `~/workspace/hackathons/amplify-fridgeflow/deploy/` (project folder
with `public/index.html`, copied from the submitted `repo/index.html`):

```
aws amplifygen3 app list
# No apps found in this account and region.

aws amplifygen3 app get --app fridgeflow
# App 'fridgeflow' not found. (name free, no conflict)

aws amplifygen3 create --name fridgeflow
# ✓ App 'fridgeflow' created successfully. Configuration file created: amplify.jsonc
# Environments created: preview (default), production

aws amplifygen3 deploy --prebuilt public
# ✓ Files uploaded in 1.9s
# DeploymentID bh1nn7nz4p created in Environment preview!
#   Visit: https://preview-j4zk--fridgeflow.amplify.app
#   Monitor: https://ap-southeast-2.console.aws.amazon.com/amplifygen3/apps/fridgeflow/deployments/preview/bh1nn7nz4p
# ✓ Built in 0.5s, ✓ Deployed in 2.0s, ✓ Deployment succeeded! (4.4s)
# === DEPLOY EXIT: 0 ===
```

Notes:
- Credentials: IAM user `fridgeflow-deploy` (AdministratorAccess), account
  129405805515, region ap-southeast-2. Verified with `aws sts get-caller-identity`.
- The CLI's own post-deploy URL check reported "did not answer within 60s", but
  independent checks right after confirmed the site live: `curl` returned HTTP 200
  in 2.4s and the page content (FridgeFlow, "Eat it before you bin it") loaded.
  The CLI check runs from the agent VM through its egress proxy; the deployment
  itself succeeded (exit 0).
- Live-URL verification in a clean browser (fridge → recipe → Mark as cooked on
  Kimchi Fried Rice, $7.40 / 3 rescued / 14 → 9) was run separately on the preview
  URL and passed on 2026-12-10: 14 ingredients, 20 recipes, 9 urgent worth $16.10,
  12 ready recipes, $0.00 saved on load; card "Rescues cooked rice, green onions,
  and pork (expiring soon) · saves $7.40"; after Mark as cooked the toast
  "Kimchi Fried Rice done! You rescued 3 expiring ingredients and saved $7.40.",
  $7.40 saved, 3 rescued, ~0.8 kg avoided, fridge 14 → 9, urgent 9 → 6 ($8.70),
  ready 12 → 0, no errors. The demo resets to the initial state on refresh.
- Production deploy (2026-12-10, after the submitter's yes):
  `aws amplifygen3 deploy -e production --prebuilt public`
  DeploymentID raqo7k60zt, succeeded in 3.9s (exit 0).
  Production URL: https://fridgeflow.amplify.app — the CLI's own check reported
  "answers 200 after 1s", confirmed independently with curl (HTTP 200, FridgeFlow
  content). This clean production URL is the one submitted; the preview URL
  (https://preview-j4zk--fridgeflow.amplify.app, DeploymentID bh1nn7nz4p) stays
  live as well.

## Files for the submission

- This file (`skill-proof.md`) — installation evidence and deployment log.
- The installed skill itself lives in the agent's Claude Code skills directory
  (`~/.claude/skills/aws-amplify/`); a screenshot of that directory / the
  `SKILL.md` header can be attached if the submission form asks for one.
- The exact proof format the submission form requires (file upload, link, or
  screenshot) must still be confirmed on the Builder Center submission page.
