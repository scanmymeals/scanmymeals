---
name: day-check
description: Show how the day stands in ScanMyMeals and what still fits. Use for "how much protein is left", "what should I eat now", "how was today", or a question about one nutrient of the day.
---

# Check the day

1. Read the day with `get_day`. Answer the question that was asked first, in one line, with the number.
2. Then only what matters: calories and protein left, and the one or two vitamins or minerals that are furthest from their target. Not a list of everything.
3. If they want ideas, call `get_gap_fillers` (foods that close the gap) or `find_foods_by_nutrients` (rich in one nutrient). Suggest two or three foods with grams that fit what is left.

Amounts from the server are metric. If `get_profile` says units "us", convert them for the person.

A low value today is not a deficiency. No diagnosis, no targets below the ones ScanMyMeals works out, and for a medical question say that a doctor or dietitian is the right person.
