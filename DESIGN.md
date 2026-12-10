# Design & Architecture Notes

## Aesthetic Direction
- Palette: High-contrast modern workspace with crisp semantic status colors and subtle surface elevation.
- Motion: Purposeful `150ms–250ms` transitions on hover, modal open/close, state updates, and drag/reorder interactions (respect `prefers-reduced-motion`).
- Responsiveness: Full usability across `1440px` desktop and `390px` mobile viewports with zero horizontal page overflow.

## Verification Checklist
- [ ] All interactive controls work via click and keyboard
- [ ] Empty, loading, and error states are gracefully handled
- [ ] Persistence (`localStorage` or API) survives page reload
- [ ] `pnpm typecheck && pnpm test && pnpm build && fusion-qa --visual` passes
