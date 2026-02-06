## 2025-05-14 - [High-frequency polling vs Mutation-driven updates]
**Learning:** High-frequency polling (e.g., 500ms) in TanStack Query for list views like game sessions is often redundant when mutations already perform optimistic updates and manual cache invalidation. Reducing polling frequency to 5s while relying on mutation-driven refetches maintains UI responsiveness while significantly reducing network load and background re-renders.
**Action:** Always check if mutations are already handling cache updates before keeping aggressive polling intervals.
