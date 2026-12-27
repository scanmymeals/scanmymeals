---
name: log-food
description: Log what somebody ate or drank to ScanMyMeals, from words, a photo of a plate, a label or a receipt. Use when they say what they had ("two eggs and rye bread for breakfast"), send a picture of food, or want an entry changed or taken back.
---

# Log food

1. **Split the meal into single foods**, each with an amount. No amount given: estimate a normal portion in grams from the words or the picture. Oil, butter, sauces and dressings count; ask about them only when they would change the day clearly.
2. **Search every food** with `search_foods`. Take the closest match, raw or cooked as it was eaten. No match: try a simpler word, then `create_food` with the values from a label. Never invent the values of a food.
3. **Log all foods in one call** with `log_foods`: meal, date, grams. "Today" and "yesterday" are understood and follow the person's own time zone. A meal they saved goes in with `log_meal`.
4. **Say what was logged in one or two lines**: foods with grams, and what is left of the day for calories and protein. Say which grams were your estimate.

Changes: `update_log_entry` for an amount, `delete_log_entry` for one entry, `undo_log_change` when the last step was wrong. Water goes to `add_water`.

Don't ask for a confirmation before logging something the person clearly said they ate; it can be taken back. Do ask before anything is deleted.
