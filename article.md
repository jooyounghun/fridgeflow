# FridgeFlow: Turn What's Expiring Into Tonight's Dinner

**Category:** Daily Life Enhancement — `#daily-life-enhancement`
**Hackathon:** AWS Amplify Your Ideas
**What it is:** A web app that helps you cook with the food you already have, before it goes to waste.

## Overview of the build

FridgeFlow starts from a simple question: what can I cook tonight with what is already in my fridge?

You add the ingredients you have, with their expiry dates. FridgeFlow sorts them so the most urgent items come first, then recommends recipes that use those ingredients. Each recipe shows how many of its ingredients you already have, how long it takes, and how much money you save by cooking it instead of letting the food expire. If a recipe needs something you do not have, you can add the missing items to a shopping list with one tap.

When you finish cooking, you tap "Mark as cooked." FridgeFlow removes the used ingredients from your fridge, updates your saved food and saved money, and shows your progress over time. The demo version ships with 14 ingredients and 20 recipes, so a first-time visitor can try the full flow in under a minute without creating an account or entering any personal data.

The app is a static web app. It is designed to be hosted on the AWS Amplify free tier and reached at a public URL during judging. There is no login wall, no backend to set up before trying it, and no payment step. That was a deliberate choice: a daily-life app should be useful in the first minute, not after a setup process.

## The problem it solves, and why it matters

Food waste is an everyday problem that is easy to ignore because it happens in small amounts. A few vegetables go soft. Half a block of cheese dries out. A carton of milk passes its date while you are deciding what to cook. Each loss feels small, but over a month it becomes real money and real waste.

The problem is not that people do not care. It is that the decision is hard at the exact moment when it matters. At 6 p.m., tired and hungry, you open the fridge and see a random collection of ingredients, not a meal. You do not want to search through recipes, compare what you have with what each recipe needs, and calculate what is about to expire. So you order food, and the food in the fridge waits another day.

FridgeFlow removes that decision friction. It turns "what do I have?" into "here is what you can cook, starting with what expires first." That matters for three reasons. First, it saves money for a real household. Second, it reduces food waste, which is a practical environmental benefit, not an abstract one. Third, it makes cooking feel possible on a busy evening, which is when most people give up and waste food.

This is a daily-life problem, not a niche one. Almost everyone with a fridge has opened it, seen something expiring, and thought, "I should use that." FridgeFlow is built for that exact moment.

## How it works

The flow has four steps:

1. **See your fridge.** Ingredients are listed with expiry dates, and the most urgent ones are highlighted.
2. **Get a recommendation.** Recipes are ranked by ingredient coverage and by the amount of money you rescue by cooking them.
3. **Fill the gaps.** Missing ingredients go straight to a shopping list, so you do not have to retype them.
4. **Cook and track.** Marking a recipe as cooked updates your fridge, your saved ingredients, and your saved money.

You can also search recipes, filter by cooking time — for example, recipes under 15 minutes — and quickly add common ingredients. The point is not to show a large catalogue. It is to show the right recipe first.

## How it was built

FridgeFlow was built with the AWS Agent Toolkit and the AWS Amplify skill, and deployed on AWS Amplify.

I installed the AWS Agent Toolkit and added the Amplify skill (aws-amplify, version 3) from the official Agent Toolkit repository, then used the skill's Amplify Gen 3 workflow to build and deploy the app. The skill guided the deployment: `aws amplifygen3 create --name fridgeflow` created the app with preview and production environments, and `aws amplifygen3 deploy --prebuilt public` deployed the static site. The production deployment succeeded and the app is live at https://fridgeflow.amplify.app.

AWS Amplify Hosting is the only AWS service the app uses: it serves the static site at a public URL. There is no backend service, database, or API — the demo data is built into the app, which is why the app needs no server and stays reliable during judging. The repository documents the skill installation and the deployment log in `skill-proof.md`, and the GitHub repository holds the code and README.

## The aha moment

The aha moment came while testing the "Mark as cooked" action. Before that, FridgeFlow was mainly a recipe search page. It was useful, but it did not feel different from a recipe site.

When cooking completion was connected to the fridge and to the savings statistics, the app changed. Cooking kimchi fried rice in the demo used five ingredients and removed them from the fridge, dropping the fridge count from 14 items to 9, and updated the savings to 3 ingredients rescued and $7.40 saved — cooked rice ($1.40), green onions ($1.10), and pork ($4.90), the three ingredients expiring within two days. Suddenly the app was not just recommending a recipe. It was closing a loop: see what is expiring, cook it, and see the result.

That loop is the core of FridgeFlow. A recommendation without a result is just a list. A recommendation with a visible result — fewer expiring items, more money saved — gives people a reason to come back tomorrow.

## A tip and a community resource that helped

The most useful resource during this build was the official AWS documentation and the Builder Center hackathon page itself. The hackathon page made the submission requirements unusually clear: a live app on the Amplify free tier, a public URL that works during judging, a GitHub repository with a README, a demo video under three minutes, and an article of at least 500 words.

That clarity shaped the build. Because the app must be live and usable by a judge who has never seen it before, I kept the first screen simple, preloaded demo ingredients, and avoided any step that required an account. The tip I would pass on is simple: read the judging criteria before you write code, and let the criteria decide what to cut. In this case, the criteria for craft and execution and for usefulness and impact pushed me to cut extra features and make the core loop — fridge to recipe to cooked — work cleanly.

## What I learned, and what I would do differently

I learned that a small, complete loop beats a large, incomplete feature set. Early in the build, it was tempting to add meal planning for a whole week, nutrition tracking, and barcode scanning. Each idea sounded useful, but each one would have made the first minute of the app slower and harder to understand. Cutting them made the app stronger.

I also learned that demo data matters as much as code. An empty fridge is a bad first impression. Preloading 14 realistic ingredients and 20 recipes lets a judge understand the app without doing any data entry first.

If I built it again, I would do two things differently. First, I would plan the English copy from the start. The app was first drafted with Korean recipe names and labels, and translating it later took more work than writing it in English from the beginning — and English is the language the judges will use. Second, I would test the live Amplify deployment earlier, rather than treating deployment as a final step. A live URL is a submission requirement, not a finishing touch, so it should be verified as soon as the first working version exists.

## What the app costs to run

FridgeFlow is designed to run on the AWS Amplify free tier, and for a low-traffic demo and judging period, the expected hosting cost is close to $0. That is an estimate based on the free-tier scope for a static web app, not a guarantee: actual cost depends on traffic, storage, and build usage, and it should be rechecked in the AWS account before submission.

There is no paid database, no paid API, and no subscription in the demo flow. The demo data is built into the app, so the app does not need a server to answer a recipe request. That keeps the running cost low and makes the live app more reliable during judging.

## Closing

FridgeFlow does not try to change how people eat. It tries to change one small decision: what to cook tonight. If that decision starts with the food that is about to expire, households save money, waste less food, and cook more often. That is a small change with a daily payoff, and that is why it belongs in Daily Life Enhancement.
