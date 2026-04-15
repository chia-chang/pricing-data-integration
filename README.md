# Pricing Data Integration

Rebuilding a promotional pricing pipeline that consolidates competing offer sources into a single, auditable weekly price.



## Overview

Grocery retailers manage pricing across multiple promotional channels simultaneously: manufacturer campaigns, store-level non-campaign offers, and special discount programs. Each source has different date ranges, offer types, and price levels. The challenge isn't just integrating them,  but applying the right business rules when they conflict.

This project builds a weekly pricing pipeline that:
- Ingests and cleans four source tables (Campaign Offers, Non-Campaign Offers, Special Discounts, Product List Price)
- Generates a SKU × menu week grid covering a defined promotional window
- Resolves price conflicts using a priority ruleset
- Outputs a clean, validated pricing file ready for downstream use



## Objective

The core challenge is resolving pricing conflicts across four data sources to find the correct price for each SKU each week within `2024-03-01` to `2024-04-25`.

The key decision is what happens when Campaign and NonCampaign offers overlap: NonCampaign is always ignored. Campaign prices are intentional. They represent planned promotional commitments and should take precedence over discounts that are always on. Special Discounts, by contrast, are always active and always considered regardless of which other sources apply.



## Pricing Priority Logic

```
1. Campaign offer exists for that week:
   → Ignore NonCampaign
   → final price = min(Campaign price, Special Discount price)

2. No Campaign offer:
   → final price = min(NonCampaign price, Special Discount price)

3. No offers at all:
   → final price = List Price  |  promo_type = LIST_PRICE
```

BOGO offers list the bundle price for two units. These are halved before any comparison to ensure a fair per-unit basis across offer types.



## Process

### Data Cleaning

| Issue | Fix |
|---|---|
| Trailing empty rows | Dropped with `dropna(how='all')` |
| `sales_price` stored as `$X.XX` string | Stripped `$`, cast to numeric |
| Date columns as object type | Converted with `pd.to_datetime` |



### Approach

**Step 1 — Generate menu weeks**
Menu weeks run Friday to Thursday. `pd.date_range` with `freq='W-FRI'` generates all Fridays from `2024-03-01` to `2024-04-25`, giving 8 weeks in total.

**Step 2 — Build base grid & join sources**
A full cross-join of all SKUs from `ProductListPrice` against all menu weeks creates the base. Each offer source is joined by SKU and filtered to rows where the offer's date range overlaps the menu week (`promo_start ≤ week_end` and `promo_end ≥ menu_week`). Where multiple offers exist for the same SKU and week, the lowest price is selected before any priority logic is applied.

**Step 3 — Apply priority rules**
Boolean flags (`has_camp`, `has_non`, `has_spec`) indicate whether each source produced a price for that row. `np.select` evaluates conditions top-down in the order described above.

---

## Output

**`integrated_data.csv`** — one row per SKU per menu week

| Column | Description |
|---|---|
| `menu_week` | Week start date (Friday) |
| `sku_id` | Product identifier |
| `sku_name` | Product name |
| `promo_type` | Source and offer type applied (`CAMPAIGN`, `NON_CAMPAIGN`, `BOGO`, `LIST_PRICE`, etc.) |
| `end_price` | Final resolved price for the week |

---

## Technologies Used

- Python 3.x
- pandas & NumPy

---

made with ✨ + 🌿 + 💛 by Chia Chang
