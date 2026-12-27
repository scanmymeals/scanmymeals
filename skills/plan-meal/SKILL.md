---
name: plan-meal
description: Plan a meal in ScanMyMeals that fits what is left of the day, with portions worked out in grams. Use for "what can I cook tonight", "make this fit my macros", "how much rice and chicken".
---

# Plan a meal

1. `get_day` shows what is left. `list_saved_meals` and `list_recipes` show what they like and already cook; start there.
2. Choose foods (or take the ones they name), find them with `search_foods`, then let `solve_portions` work out the grams for the calories and protein that are left. Don't do that sum yourself.
3. Show the meal as a short list with grams, and the total for calories, protein, carbs and fat.
4. When they say yes: `plan_meal` puts it into the plan, `log_foods` logs it if they are eating it now. `save_meal` keeps it for next time.

Respect what they avoid (`get_profile`). For an allergy, tell them to check the label: food data is never proof that something is free of an allergen.
