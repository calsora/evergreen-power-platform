# OData Select & Top (PA-002)

Impact: **Medium**  
Metric: **Reduced memory**

## Problem

When a database action is used to read data, such as a Dataverse table, the default behavior can return every available field in that table. That increases payload size, memory usage, and processing overhead even when the flow only needs a few values.

### Example symptoms:
- Flows read full records but only use a handful of columns.
- Memory spikes while processing large result sets that are never used.
- Loops perform unnecessary work because the query is broader than the business logic requires.

## Only fetch data that's required

1. Use $select to limit the columns returned to the exact fields required by the downstream logic.
2. Use $top (or connector-specific limits) to cap the number of rows returned.
3. Apply filtering before transformation so the flow works on a smaller, cleaner dataset.
4. Prefer connector-level selection over fetching everything and trimming later in Power Automate expressions.

### Example: Dataverse / OData query

```text
$select=primaryid,statuscode,modifiedon&$top=20
```

This returns only the fields needed for the next step and bounds the result set.

### Example: Combined selection and filter

```text
$filter=statuscode eq 1&$select=primaryid,statuscode,modifiedon&$top=20
```

Use this pattern for list rows, summary queries, and simple lookups where only a small subset of data matters.

## Practical guidance

- For quick lookups, select only the key fields needed to branch or update records.
- For list operations, add $top to prevent runaway iteration.
- Keep the connector query narrow before any Power Automate expressions or loops run.

## Measurement and rollout

- Measure payload size, row count, and memory use before and after query narrowing.
- Apply the pattern to one high-volume list or Dataverse table first, then expand to similar reads.
- Track the reduction in returned records and downstream loop cost as a simple operating metric.
