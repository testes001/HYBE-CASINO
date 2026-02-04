## 2025-05-14 - [Excessive Polling Anti-pattern]
**Learning:** The application uses an aggressive 500ms refetchInterval for game sessions, which triggers frequent re-renders of the entire dashboard. This is especially problematic when manual invalidation is already handled in mutations, making the polling mostly redundant.
**Action:** Increase refetchInterval and use memoization (React.memo, useMemo) to protect components from these frequent updates.
