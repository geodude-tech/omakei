# Spec: Tuition category

_Status: forward spec, then built (2026-12-03, branch `feat/tuition-category`).
[categorization.md](categorization.md) and [ledger.md](../ledger.md) take
precedence._

## Objective

Add a `tuition` spending category, displayed as **Tuition**, so school charges
can be filed under their own name instead of Other.

**Not in scope:** a user-defined taxonomy, a new group, default rules for school
or university names (those merchants also sell books, tickets, and parking),
treating tuition as a bill, and any schema or route change.

## Rules

1. `tuition` is a first-class category id. `omakei-categorize.mjs` accepts it,
   the bar and editor dropdowns offer it, and summaries show spent tuition as
   "Tuition".
2. It belongs to the `living` group, after `pets`.
3. A description that contains the identifier `tuition` matches the shipped
   default rule and files as `tuition`. Broader school names stay unmatched, so
   you can pin one charge or write a narrower rule.
4. Recurring tuition is not classified as a bill. One-off fees and term payments
   share the category. Recurring ones can still appear under other recurring
   charges.
5. Existing ledgers pick up the row on the next write. The `categories` table is
   rewritten from `CATEGORIES` on every save. There is no schema version bump.

## Data model

No new tables or fields. Add one entry to `CATEGORIES` in
`src/lib/finance/categories.ts`:

	{ id: "tuition", name: "Tuition", group: "living" }

Keep the category table in `docs/ledger.md` and `CATEGORY_NAMES` in `Model.js`
in the same order. `ledger-contract.test.ts` enforces the doc table.
`scripts/model.test.mjs` enforces the bar list.

## UI

The editor `CategorySelect` and the bar dropdown both read from `CATEGORIES` or
`CATEGORY_NAMES`. Chart colors stay a rotating 7-color palette. There is no
per-category color list.

## Privacy

No new files, routes, env vars, or network. Tests use invented merchants and
amounts. Real names and amounts stay out of the repository.

## Test plan

- The category table in `docs/ledger.md` matches `CATEGORIES`, including
  `tuition`.
- `Model.categoryOptions` offers `tuition` / `Tuition` in that same order.
- The `categories` table written on save includes `tuition`.
- `assignCategory` files an invented campus tuition line as `tuition`, and
  leaves a school name that does not contain that word uncategorized.
- `categoryTotals` reports tuition spend under the name "Tuition".
- `omakei-categorize.mjs` accepts `tuition` and still refuses an unknown id.
- The QML harness dropdown includes Tuition (placeholder plus 21 categories).

## Open questions

None. Tuition is kept out of the bill list on purpose.
