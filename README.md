# FridgeFlow

**Turn what's expiring into tonight's dinner.**

FridgeFlow is a web app for the AWS Amplify Your Ideas hackathon, in the **Daily Life Enhancement** category (`#daily-life-enhancement`).

Instead of asking "what recipe do I want?", FridgeFlow asks "what do I already have?" It recommends recipes that use your most urgent ingredients first, adds missing ingredients to a shopping list, and shows how much food and money you save when you cook.

- **Live app:** [public Amplify URL — to be added after deployment]
- **Category:** Daily Life Enhancement — `#daily-life-enhancement`
- **Hackathon:** AWS Amplify Your Ideas (submission deadline: 2027-01-15 23:59 PT)

## The problem

Food waste usually happens in small amounts: a few vegetables go soft, cheese dries out, milk passes its date while you decide what to cook. At dinner time, the decision is hard — you see a random collection of ingredients, not a meal — so you order food and the food in the fridge waits another day.

FridgeFlow removes that friction by turning your fridge into a short list of recipes you can cook tonight, starting with what expires first.

## Features

- **Fridge inventory with expiry dates** — see what you have, with the most urgent items highlighted first.
- **Recipe recommendations** — 20 recipes in the demo, ranked by ingredient coverage and by money rescued.
- **Recipe details** — ingredients you already have, cooking time, and steps.
- **Shopping list** — add missing ingredients from a recipe with one tap.
- **Cooked tracking** — mark a recipe as cooked to remove the used ingredients, update your fridge count, and update your saved food and saved money.
- **Search and filters** — search recipes and filter by cooking time, for example under 15 minutes.
- **Quick-add ingredients** — add common ingredients in seconds.
- **No account required** — the demo ships with 14 ingredients preloaded, so you can try the full flow immediately.

In the demo, cooking Kimchi Fried Rice uses five ingredients, rescues 3 of them, drops the fridge from 14 items to 9, and updates savings to $7.40 saved — cooked rice ($1.40), green onions ($1.10), and pork ($4.90), the three ingredients expiring within two days.

## How to use it

1. Open the live app.
2. Look at your fridge — the most urgent ingredients are shown first.
3. Pick a recommended recipe.
4. If you are missing an ingredient, add it to the shopping list.
5. Cook it, then tap "Mark as cooked" to update your fridge and savings.

## Run it locally

FridgeFlow is a static web app. There is no build step and no `npm run dev` command.

1. Download or clone this repository.
2. Open the exported `index.html` file in a browser, or serve the project folder with any static file server.
3. The demo fridge (14 ingredients, 20 recipes) loads automatically.

No account, API key, or backend is required to try the demo.

## Deploy on AWS Amplify

Overview — exact steps should be confirmed in the AWS account used for submission:

1. Create an AWS account and an AWS Builder Center profile, if you do not already have one.
2. Install the Amplify skill in the AWS Agent Toolkit and use it to build the app, keeping proof of installation and use for the submission.
3. Push this repository to GitHub.
4. In the AWS Amplify console, connect the GitHub repository and deploy the static app on the Amplify free tier.
5. Confirm the app is reachable at a public URL and stays live during judging.
6. Submit the live URL, GitHub repository link, demo video, and article on Builder Center, with the category tag `#daily-life-enhancement`.

For a low-traffic demo and judging period, the expected hosting cost on the Amplify free tier is close to $0. Actual cost depends on traffic, storage, and build usage — check the AWS account before submission.

## Project structure

- `index.html` — the FridgeFlow app (static web app, exported from the prototype).
- `README.md` — this file.
- `article.md` — the 500+ word submission article.
- `demo-video-script.md` — the under-3-minute demo video script.
- `submission-checklist.md` — the submission checklist for this hackathon.
- `audit-report.md` — the pre-submission audit report for this package.
- `DEPLOY.md` — step-by-step deployment and submission runbook.

## Category tag

`#daily-life-enhancement`

## Original work

FridgeFlow is original work created for the AWS Amplify Your Ideas hackathon and has not been published before. (To be confirmed by the submitter before submission.)

## License

To be confirmed by the submitter before publishing the repository.
