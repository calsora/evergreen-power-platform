# Trigger Conditions (PA-001)

Impact: **High**  
Metric: **Reduced Compute Wasted Runs**

## Problem

Automated flows that are triggered on "create" or "modify" events often wake the runtime for many events that are irrelevant to the downstream action. Each unnecessary wake consumes compute, memory, and external connector quota, multiplying cost and carbon footprint at scale.

Example symptoms:
- Flows run multiple times for intermediate field updates.
- Frequent runs where business logic only needs to run on a small subset of events (e.g., Status becomes Approved).
- High number of connector calls even when nothing actionable changed.

## Evergreen Pattern — Filter as Early as Possible

1. Use Trigger Conditions to prevent the flow engine from fully starting for irrelevant events.
2. When a trigger supports OData-style filter queries (e.g., many connector "Get items" or "When an item is created" connectors), apply filter expressions there to reduce payload.
3. Combine trigger-level filtering with small, fast checks (expressions) in the trigger conditions pane.

### Trigger Condition examples

Power Automate trigger condition (flow-level expression)
```
@equals(triggerOutputs()?['body/Status'], 'Approved')
```

This expression goes in the trigger's Settings -> Trigger conditions. The flow runtime will not run the rest of the flow unless the condition evaluates to true.

SharePoint / Dataverse OData-style filter (connector-level)
```
Status eq 'Approved' and Modified ge '2026-01-01T00:00:00Z'
```
Place in fields like "Filter Query" or "OData filter" depending on the connector.

Dataverse example using OData-style URL parameters (when supported by connector)
```
$filter=statuscode eq 1&$select=primaryid,statuscode,modifiedon&$top=20
```

### Example: Combined approach (recommended)
1. Add a connector-level filter where possible to limit returned records.
2. Add a trigger condition expression to ensure only intended state transitions wake the flow.

Trigger condition (detect state change to Approved)
```
@and(
  not(equals(triggerOutputs()?['body/Status'], triggerOutputs()?['body/Status@previous'])),
  equals(triggerOutputs()?['body/Status'], 'Approved')
)
```

## Unfiltered vs Filtered: compute & green impact

| Scenario | Compute Overhead | Green Score (higher is better) |
|---|---:|---:|
| Unfiltered runs (flow fires for all modifications) | High — many full runs, many connector calls | 2/10 |
| Connector-level filtering only (e.g., OData) | Medium — fewer records returned, runtime still wakes for trigger | 6/10 |
| Trigger conditions + connector-level filtering (combined) | Low — runtime rarely wakes and only for relevant events | 9/10 |

## Tip

> [!tip]
> When using trigger conditions that reference previous values, ensure that your connector exposes the previous value (e.g., using change tracking or the trigger's "previous" context). If not available, add a minimal stability check in the flow to avoid misses.

## Measurement and rollout
- Start by instrumenting baseline metrics: runs per day, average duration, connector calls per run.
- Apply the pattern to one flow, measure reductions in runs and cost, and then iterate.
- Track "Green Score" as a simple composite of runs, duration, and data transfer.

## Related patterns
- OData Select & Top (PA-002)
- Batching Requests (PA-003)