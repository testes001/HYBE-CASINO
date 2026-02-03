# Bolt's Journal ⚡

## 2025-02-03 - [Cascading Re-renders from High-Frequency Polling]
**Learning:** The `useGameSessions` hook uses a 500ms `refetchInterval` to provide real-time updates. Because the resulting `gameSessions` array is a core piece of state passed down to multiple large components (Stats, History, etc.), this triggers a ripple effect of re-renders across the entire application every half-second. Radix UI's `TabsContent` exacerbates this by not unmounting inactive tabs, meaning background components are constantly recalculating complex statistics.
**Action:** Prioritize `useMemo` for any derived data from `gameSessions` and use `React.memo` for components that don't depend on every minor update. Consolidating array traversals in these components is critical to keep the main thread free during these high-frequency updates.

## 2025-02-03 - [Tool Truncation & Optimization Accuracy]
**Learning:** The `read_file` tool truncates output in the assistant context at around 1000 characters. For components like `GameHistory.tsx` (~10KB), this means the assistant might miss crucial logic or utility functions, leading to inaccurate plans or incomplete optimizations.
**Action:** Always check file size with `ls -l` before reading. For files over 1KB, use `sed` to read in chunks and ensure the full component scope is understood before proposing optimizations.
