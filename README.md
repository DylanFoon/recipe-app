# Recipe App

Tick off the ingredients in your pantry and see which recipes you can make right now, and which ones you're only one or two ingredients away from.

> **Status:** early planning. Nothing is built yet; this README describes the plan.

## Planned features

- **Pantry list:** mark what you have, with staples like salt and oil assumed.
- **Recipe matching:** results sorted into *make now*, *1 away*, and *2 away*, with the missing ingredients shown.
- **Recipe collection:** a scraper gathers recipes from sites that allow it and links back to the original page.
- **Ingredient matching:** treats different names for the same thing, such as "scallions" and "green onions", as one ingredient.

## How it will work

1. The scraper collects recipes and saves them to a local database.
2. You mark what's in your pantry on a phone-friendly web page.
3. The app compares your pantry with each recipe and sorts the results by how many ingredients are missing.

## Planned tech

- Python
- [recipe-scrapers](https://github.com/hhursev/recipe-scrapers) for reading recipe pages
- FastAPI with simple HTML pages
- SQLite

## Planned structure

```
recipe-app/
├── scraper/        # finds, downloads, and reads recipe pages
├── matching/       # cleans up ingredient names and compares them to the pantry
├── web/            # pantry and results pages
├── data/           # local database (not committed) and ingredient synonyms
├── tests/
├── collect.py      # adds new recipes to the database
└── requirements.txt
```

## Roadmap

- [ ] Choose recipe sites and build the scraper
- [ ] Build the pantry list
- [ ] Match recipes to the pantry
- [ ] Test with a real pantry and fix bad matches

## Scraping rules

- Check each site's terms and `robots.txt` before adding it, and skip sites that don't allow scraping.
- Request pages slowly, and never work around blocks.
- Always link to the original recipe.
