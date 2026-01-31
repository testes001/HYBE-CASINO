## 2025-05-14 - [Memoizing derived state in lists]
**Learning:** Components that handle growing lists (like game history or statistics) often recalculate derived state (filtering, aggregation) on every render. This becomes a bottleneck as the list size increases.
**Action:** Use `React.memo` to prevent unnecessary re-renders of the component and `useMemo` to memoize expensive calculations derived from props. Move non-reactive helper functions outside the component scope to avoid recreation.
