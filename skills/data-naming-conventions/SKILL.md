---
name: data-naming-conventions
description: Use when designing, reviewing or changing database tables for an in-house system - naming tables and fields, writing CREATE TABLE statements or migrations, choosing data types, keys or status values, documenting a schema, or announcing a schema change.
---

# Data Naming Conventions

Design source tables so analysts can read them without decoding them. The source system stores raw, complete facts. KPI logic stays in the transformation layer.

Read [references/naming-conventions.md](references/naming-conventions.md) before proposing or reviewing a schema. It holds the full rules. Below are the ones that matter most.

## Core rules

| Thing | Rule | Example |
|-------|------|---------|
| All names | lowercase `snake_case`, English, full words, no SQL reserved words | `orders`, not `Order` |
| Primary key | `<singular_entity>_id`, never plain `id`, never reused | `order_id` |
| Foreign key | same name and type as the key it references | `order_id` |
| Boolean | `is_` / `has_`, real true/false | `is_active_customer` |
| Date | `_date` | `delivery_date` |
| Timestamp | `_at`, past tense, UTC | `shipped_at` |
| Money | `amt_` + `_net` / `_gross`, exact decimal, with `currency_code` | `amt_item_net` |
| Measured quantity | unit as suffix | `weight_kg` |
| Status / type | `_status_code` / `_type_code`, from a fixed documented list | `order_status_code` |
| Entity table | plural noun, grouped by schema and not by prefix | `inventory.products` |
| Line table | `<parent>_items` | `order_items` |
| Event / movement table | ends in `_events` / `_movements`, append-only | `stock_movements` |

**Same concept, same name, everywhere. A field's type or meaning never changes silently:** add a new field and deprecate the old one.

## Proposing a schema

1. Read the full conventions.
2. Write the tables, following every MUST.
3. Check the result against each section of the conventions and fix what fails.
4. Add a data dictionary entry for each table: field, type, description, owner. Mark personal data.
5. If a rule has to be broken, say which one and why.

## Reviewing a schema

Report each problem as: current name, rule broken, suggested name. List MUST violations first. Do not rename fields in a live system without the user's agreement, because renaming is a breaking change.

## Changing a live schema

Before the change ships, write a short notice for the data team and any other dependent team: table, field, what changes, old and new, date. New or removed status values count as schema changes.

## Guidance is not enforcement

This skill guides the work but cannot guarantee that every rule is followed. Say so when a rule is business-critical, and suggest an automated pull request check or a database constraint for it. See section 8 of the conventions.
