# Weekly publishing workflow (legitimate SEO)

This repo publishes **unique, helpful guides** about Google Play closed testing and Closed Test Pro.

## What we do (safe)

Each week:

1. Create a **draft branch**: `content/YYYY-Www-short-slug`
2. Add **one new unique article** under `guides/`
3. Update `README.md` index + `guides/INDEX.md` with a real link
4. Open a PR / merge into `main`
5. Keep the article live on `main` forever (stable URL)

That uses branches the way GitHub is meant to be used: **draft → review → publish**.  
Search engines should see the stable `main` pages, not a farm of near-duplicate branch tips.

## What we do not do

- Do not publish thin/duplicate posts only to inflate branch count
- Do not copy the same article onto many branches for “SEO weight”
- Do not doorway/spam pages that only funnel users with no unique value
- Do not invent Google Play policy outcomes or Closed Test Pro features

## Article quality bar

Every weekly guide must:

- Answer one real developer question
- Be fact-based (Closed Test Pro product facts + official Google Play guidance where relevant)
- Include clear headings and practical steps
- Link to related guides in this repo and, when useful, to https://closedtestpro.com
- Stay unique (no rewrite of last week with synonym swaps)

## Suggested cadence

| Week | Topic type | Example |
| --- | --- | --- |
| 1 | Requirement explainer | Why daily engagement matters in closed testing |
| 2 | Play Console how-to | Adding a Google Group to closed testers |
| 3 | Failure mode | Item not found / country availability |
| 4 | Product workflow | How Daily Testing works in Closed Test Pro |
| 5 | Comparison/education | Credits vs Sparks, Free vs Pro/Premium |

## Naming

```text
guides/YYYY-Www-short-slug.md
content/YYYY-Www-short-slug   # branch name
```

Example: `guides/2026-W49-closed-testing-daily-engagement.md`
