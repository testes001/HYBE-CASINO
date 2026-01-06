## 2026-01-06 - Memoizing Derived Data
**Learning:** Derived data from props (like filtered lists) should be memoized with `useMemo` to prevent expensive recalculations on parent-induced re-renders. This is a common performance bottleneck in React components.
**Action:** When a component's props are used to calculate a new value, especially a list that is then iterated over, I should look for opportunities to wrap that calculation in `useMemo`.
