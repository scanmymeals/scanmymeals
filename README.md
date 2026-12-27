# ScanMyMeals for your AI assistant

Tell your assistant what you ate. It finds the foods, logs them with grams, and shows what is left of your day: calories, protein, carbs, fat, fiber, and 22 vitamins and minerals, against targets that fit your body and your goal.

This plugin connects Claude to your [ScanMyMeals](https://scanmymeals.com) account and brings four skills: log food, check the day, review the week, plan a meal.

## Install in Claude Code

```
claude plugin marketplace add scanmymeals/scanmymeals
claude plugin install scanmymeals@scanmymeals
```

Then run `/mcp`, choose **scanmymeals** and sign in. Nothing to copy, no key.

## Other assistants

The server speaks MCP over Streamable HTTP at `https://api.scanmymeals.com/mcp`. ChatGPT, Claude, Cursor and Codex: see [the docs](https://api.scanmymeals.com/docs).

## Try it

- "I had two fried eggs and a slice of rye bread for breakfast. Log it. How much protein is left for today?"
- "Which vitamins and minerals was I short of last week, and which foods would close the gap?"
- "Plan a dinner that fits the rest of my day, and log it when I say yes."

## What you need

A ScanMyMeals account with the Pro plan or its 14-day trial.

## What the tools can do, and what they can't

You choose at sign-in: reading only, or "log and change". With "log and change" the tools can:

- **Add and change** your food log, water, weight, workouts, supplements, your own foods, saved meals, menus, targets, training plan and program, and import a file of entries.
- **Delete** all of these entries, photo scans and notifications, and stop a running program. Changes to the food log can be taken back.
- **Publish and share**: create, change and stop read-only links that anybody with the link can open; show you on the public rank board with a nickname, or take you off it.
- **Change access**: create, rename and delete private groups, make invite links, join or leave a group, remove a member.
- **Send** a problem report to our support, or a report about an offensive name.
- **Use AI features**, which stay off unless you allow them: read a photo or label, ask the ScanMyMeals coach.

They can't pay, buy, or change or cancel your subscription, can't change your sign-in, and don't message other people. Tools that delete or replace something are marked, so your assistant can ask first. You can disconnect at any time in Settings, "Connect your AI".

Nutrition values come from the Swiss Food Composition Database and the USDA. Grams estimated from words or a photo are estimates. General information, not medical advice.

## Data and support

The plugin itself is text and one address: no code runs on your computer, and it collects nothing. Your data goes to `api.scanmymeals.com`, as the [privacy policy](https://scanmymeals.com/privacy) says. Questions: info@scanmymeals.com
