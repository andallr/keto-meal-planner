# 🥩 Keto Meal Planner

A beautiful, fully functional weekly keto meal planning tool. Single HTML file — no server, no dependencies, no setup.

---

## What It Does

- **7-day meal grid** — Plan Breakfast, Lunch, Dinner, and Snacks for Monday through Sunday
- **Click any cell** to open the meal picker and assign a meal from your library
- **15 pre-loaded keto-friendly meals** ready to use out of the box
- **Daily macro totals** per column — Protein / Fat / Net Carbs / Calories
- **Color-coded net carbs** — green (≤20g strict keto) / yellow (20–30g) / red (>30g)
- **Weekly summary bar** — daily averages + "Keto Compliant" badge (avg ≤25g net carbs/day)
- **Shopping list generator** — groups ingredients by all meals planned this week + copy to clipboard
- **LocalStorage persistence** — your plan and custom meals survive page refreshes
- **Print-ready** — clean print layout strips buttons and chrome

---

## How to Run

Just open the file in any modern browser:

```
open index.html
```

Or serve locally:

```bash
npx serve .
# → http://localhost:3000
```

No build step. No npm install. No server required.

---

## How to Add Meals to the Library

1. Click **📚 Library** in the top-right header
2. Switch to the **+ Add Custom Meal** tab
3. Fill in: name, protein (g), fat (g), net carbs (g), calories
4. Optionally paste your ingredients (one per line) — these appear in the shopping list
5. Click **Add to Library**

Your custom meals persist in localStorage and can be deleted from the Browse tab.

---

## Pre-loaded Keto Meals

| Meal | Protein | Fat | Net Carbs | Calories |
|------|---------|-----|-----------|----------|
| Scrambled Eggs + Bacon (3 eggs, 3 strips) | 28g | 32g | 1g | 410 |
| Avocado + Fried Eggs (2 eggs, 1 avocado) | 14g | 30g | 4g | 370 |
| Bulletproof Coffee | 1g | 28g | 0g | 255 |
| Ribeye Steak (8oz) | 52g | 40g | 0g | 570 |
| Grilled Salmon (6oz) | 34g | 18g | 0g | 310 |
| Ground Beef Bowl | 38g | 42g | 3g | 530 |
| Chicken Thighs w/ Butter | 36g | 30g | 0g | 420 |
| Caesar Salad w/ Chicken | 32g | 24g | 4g | 360 |
| BPC Protein Shake | 20g | 14g | 2g | 215 |
| Pepperoni + Cheese Snack Plate | 18g | 26g | 1g | 310 |
| Pork Rinds + Guacamole | 12g | 22g | 3g | 255 |
| Bacon-Wrapped Asparagus | 14g | 18g | 3g | 230 |
| Deli Turkey Roll-Ups w/ Cream Cheese | 22g | 16g | 2g | 240 |
| Macadamia Nuts (1oz) | 2g | 22g | 1g | 205 |
| Zucchini Noodles + Ground Beef Bolognese | 30g | 24g | 6g | 360 |

---

## What to Change / Improve Next

- **Multiple plans / profiles** — track different people or diet phases
- **Drag-and-drop** meal reordering across the grid
- **Macro goals** — set custom daily targets (protein, fat, carbs) and show % progress per day
- **Recipe detail modal** — expand a meal to see full recipe / cooking notes
- **Photo uploads** for custom meals (stored as base64 in localStorage)
- **Export to CSV** — download the week's plan as a spreadsheet
- **Meal categories** — tag meals (breakfast-only, quick, batch-cook) for filtered picking
- **Copy week** — duplicate this week's plan to next week
- **PWA** — add service worker + manifest for offline install on mobile
- **Cloud sync** — backend (Supabase / Turso) to sync across devices

---

## Stack

Pure HTML + CSS + JavaScript. Zero dependencies. Zero build step. LocalStorage for persistence.

Built overnight by the OpenClaw overnight builder. March 2026.
