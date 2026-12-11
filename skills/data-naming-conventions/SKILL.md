---
name: data-naming-conventions
description: Use when designing, reviewing or changing database tables for an in-house system - naming tables and fields, writing CREATE TABLE statements or migrations, choosing data types, keys or status values, documenting a schema, or announcing a schema change.
---

# Data Naming & Schema Conventions

**Audience:** teams building software in-house, and any AI assistant that proposes its table structure.

The source system stores **raw, complete operational data**. KPI logic (revenue definitions, "is this an active customer", etc.) stays in the transformation layer. The source system's job is to record facts cleanly and consistently. These conventions exist so that its tables can be loaded into a data warehouse with as little renaming and cleaning as possible.

Rules use **MUST / SHOULD** so they are easy to check. If the source system needs to break a MUST, tell the data team and any other dependent team first.

## How to use these rules

- **Proposing a schema:** follow every MUST. If a rule has to be broken, say which one and why.
- **Reviewing a schema:** for each problem, give the current name, the rule it breaks and a suggested name. List MUST violations first.
- **Changing a live schema:** renaming is a breaking change, so do not rename anything without the user's agreement. Follow sections 4 and 6.
- **Business-critical rules:** suggest an automated check (section 8).

---

## 1. General rules (fields and tables)

1. **lowercase `snake_case` only.** No camelCase, no spaces, no dashes, no umlauts or accents.
2. **English only**, full words. No cryptic abbreviations (`customer`, not `cust`). Accepted short forms: `id`, `amt`, `pct`, `utc`, but only combined with other words (`customer_id`, `pct_discount`), never alone. The one exception is `sku`, which can stand alone.
3. **Do not use SQL reserved words or bare generic words** as names.
   - Fields: `order_created_date`, `order_status_code`, not `date`, `status`.
   - Tables: `orders`, `users`, not `order`, `user`.
4. **Names say what the thing is**, without needing the table name for context. `customer_id`, not `id`. This includes the primary key (see section 2.1).
5. **Same concept = same name everywhere.** A SKU is always `sku`, a warehouse is always `warehouse_id` / `warehouse_code`. Never `article_number` in one table and `sku` in another.
6. **No renaming without notice** (see section 6).

---

## 2. Field naming

### 2.1 Keys and identifiers

| What | Convention | Example |
|------|-----------|---------|
| Primary key | `<singular_entity>_id` (never plain `id`) | `order_id` in `orders` |
| Foreign key | the **same name as the primary key it points to** | `order_items.order_id` |
| Business / human-readable number | `_number` | `order_number`, `invoice_number` |
| Short coded value | `_code` | `warehouse_code`, `country_code` |
| SKU | exactly `sku` | `sku` |
| External system ID | `<system>_<thing>_id` | `shopify_order_id`, `stripe_payment_id` |

- Every table MUST have a primary key that is **unique and never reused**.
- Primary keys SHOULD be stable surrogate IDs (UUID or bigint) and NOT a business value that can change (a SKU or an order number can be corrected later; the ID must not).
- Foreign keys MUST have the same data type as the key they reference.

### 2.2 Data type is part of the name (suffix / prefix)

The name tells you the type, so nobody has to guess.

| Data type | Convention | Example |
|-----------|-----------|---------|
| Boolean | `is_` / `has_` prefix, real `true`/`false` (never `0/1`, `'Y'/'N'`, `'yes'`) | `is_active_customer`, `has_discount` |
| Date (no time) | `_date` suffix | `order_created_date`, `delivery_date` |
| Timestamp | `_at` suffix, always **UTC** | `created_at`, `shipped_at` |
| Money | `amt_` prefix, plus `_net` / `_gross`, **always paired** with a `currency_code` field | `amt_unit_cost_net`, `currency_code` |
| Count / quantity of things | `number_of_` prefix (for aggregated counts) or `quantity` with a unit (for line quantities) | `number_of_orders`, `number_of_customers` |
| Quantity with a unit | unit as suffix | `weight_kg`, `length_cm`, `lead_time_days` |
| Percentage / ratio | `pct_` or `_rate`, stored as a fraction or percent **consistently** (document which) | `vat_rate`, `pct_discount` |
| Free text | `_name`, `_label`, `_description`, `_note` | `product_name`, `delivery_note` |
| Enumerated status / type | `_status_code`, `_type_code` (+ `_name` for display) | `order_status_code`, `payment_type_code` |
| JSON / blob | `_json` suffix (and avoid it for anything KPIs need) | `raw_payload_json` |

### 2.3 Timestamps and dates

- Timestamps are stored in **UTC** with timezone info. Never store local time without a zone.
- Use verbs in the past tense so the meaning is clear: `created_at`, `updated_at`, `shipped_at`, `received_at`, `cancelled_at`, `paid_at`.
- Do not use bare `date`, `time`, `timestamp`.
- Distinguish **business time** from **system time**:
  - `paid_at` / `shipped_at` = when it happened in the real world.
  - `created_at` / `updated_at` = when the row was written in the system.

### 2.4 Money

- Store amounts as **exact decimals** (`numeric`/`decimal`), never as floats.
- Always store the amount in the **transaction currency** plus a `currency_code` (ISO 4217, e.g. `EUR`).
- State net vs gross in the field name where VAT applies: `amt_item_net`, `amt_item_gross`.

