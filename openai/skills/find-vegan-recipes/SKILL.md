---
name: find-vegan-recipes
description: Find, read and scale vegan recipes from vegandelight.stream. Use when someone asks for a vegan or plant-based recipe, has an ingredient to use up, or wants one of these recipes for a different number of people.
---

1. Call `search_recipes` with the dish or main ingredient. Indian and English names both work, such as chole or chickpeas.
2. Offer the best few matches with their links.
3. Call `get_recipe` for the chosen one. Pass `servings` for a number of people, or `multiplier` when the recipe has no serving count.
4. Copy amounts exactly. If the recipe gives none, say so instead of guessing.
5. If nothing matches, say that. Don't present another recipe as one from this site.
