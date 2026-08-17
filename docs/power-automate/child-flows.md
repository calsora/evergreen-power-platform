# Child Flows (PA-004)

Impact: **Medium**  
Metric: **Reduced runtime contention**

## Problem

Large or long-running flows can become difficult to manage when too much work stays in a single orchestration. When one step fails or a bulk operation is slow, the parent flow may spend time retrying, waiting, and replaying work that could be isolated elsewhere.

### Example symptoms:
- Parent flows wait on large loops that can fail midway.
- A single retry re-runs a whole batch because the work is not isolated.
- Complex flows become harder to troubleshoot and scale because all logic sits in one execution.

## Split large work into smaller, durable child flows

1. Use child flows for independent, reusable units of work that can run on their own.
2. Keep the parent flow focused on orchestration, state checks, and lightweight routing.
3. Pass only the minimum required data into the child flow.
4. Use child flows to isolate failure domains and reduce reprocessing when part of a queue or batch fails.

### Example: Parent flow starts a child for each batch

```text
For each item in queue:
  call child flow with itemId and context
```

The child flow handles the heavy processing, result logging, and retry logic for a single item or batch.

### Example: Worker pattern

```text
Parent flow:
- reads queue
- splits into small batches
- starts child flow per batch
```

This allows parallel execution and prevents one long-running flow from monopolising the runtime.

## Practical guidance

- Use child flows when work is independent, retryable, and easier to isolate.
- Avoid child flows for trivial one step tasks; the orchestration overhead may outweigh the benefit.

## Measurement and rollout

- Measure parent flow duration, retry count, and recovery time before and after decomposition.
- Start with one high-cost or frequently retried section of the flow.
- Track the reduction in reprocessing and recovery effort as a simple operating metric.