### 2.5 Status, type and flag fields

- Use a **fixed, documented list of values** (an enum or a reference table), lowercase, `snake_case`: `open`, `in_transit`, `closed`.
- Never free-text typed status values.
- Adding a **new** value is a change the data team and any other dependent team must be told about (see section 6), because downstream filters (for example "is this order completed") depend on the list.
- Flags that drive reporting logic (`is_active_customer`, `is_test_order`) MUST be kept current, and the system SHOULD warn when a value looks wrong.

---

## 3. Table naming

| Rule | Convention | Example |
|------|-----------|---------|
| Case / form | lowercase `snake_case`, **plural** noun for entity tables | `orders`, `products`, `warehouses` |
| Line / child tables | `<parent>_items` | `order_items`, `purchase_order_items` |
| Many-to-many link tables | `<a>_<b>` (both entities, alphabetical or natural order) | `product_bundle_components` |
| Event / movement tables (append-only, one row per event) | name ends in `_events` or `_movements` | `stock_movements`, `goods_receipt_events` |
| Snapshots (copy of state at a point in time) | end in `_snapshots` and carry a `snapshot_date` | `stock_level_snapshots` |
| History of changes to master data | end in `_history` (kept as is, it has no plural), carry `valid_from_at` / `valid_to_at` | `product_cost_history` |
| Reference / lookup tables (fixed lists) | are plural like any other table | `payment_types`, `order_statuses` |
| Domain grouping | group by schema (dataset), not by name prefix | schema `inventory`, table `stock_movements` |

Additional rules:

- **Grouping by schema**, not by prefix: e.g. `inventory.stock_movements`, not `inventory_stock_movements`.
- **No version or environment suffixes** in table names (`_v2`, `_new`, `_old`, `_tmp`, `_final`).
- **No technical prefixes** such as `tbl_` or `t_`.
- Tables must not copy the naming of another system (e.g. cryptic transaction codes like `TX07`). Use business names.

---

## 4. Type stability contract

This is the most important section for the data team and any other team that depends on the data.

1. **A field's data type MUST NOT change.** A field named `amt_unit_cost_net` is a `numeric` today and stays a `numeric`.
2. **If a type must change, the data team and any other dependent team must be notified before it ships**, with the table, field, old type, new type and date. This includes widening a type (`int` to `bigint`) and changing precision.
3. **If a field's meaning or unit changes, it gets a new name** and the old field is deprecated. Example: `weight_g` becomes `weight_kg` as a *new* column, not a silent change of values in the old column.
4. **Never reuse a field for a different purpose.**
5. **Removing or renaming a field** is a breaking change and follows the same notice rule. Prefer *add new, deprecate old, remove later* over rename in place.
6. **Enum value changes** (new, renamed or removed values) are also treated as schema changes.

Why: downstream models hard-depend on types. A column that silently changes from number to text breaks joins, sums and dashboards, often without an error message.

---

## 5. Master data and history

- **Valid-from / valid-to** on values that change over time (product cost, product status, product category): `valid_from_at`, `valid_to_at`. The current row has `valid_to_at` null (or a far-future value; pick one and document it).
- **Each business-critical value in one place, with one owner.** For example, product cost lives in a single table (`amt_unit_cost_net` + `currency_code`).
- **Movement tables are append-only**: corrections are new rows (a reversing entry), not edits of old rows.

---

## 6. Change process

- The schema lives in a **versioned, reviewable place** (migrations in the source system's repository).
- The data team and any other dependent team are notified of: new / removed / renamed tables or fields, type changes, enum value changes, and meaning changes.
- A short **data dictionary** (table, field, type, description, owner) is kept for every table and field that the data team or any other dependent team uses. Descriptions are written once at creation time.
- Breaking changes need advance notice; additive changes (new nullable fields, new tables) are fine without delay but must still be announced.

---

## 7. PII (personal data)

- Fields containing personal data are marked in the data dictionary (`is_pii = true`): names, emails, phone numbers, addresses, IPs.
- Raw PII may exist in the source system, but must sit in clearly identifiable fields (`customer_email`, `shipping_street`), not mixed into free-text notes.
- The data team hashes PII before it reaches reporting; the source system does not need to hash it.

---

## 8. Guidance is not enforcement

These conventions are proposals. An AI assistant can skip a rule, misread it or lose track of it in a long session, and so can a person. Do not rely on them alone for anything business-critical.

Put automated checks in your pull requests, and make them **required** so a failing check blocks the merge:

| What could go wrong | Check that catches it |
|---------------------|-----------------------|
| Names break the conventions | A linter or script that checks new table and field names in migrations |
| A type changes, or a field is renamed or removed | A CI step that compares the schema before and after, and fails on breaking changes |
| A table has no primary key | A CI query against the schema of a test database |
| A change ships without notice | A required reviewer from the data team on migration files |
| Wrong values reach production | Database constraints (`NOT NULL`, `UNIQUE`, `CHECK`, foreign keys) |

Rule of thumb: **if breaking a rule would cost money or trust, let a check enforce it, not a prompt.**
