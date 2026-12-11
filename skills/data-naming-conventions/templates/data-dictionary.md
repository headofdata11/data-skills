# Data dictionary: `<schema>.<table>`

Copy this file once per table. The rows below are examples; replace them.

- **What one row is:** one customer order
- **Owner:** `<team or role>`
- **Primary key:** `order_id`
- **Last updated:** `<YYYY-MM-DD>`

## Fields

| Field | Type | Required | Description | Owner | `is_pii` |
|-------|------|----------|-------------|-------|----------|
| `order_id` | uuid | yes | Stable ID of the order, never reused | Sales | false |
| `customer_email` | text | no | Email the customer ordered with | Sales | true |
| `order_status_code` | text | yes | Current status, see allowed values | Sales | false |
| `amt_order_net` | numeric(18,2) | yes | Order total without VAT, in `currency_code` | Finance | false |
| `currency_code` | text | yes | ISO 4217 currency of the order | Finance | false |
| `created_at` | timestamp (UTC) | yes | When the row was first written | Engineering | false |

## Allowed values

| Field | Value | Meaning |
|-------|-------|---------|
| `order_status_code` | `open` | Placed, not shipped yet |
| `order_status_code` | `shipped` | Handed to the carrier |
