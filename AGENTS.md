# abaddon

## Commands

- `vp run gate` runs `astro check && vp check && astro build`; run it before every commit. `vp check` formats with Oxfmt and lints with Oxlint from `vite.config.ts`; `.astro` files are covered by `astro check` only.
- `vp run dev` and `vp run preview` serve on port 4330 (4329 is CharmaWeb).
- `astro dev` and `astro preview` daemonize: stop them with `astro dev stop` and `astro preview stop`. `preview` serves `dist/`: rebuild before re-testing.
- Deploy: a push to `main` runs `.github/workflows/deploy.yml` (gate, then `wrangler deploy`) to Worker `abaddon` on `abaddon.charmaweb.com`, Cloudflare account `charmaweb11@gmail.com`. Repository secret `CLOUDFLARE_API_TOKEN` (same token as CharmaWeb, `charmaweb-setup-deploy`), variable `CLOUDFLARE_ACCOUNT_ID`.

## Gotchas

- Hero scene (`src/scripts/hero-scene.ts`): particles sampled from the bright pixels of `src/assets/logo/abaddon-opt.png` form the mark over the `.hero__mark` box in 2.5 s, hold 1.2 s, then disperse. Once formed it sets `hero--formed` on the section, which reveals the real logo; without WebGL a CSS fade on `.hero__mark` plays at 4.5 s instead.
- The scene canvas is fixed, so the gate's off-screen pause never fires: the scene watches the hero section itself and drops to half frame rate below it.
- `renderer.setSize` runs only on resize; scroll re-reads the mark's rect until the mark has formed.
- `<Picture>` keeps the class on the `<img>`; put layout on its `<picture>` (`.hero__mark-frame`).
- `Hero.css` reads the watermark through `--hero-watermark`, a 400 px webp from `getImage()`.
- Motion (`Base.astro`): one `inView` reveal per section on its `[data-animate="reveal"]` container (opacity and 12 px, 0.45 s, ease `[0.23, 1, 0.32, 1]`); the hero text staggers in with CSS at load.
- `Media.astro` globs `src/assets/photos/`: `<Image>` thumbnails 600×450 (1x/2x, cropped) in a mosaic (photo 1 at 2×2, photo 6 at 2×1, no holes at 2 or 4 columns) and a 1600 px webp for the `<dialog>` via `getImage()`.
- The `<dialog>` viewer walks the photos (arrows, arrow keys, horizontal swipe, counter, wraps at both ends): keep `touch-action: pan-y` and `draggable=false` so `pointerup` survives the move.
- `public/_headers` and `public/_redirects` carry the security headers, the immutable cache on `/_astro/*` and the vanity 301s (`/termite`, `/fb`, `/maps`).
