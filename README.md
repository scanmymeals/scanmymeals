# ScanMyMeals: nutrition MCP server and plugin for Claude, ChatGPT, Codex and Cursor

<a href="https://scanmymeals.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/scanmymeals/.github/main/assets/connect-dark.png">
    <img alt="An AI chat logs two eggs and a slice of whole wheat bread: 296 kcal, 20 g protein, 4 g fiber, 1.6 µg vitamin B12" src="https://raw.githubusercontent.com/scanmymeals/.github/main/assets/connect-light.png" width="100%">
  </picture>
</a>

Tell your AI assistant what you ate. ScanMyMeals finds the foods, logs them with grams, and shows what is left of your day: calories, protein, carbs, fat, fiber, and 22 vitamins and minerals, against targets that fit your body and your goal.

This plugin connects your assistant to your [ScanMyMeals](https://scanmymeals.com) food log over the Model Context Protocol (MCP) and brings four skills. The food log is the one in the app, so a meal logged in the chat is there on your phone too.

[Add to Claude](https://claude.ai/directory/scanmymeals) · [Connect ChatGPT, Codex or Cursor](https://api.scanmymeals.com/docs/agents) · [Documentation](https://api.scanmymeals.com/docs)

## Start

1. Add ScanMyMeals to your assistant. [This page shows the way](https://api.scanmymeals.com/docs/agents) for Claude, Claude Code, ChatGPT, Codex and Cursor.
2. Sign in with your ScanMyMeals account and choose what the assistant may do: only read, or log and change.
3. Say what you ate.

You need a ScanMyMeals account with the Pro plan or its 14-day trial.

## Try it

- "I had two eggs and a slice of whole wheat bread for breakfast. Log it. How much protein is left for today?"
- "Which vitamins and minerals was I short of last week, and which foods would close the gap?"
- "Plan a dinner that fits the rest of my day, and log it when I say yes."
- "Make a shopping list from the meals I planned."
- "How did my weight change this month?"

## Four skills

| Skill                                          | What it does                                                               |
| ---------------------------------------------- | -------------------------------------------------------------------------- |
| [Log food](skills/log-food/SKILL.md)           | Turns "two eggs and a slice of bread" into foods with grams, and logs them |
| [Check the day](skills/day-check/SKILL.md)     | Says what is eaten, what is left, and what is missing                      |
| [Review the week](skills/week-review/SKILL.md) | Looks at averages, gaps and weight over the last days                      |
| [Plan a meal](skills/plan-meal/SKILL.md)       | Finds a meal and the grams that fit the rest of the day                    |

## What your assistant can use

| Area                 | Examples of the MCP tools                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------- |
| Food log             | `log_foods`, `log_meal`, `update_log_entry`, `delete_log_entry`, `copy_day`, `undo_log_change` |
| Foods                | `search_foods`, `find_foods_by_nutrients`, `create_food`                                       |
| Your day and history | `get_profile`, `get_day`, `get_history`, `get_nutrient_averages`, `get_gap_fillers`            |
| Planning             | `plan_meal`, `solve_portions`, `list_recipes`, `list_menus`, `get_shopping_list`               |
| Body and training    | `add_water`, `log_weight`, `get_weight_trend`, `log_workout`, `get_program`                    |

## What the tools can do, and what they can't

You choose at sign-in: reading only, or "log and change". With "log and change" the tools can:

- **Add and change** your food log, water, weight, workouts, supplements, your own foods, saved meals, menus, targets, training plan and program, and import a file of entries.
- **Delete** all of these entries, photo scans and notifications, and stop a running program. Changes to the food log can be taken back.
- **Publish and share**: create, change and stop read-only links that anybody with the link can open; show you on the public rank board with a nickname, or take you off it.
- **Change access**: create, rename and delete private groups, make invite links, join or leave a group, remove a member.
- **Send** a problem report to our support, or a report about an offensive name.
- **Use AI features**, which stay off unless you allow them: read a photo or label, ask the ScanMyMeals coach.

They can't pay, buy, or change or cancel your subscription, can't change your sign-in, and don't message other people. Tools that delete or replace something are marked, so your assistant can ask first. You can disconnect at any time in the app under "Connect your AI".

## Where the food values come from

The [Swiss Food Composition Database](https://naehrwertdaten.ch/en/) and [USDA FoodData Central](https://fdc.nal.usda.gov), together over 440,000 foods, brands included. Grams estimated from words or a photo are estimates; say the grams if you know them. General information, not medical advice.

## Questions

**Can Claude or ChatGPT track calories without this?** They can guess calories in one chat, but they keep no log and look nothing up. With ScanMyMeals connected, the values come from food databases and every meal stays in your log. More in [Count calories with ChatGPT or Claude](https://scanmymeals.com/blog/count-calories-with-chatgpt).

**Which languages does it understand?** Foods can be named in English, German, French, Italian, Spanish and Portuguese.

**Is there a food lookup without an account?** Yes, our free [nutrition MCP server](https://github.com/scanmymeals/nutrition-mcp) answers what is in a food. It keeps no log.

**Is there an API?** Yes, a REST API with OpenAPI 3.1: [nutrition API documentation](https://api.scanmymeals.com/docs).

**What does the plugin collect?** Nothing. It is text and one address, and no code runs on your computer. Your data goes to ScanMyMeals, as the [privacy policy](https://scanmymeals.com/privacy) says.

## Support

[Contact](https://scanmymeals.com/contact) or info@scanmymeals.com. In the MCP Registry: `com.scanmymeals/nutrition`. [MIT license](LICENSE).
