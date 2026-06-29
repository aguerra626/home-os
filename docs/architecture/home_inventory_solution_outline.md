# Home Inventory End-to-End Solution Outline

## Design Principle

Start with a low-friction batch pipeline that works from exported files and manual enrichment. Do not depend on live retailer APIs for the first version.

## Proposed End-to-End Flow

1. Source collection
2. Raw landing
3. Standardization
4. Entity resolution and inventory logic
5. Curated marts
6. Consumption layer

## Layer 1: Source Collection

Expected inputs:

- Amazon order history export
- Walmart order history export
- Optional shipment notification files
- Optional manual household inventory file
- Optional storage location mapping file

Collection pattern:

- Drop files into a controlled folder structure by source and extract date
- Preserve the original files unchanged
- Register basic metadata such as source name, extract timestamp, and filename

## Layer 2: Raw Landing

Purpose:

- Preserve exact source structure
- Support traceability and reprocessing
- Avoid early transformation loss

Suggested raw objects:

- `raw_amazon_orders`
- `raw_walmart_orders`
- `raw_shipment_events`
- `raw_manual_inventory_overrides`

## Layer 3: Standardization

Purpose:

- Convert source-specific data into a common retailer-neutral schema

Suggested standardized models:

- `stg_amazon_orders`
- `stg_walmart_orders`
- `int_orders_unified`
- `int_order_lines_unified`
- `int_shipments_unified`

Standardization rules:

- Normalize dates, statuses, currency, and quantity fields
- Create source-stable surrogate keys
- Retain source identifiers for lineage
- Flag parse issues instead of silently dropping rows

## Layer 4: Inventory Logic

Purpose:

- Infer what is currently owned and where it belongs

Suggested logic areas:

- Product matching across retailers
- Delivered versus pending state resolution
- Return and cancellation handling
- Quantity-on-hand derivation
- Storage location assignment
- Manual override application

Suggested intermediate or curated models:

- `int_product_resolution`
- `int_inventory_events`
- `mart_current_inventory`

## Layer 5: Curated Data Products

Primary marts:

- `mart_current_inventory`
- `mart_pending_deliveries`
- `mart_recent_purchases`
- `mart_duplicate_purchase_candidates`
- `mart_unassigned_locations`

## Layer 6: Consumption Layer

Potential interfaces:

- dbt docs for model lineage and documentation
- BI dashboard for household operations
- Searchable table or spreadsheet extract
- Lightweight app later if the workflow proves valuable

## Recommended MVP Architecture Decisions

- Use batch file ingestion, not real-time ingestion
- Keep raw files immutable
- Separate raw, staging, intermediate, and mart layers
- Use manual override tables for corrections rather than hard-coding exceptions
- Treat storage location as a first-class dimension early

## Example Manual Enrichment Tables

- `seed_storage_locations`
- `seed_household_members`
- `seed_product_aliases`
- `seed_inventory_overrides`

## Example Inventory State Logic

An item may be considered on hand when:

- an order line exists
- the shipment is delivered
- the item is not fully returned
- the item is not marked disposed or consumed

This is only a starting business rule and will need refinement after sample data review.

## Suggested Repository Evolution

Near term:

- Add sample input contracts for Amazon and Walmart
- Create source-to-target mappings
- Define canonical status values
- Create a glossary for inventory terms

After sample files are available:

- Implement staging models
- Build sample seeds for locations and overrides
- Add dbt tests for key fields and relationships
- Publish initial docs and lineage

## Decisions Still Needed

- Preferred orchestration tool, if any
- Storage location granularity
- Canonical product matching rules
- Whether consumables and durable goods should use different inventory logic
- Where the first user-facing output should live
