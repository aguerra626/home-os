# Home Inventory Data Product Requirements

## Purpose

Design an end-to-end data pipeline and data product that helps a household track what was ordered, what arrived, what is currently owned, where items are stored, and what may need follow-up, replenishment, return, or disposal.

## Problem Statement

Household inventory is fragmented across shopping platforms, shipment emails, delivery updates, and memory. This creates avoidable friction:

- Items are ordered but hard to track once delivered
- House members may duplicate purchases because current inventory is unclear
- Important details such as warranty, return windows, or storage location are not centralized
- It is difficult to answer simple questions such as "Do we already own this?", "Where is it?", and "When did we buy it?"

## Primary Goal

Create a trusted household inventory record that connects order history, shipment events, item attributes, and physical storage locations into a usable data product.

## Key Users

- Household organizer who wants a complete inventory view
- Shopper who wants to avoid duplicate purchases
- Household member who needs to locate items quickly
- Decision-maker who wants to understand spending, usage, and replenishment needs

## Initial Source Systems

- Amazon order history
- Walmart order history

## Likely Future Source Systems

- Email confirmations and shipment notifications
- Package tracking providers
- Photos or barcode scans
- Manual entry for gifts, in-store purchases, and legacy household items

## Core Questions The Data Product Should Answer

- What items have been ordered?
- Which orders have shipped, arrived, been returned, or been canceled?
- What do we currently own?
- How many units do we have?
- Where is each item stored?
- Who bought the item and who uses it?
- When was it purchased and for how much?
- Is the item consumable, durable, seasonal, or replaceable?
- Does the item have a warranty, return window, or subscription/replenishment pattern?

## Core Business Entities

### Order

A purchase event made through a retailer.

Candidate attributes:

- `order_id`
- `retailer_name`
- `order_date`
- `buyer_name`
- `payment_method` if available
- `order_total_amount`
- `currency_code`
- `order_status`

### Order Line Item

An individual product purchased within an order.

Candidate attributes:

- `order_line_id`
- `order_id`
- `source_product_id`
- `product_name`
- `brand_name`
- `quantity_ordered`
- `unit_price`
- `extended_price`
- `seller_name`
- `category_name`
- `product_url`

### Shipment

A fulfillment record tied to one or more order line items.

Candidate attributes:

- `shipment_id`
- `order_id`
- `shipment_date`
- `carrier_name`
- `tracking_number`
- `delivery_status`
- `delivered_date`
- `shipping_address_label`

### Inventory Item

A normalized representation of an owned item in the household.

Candidate attributes:

- `inventory_item_id`
- `canonical_item_name`
- `brand_name`
- `household_category`
- `storage_location_id`
- `quantity_on_hand`
- `unit_of_measure`
- `ownership_status`
- `condition_status`
- `purchase_date`
- `purchase_price`

### Storage Location

A physical place in the home where items are stored.

Candidate attributes:

- `storage_location_id`
- `location_name`
- `room_name`
- `container_name`
- `location_type`

### Household Member

A person associated with purchase, use, or ownership.

Candidate attributes:

- `household_member_id`
- `member_name`
- `role_type`

## MVP Scope

The MVP should prioritize visibility over perfection.

### In Scope

- Load Amazon and Walmart order history exports or manually captured files
- Standardize orders, order lines, and shipment records into a common schema
- Build a first-pass inventory table that estimates what is currently owned
- Track storage location at a coarse level such as room, closet, garage, pantry, or bin
- Surface important lifecycle fields such as purchased date, delivered date, status, and quantity
- Publish simple analytics views for recent purchases, current inventory, and unresolved shipments

### Out of Scope For MVP

- Real-time API integrations
- Full OCR or computer vision ingestion
- Perfect item matching across all retailers
- Advanced consumption forecasting
- Smart-home automation
- Full financial reconciliation

## Data Product Outputs

The first data product should likely include these curated outputs:

- `fct_orders`
- `fct_order_line_items`
- `fct_shipments`
- `dim_products`
- `dim_storage_locations`
- `dim_household_members`
- `mart_current_inventory`
- `mart_pending_deliveries`
- `mart_recent_purchases`

## Suggested KPI Candidates

- Count of active inventory items
- Count of pending deliveries
- Percentage of delivered items assigned to a storage location
- Duplicate purchase candidates
- Inventory value on hand
- Consumable items below threshold

## Data Quality Expectations

- Every order line should map to a retailer and order
- Delivered shipments should have a delivery date when available
- Inventory quantity should never be negative
- Storage location should use a controlled vocabulary when assigned
- Product matching logic should be transparent and overrideable

## Governance Considerations

- Preserve raw source files as source-of-truth artifacts
- Track ingestion date and source filename for lineage
- Separate raw, standardized, and curated layers
- Maintain documented assumptions for ownership and on-hand quantity logic
- Design for manual corrections where source data is incomplete

## Initial Risks

- Order exports may be inconsistent across retailers
- Some shipments may map imperfectly to line items
- Returned or consumed items may be hard to infer automatically
- Household inventory logic may require manual adjustments to stay trustworthy

## Open Questions

- What export format is available from Amazon and Walmart today: CSV, HTML, PDF, email, screenshots, or manual copy/paste?
- Is the first goal historical inventory reconstruction, forward-looking tracking, or both?
- Should the system track consumables separately from durable goods?
- Do we need room-level location tracking only, or exact bin/container tracking?
- How important is per-person ownership versus shared household ownership?
- Should gifts, donations, and disposals be modeled in the first release?
- Is the preferred user experience a dashboard, a searchable table, a mobile-friendly sheet, or all three over time?

## Recommended MVP Success Criteria

- A household member can search whether an item was purchased
- A household member can see whether an item is expected, delivered, or returned
- A household member can see a best-known storage location for important items
- The system can produce a curated current inventory dataset from source purchase data plus light manual enrichment
