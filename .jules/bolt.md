## 2025-05-15 - [React Performance Bottlenecks & Polling]
**Learning:** Polling every 500ms in a React app causes the entire component tree to re-evaluate twice per second. Without `React.memo` on expensive game components and `useCallback` for props, this leads to significant main-thread blocking and battery drain. Consolidating multiple array passes (`filter`, `reduce`, `map`) into a single `reduce` in `GameStats.tsx` provides a measurable O(n) win over O(5n).

**Action:** Always check polling intervals in hooks and ensure they are balanced between UX and performance. Prioritize memoization of children components that receive callbacks from a frequently-updating parent.
