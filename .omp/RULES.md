# abaddon: hard requirements

- Brand and contact data live only in `src/site.ts`: never type a phone, e-mail, address, link
  or href helper output anywhere else. Keep the FDA license number and the service areas exactly
  as in `site.ts`. Copy is English only.
- No `aggregateRating` in the JSON-LD `LocalBusiness`: there is no verifiable review source and
  Google refuses self-serving ratings there.
- No cards anywhere, and sections have no background of their own: one continuous dark page,
  light text everywhere (Charles's choices, 2026-11-05). `body` stays painted dark because
  contrast tools cannot see the fixed layer.
- The fixed backdrop (dark base, gold glow, particle canvas, logo watermark) is
  `position: fixed; z-index: -1`: no ancestor may create a stacking context.
- Components are `<Name>.astro` + `<Name>.css` side by side, BEM class names, no CSS-in-JS.
- Hover and press effects use `translate` / `scale`, never `transform` (Motion owns it on
  revealed elements), behind `(hover: hover) and (pointer: fine)`.
- `[data-animate]` starts at `opacity: 0`; the `<noscript>` and `html.no-fx` (5 s) nets stay.
  Animations are always on: no `prefers-reduced-motion` handling (Charles's decision).
- The hero scene drops to half frame rate once the hero is off-screen (Charles's choice,
  2026-10-14). Caps: 1400 grains (700 below 768 px), pixel ratio 1.5 (1 on mobile), no MSAA.
- Run Astro through the package scripts (`vp run dev`, `vp run build`), never `vp dev` /
  `vp build`.
- TypeScript stays on 6 (`@astrojs/check` refuses 7).
