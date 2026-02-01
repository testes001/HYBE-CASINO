## 2025-05-15 - [Optimize GameStats with single-pass reduce]
**Learning:** Recalculating multiple derived statistics from a large array on every render is a major bottleneck. Combining multiple operations (filter, reduce, map, Math.max) into a single-pass reduce O(n) significantly improves performance.
**Action:** Always check for multi-pass operations on arrays in derived state and consolidate them into single-pass reduce where appropriate.
