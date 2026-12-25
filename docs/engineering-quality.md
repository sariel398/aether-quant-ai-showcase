# Engineering Quality & Verification

- **Python Backend:** `ruff check .` (0 errors), `mypy src` (`208` files, 0 errors), `pip check` (clean), `pytest -q -k "not mlx and not real_voice"` (`1,017` passed, `3` hardware-only tests deselected).
- **Next.js / TypeScript Frontend:** `tsc --noEmit` (0 errors), `eslint .` (0 errors), `40/40` Node native unit tests, `next build --webpack`.
- **Apple Native (`Swift 6`):** `6/6` `AetherCoreTests` passing locally on macOS ARM64.
- **End-to-End Playwright:** `p0_auth_flow.spec.ts` + `visual_design_bible.spec.ts` executed on isolated ports (`8011`/`3010`) with disposable `/tmp` SQLite state.
