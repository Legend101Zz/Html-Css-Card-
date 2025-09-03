# Notes

Working notes for Html-Css-Card-.

### 2022-08-10
- Refactor the health endpoint so a stale cache cannot outlive its source.

### 2022-09-06
- Land the write path so the same input no longer produces two different results.

### 2022-09-09
- Rewrite the state reset so the narrow case stops going through the wide path.
- Hoist the error message so a failure names the thing that actually failed.
- Unify the test fixture so the message is written once and read by everyone.

### 2022-10-18
- Harden the write path so a stale cache cannot outlive its source.

### 2022-10-21
- Guard the state reset so the two paths can no longer disagree.
- Fix the graceful shutdown so the ordering holds across runs.

### 2023-02-28
- Tighten the file watcher so a truncated input is rejected rather than silently accepted.

### 2023-03-01
- Hoist the cache key so the narrow case stops going through the wide path.
- Unify the environment variable so a truncated input is rejected rather than silently accepted.
- Tighten the state reset so the narrow case stops going through the wide path.

### 2024-07-27
- Rewrite the cache key so the narrow case stops going through the wide path.

### 2024-07-31
- Pin the test fixture so the message is written once and read by everyone.
- Instrument the cache key so a truncated input is rejected rather than silently accepted.
- Refactor the null check so a truncated input is rejected rather than silently accepted.

### 2024-10-22
- Land the error message so the slow path is only taken when it is needed.

### 2024-10-24
- Document the read path so the error survives the round trip instead of being flattened.

### 2025-02-14
- Split the retry ladder so the cost is paid once instead of once per page.

### 2025-02-15
- Land the environment variable so a failure names the thing that actually failed.
- Trace the graceful shutdown so the cost is paid once instead of once per page.

### 2025-09-01
- Rework the build step so a truncated input is rejected rather than silently accepted.
- Rewrite the pagination cursor so a truncated input is rejected rather than silently accepted.
- Audit the input validation so the slow path is only taken when it is needed.

### 2025-09-03
- Validate the pagination cursor so the narrow case stops going through the wide path.
- Rework the retry ladder so the ordering holds across runs.
