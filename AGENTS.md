# Repository Guidelines

## Project Structure & Module Organization

This repository is currently a planning-first Home OS project for a household inventory data product. Keep high-level context in `README.md`. Requirements, scope, risks, and open questions belong in `docs/requirements/`; architecture, pipeline design, and target data-model notes belong in `docs/architecture/`. Root-level Markdown files such as `home_organization_categories.md`, `home_organization_tools.md`, and `ALLERGIES.md` capture supporting domain notes. If implementation begins, prefer adding clear top-level folders such as `data/`, `dbt/`, `src/`, `tests/`, and `notebooks/` rather than mixing generated or executable assets into `docs/`.

## Build, Test, and Development Commands

No build system or test runner is configured yet. Useful checks today are documentation and Git checks:

- `git status` shows changed files before committing.
- `rg "TODO|Open Question|Decisions Still Needed" docs *.md` finds unresolved planning items.
- `git diff -- README.md docs/` reviews documentation edits before a PR.

When tooling is added, document the canonical setup and test commands here before relying on them.

## Coding Style & Naming Conventions

Use Markdown for planning artifacts. Keep headings in title case, wrap lines naturally, and prefer concise bullets over long paragraphs. Use lowercase snake_case for future data objects and model names, for example `stg_amazon_orders`, `int_orders_unified`, and `mart_current_inventory`. Keep source-specific layers explicit: raw, staging, intermediate, and mart.

## Testing Guidelines

There are no automated tests yet. For documentation changes, verify links, headings, and terminology manually. For future dbt or pipeline work, add tests for primary keys, required relationships, non-negative inventory quantities, controlled status values, and storage-location vocabulary. Place implementation tests under `tests/` or the relevant tool-specific test directory.

## Commit & Pull Request Guidelines

The current history uses concise, descriptive sentence-style commits, for example `Initial planning docs for home inventory system`. Continue with present-tense summaries that name the changed area. Pull requests should include a short purpose statement, files changed, key decisions or open questions, and screenshots only when a UI, dashboard, or generated document is affected.

## Security & Configuration Tips

Treat purchase exports, household member details, allergy notes, addresses, tracking numbers, and tokens as sensitive. Do not commit raw retailer exports or secrets. Keep private configuration in ignored local files and document only sanitized schemas or examples.
