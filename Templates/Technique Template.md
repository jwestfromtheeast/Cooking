<%*
// ── Technique Template (Templater) ──────────────────────────────
// Prompts for metadata, builds frontmatter + tags, and files the
// note into Techniques/. Esc on any prompt uses a default.
let title = tp.file.title;
if (title.startsWith("Untitled")) {
  title = (await tp.system.prompt("Technique name (e.g. Poaching)")) ?? "New Technique";
}
const categories = ["basics","stovetop","oven","sauces","baking"];
const category = (await tp.system.suggester(categories, categories, false, "Category")) ?? "basics";
const diffs = ["easy","medium","hard"];
const difficulty = (await tp.system.suggester(diffs, diffs, false, "Difficulty")) ?? "medium";
const what = (await tp.system.prompt("What is it, in one sentence?", "")) ?? "";
const best = (await tp.system.prompt("Best for (e.g. thin fish fillets)", "")) ?? "";
if (title !== tp.file.title) { await tp.file.rename(title); }
await tp.file.move(`Techniques/${title}`);
-%>
---
aliases: []
category: <% category %>
difficulty: <% difficulty %>
date_added: <% tp.date.now("YYYY-MM-DD") %>
tags:
  - technique
  - technique/<% category %>
---

# <% title %>

> [!info]+ At a Glance
> **What it is:** <% what %>
> **Best for:** <% best %>
> **Category:** <% category %> · **Difficulty:** <% difficulty %>

## Why It Works



## Directions

1. 

## What to Look For

- 

## Common Mistakes

- 

## Used In

- 

**Quickest first, if you want to practice:**

```dataview
TABLE WITHOUT ID file.link as Dish, total_time + " min" as Time, difficulty as Difficulty, rating as "★"
FROM ("Recipes" OR "Components") AND (outgoing([[]]) OR [[]])
SORT total_time ASC
```

## Log

| Date | Dish | What I learned |
| ---- | ---- | -------------- |
|      |      |                |

## Sources

- 
