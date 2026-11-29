# Plate & Price

A halal food log that tracks **what you eat and what it costs**, works out how much
protein you need, and plans a week or a month of meal prep against a budget.

No accounts, no server, no analytics. One HTML file, one data file, and a service
worker. Everything you log stays in your browser.

**Live:** `https://fohady.github.io/plate-and-price/`

---

## What it does

| Tab | |
|---|---|
| **Today** | Calorie ring against target, spend against a daily budget, macro bars, meals by time of day |
| **Add** | Search 172 foods, scan a barcode with the camera, or re-log something recent |
| **Recipes** | 72 recipes across 11 cuisines, sorted by cost, protein, calories or time. Build one shopping list from several at once |
| **Plan** | Your protein target from bodyweight and training, the cheapest ways to close today's gap, and a budget meal-prep planner |
| **Insights** | Spend and calorie trends, cost per 1,000 kcal, cost per 100 g protein, and where the money actually went |

Pantry — where every price lives — is the cabinet button in the header.

## The two ideas it is built around

**Cost is a first-class nutrient.** Every food carries a price per kilogram, so every
recipe knows what a serving costs, and every day knows what it cost. Change one price in
Pantry and all 72 recipes reprice themselves. The interesting number falls out of that:
cost per 100 g of protein, which is what you actually care about when food is expensive.

**History must not move.** When you log something, the per-100 g nutrition *and* the
price are frozen onto that entry. Editing a price changes every recipe and every future
entry, but never rewrites what last month cost. Otherwise the spending history is
fiction.

## Dietary scope

No pork and no alcohol appear anywhere — not in the food library, not as an ingredient,
not in a method step. Meat assumes halal-certified sourcing. Anything you add yourself is
yours to control.

## Money

Everything is in Canadian dollars. The seeded prices are per-kilogram estimates for a
Toronto grocery run: a USD reference converted at about 1.38, then adjusted upward for
dairy (supply management) and produce (import premium).

**They are starting points, not quotes.** Pantry exists so you can replace them with what
you actually pay, and everything downstream reprices the moment you do.

## Barcode scanning

Scan → check your pantry → if it is new, ask [Open Food Facts](https://world.openfoodfacts.org/)
→ save the product locally. The second scan of the same product is instant and works
offline. You set the price once.

Live camera scanning uses the browser's Barcode Detection API: Chrome and Edge have it,
**Safari does not yet**, so on iPhone you get a field to type the digits into and the
lookup still works. The camera needs https, which GitHub Pages gives you.

## Importing a food or a recipe

Restaurant meals have no reliable nutrition data — Shelby's, for instance, publishes a
menu but no nutrition panel, and generic "shawarma" figures online range from 428 to
1390 calories. So rather than guess in-app, anything worked out elsewhere comes in
through an import.

Two ways in:

- **A link.** Open `…/#import=<base64url>` and the app shows what arrived, costed and
  broken down, before anything is saved.
- **Paste.** Pantry → *Paste an import*, and drop in either the link or the raw JSON.

Shape:

```json
{ "food": { "name": "Shelby's Chicken Shawarma Wrap", "category": "Your foods",
            "kcal": 175, "protein": 11.3, "carbs": 16.3, "fat": 7.0,
            "fiber": 1.3, "sugar": 1.3, "sodium": 375,
            "servingG": 400, "servingLabel": "1 wrap", "pricePerKg": 37.50,
            "estimated": true, "note": "what was assumed" } }
```

Nutrition is **per 100 g**, same as everywhere else in the app; `servingG` is how big one
portion is. For a recipe, send `{ "recipe": { … } }` with `ingredients` as
`{ "food": "<id from data.js>", "grams": N }` — unmatched IDs are dropped and reported
rather than silently zeroed.

Imports are marked **estimated** unless `"estimated": false`, and carry that tag wherever
they appear. Everything is clamped and sanitised on the way in, because a URL is
untrusted input.

## Running it

Clone and open `index.html` — that is the whole thing. It works from `file://` too,
except for the service worker and the camera, which both require a real origin.

To change the food or recipe tables, see [`build/README.md`](build/README.md):

```sh
python3 build/make_data.py    # tables -> data.js
python3 build/make_site.py    # src/*  -> index.html
```

No dependencies, no build toolchain, no `node_modules`.

## Publishing it

The repo is ready to push as-is. It is deliberately left uncommitted so the first commit
is yours:

```sh
cd plate-and-price
git init -b main
git add -A
git commit -m "Plate & Price"
gh repo create plate-and-price --public --source=. --push
```

Then in **Settings → Pages**, set the source to **GitHub Actions**. The included
workflow deploys on every push to `main`. If you would rather not use Actions, pick
**Deploy from a branch → main → / (root)** instead and delete
`.github/workflows/pages.yml` — the `.nojekyll` file is already there so Pages serves the
folder untouched.

Without `gh`, create the repo on github.com and:

```sh
git remote add origin https://github.com/Fohady/plate-and-price.git
git push -u origin main
```

## Layout

```
index.html              the whole app, generated
data.js                 172 foods and 72 recipes, generated
sw.js                   offline shell — bump CACHE when you rebuild
manifest.webmanifest    makes it installable
icons/                  SVG source plus rendered PNGs
build/
  foods.py newfoods.py          food tables
  recipes.py newrecipes.py      recipe tables
  make_data.py                  -> data.js
  src/part1.html                head and stylesheet
  src/part2.html                markup and app code
  src/online.js                 camera and Open Food Facts
  make_site.py                  -> index.html
.github/workflows/pages.yml
```

## Known limits

- Nutrition figures are approximate reference values for common raw or as-purchased
  forms. Fine for tracking trends, not for clinical use.
- Protein targets come from bodyweight × an activity band (1.0–1.4 sedentary through
  2.0–2.4 lifting in a deficit). General sports-nutrition guidance for healthy adults,
  not medical advice.
- The planner only knows whole batches, so it usually overshoots the servings you asked
  for by a few. It tells you how many are spare.
- The shopping list gives recipe quantities, not pack sizes. You cannot buy 212 g of
  chicken.
- Your log lives in this browser's `localStorage`. Use **Insights → Copy backup** before
  switching devices or clearing site data.
- Fonts load from Google Fonts, so offline the page falls back to the system stack.
  Self-host them if that bothers you.
- Currency is hard-coded to CAD.

## Licence

MIT — see [LICENSE](LICENSE).
