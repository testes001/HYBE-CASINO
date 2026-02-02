## 2025-05-15 - [TabsContent Re-renders]
**Learning:** Radix UI's `TabsContent` does not unmount hidden tabs by default. This causes components in inactive tabs to re-render in the background when parent state changes. If the parent state changes frequently (e.g., an auto-bet counter), this can cause significant performance degradation.
**Action:** Always wrap components rendered inside `TabsContent` in `React.memo` if they don't depend on the frequent parent state changes.

## 2025-05-15 - [Biome CSS regression]
**Learning:** `pnpm format` (Biome) can remove `!important` from CSS utility classes like `.animate-none`, which can break functionality if specificity is high.
**Action:** After running `pnpm format`, always verify `src/styles.css` and revert any unintended changes to `!important` flags.
