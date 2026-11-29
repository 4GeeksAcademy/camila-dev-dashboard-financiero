---
name: financial-dashboard-data-pipeline
description: Apply when changing, reviewing, or debugging the path from the financial metrics API to dashboard KPIs and monthly charts in this repository.
---

# Financial dashboard data pipeline

## Goal

Preserve the repository's data contract and calculations from the FastAPI metrics endpoint through the TypeScript financial utilities to the dashboard UI. Use this skill for changes to the metrics payload, date handling, KPI formulas, monthly grouping, or chart data.

## Inputs

Before making a change, identify:

1. The endpoint and response fields being consumed (currently `GET /api/metrics` and `FinancialMovement`).
2. The requested behavior: which metrics, date range, or grouping should change, and which existing behavior must remain.
3. The affected backend model/route, frontend type/utility, UI component, and relevant tests.
4. Whether incoming dates are date-only ISO strings (`YYYY-MM-DD`) or timestamps with an explicit timezone. Do not assume these formats are interchangeable.

If the requested semantics or date format are unclear, state the ambiguity and ask before changing results.

## Repository contract

- Backend movements contain `create_date`, `amount`, `operation_type`, `category`, and `business_type`; operation types are `income` and `outcome`.
- Keep the backend Pydantic response model and frontend TypeScript type aligned. Do not silently rename fields or infer missing fields.
- KPI formulas in `computeKPIs` are: income sum, outcome sum, profit = income − outcome, and margin = profit / income × 100 (zero when income is zero).
- `computeMonthlyData` groups movements by calendar month, sorts months chronologically, totals income/outcome, and derives margin per month. Empty input returns an empty series.
- Existing presentation formatters use USD with zero fractional digits and percentages with one decimal place. Do not change locale, currency, or precision as an incidental API/data fix.
- Date-only values must be treated as calendar dates, not accidentally shifted to the previous/next month by local timezone conversion. Preserve the established API contract unless an explicitly approved contract change is required.
- Keep aggregation logic in `frontend/src/lib/financial-utils.ts`, not in chart components; charts consume typed `MonthlyDataPoint` values.
- Preserve accessible chart labels and non-visual data alternatives when changing chart rendering.

## Workflow

1. Trace the endpoint -> Pydantic model -> TypeScript type -> utility -> KPI/chart component chain.
2. Write down the current and requested field/date/grouping semantics before editing.
3. Make the smallest change at the layer that owns the behavior; keep types synchronized across API and frontend.
4. Check tests for normal inputs, empty input, and relevant boundaries (especially month/year and timezone boundaries for date-only values).
5. Run focused tests for changed utilities or routes. For frontend changes, use `cd frontend && npm test`; run `npm run build` when types or production code change.
6. Report any unresolved semantic ambiguity instead of guessing.

## Expected output

For a change or review, provide:

- A concise contract summary (endpoint fields, date semantics, aggregation, formulas).
- The files/layers that need changes, or the minimal implemented change.
- Focused validation performed and its result.
- Explicit assumptions or unresolved questions, if any.

## Acceptance criteria

A result is acceptable only when:

- Backend and frontend field names/types agree with the actual response.
- KPI totals, profit, and margin follow the stated formulas, including zero income.
- Monthly data is correctly grouped and chronologically ordered, including date/year boundaries and the declared date semantics.
- Empty data remains safe and produces no fabricated monthly values.
- Currency/percentage presentation and accessible chart alternatives are preserved unless explicitly requested otherwise.
- Relevant tests pass; build passes for frontend production/type changes.
- No date format, locale, API contract, or displayed precision was silently changed.
