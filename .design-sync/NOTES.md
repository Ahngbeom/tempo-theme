# design-sync notes

- Tokens-only DS: no React components. Root `package.json` and `index.js` (`export {};`) exist only so the converter has a package entry; `[ZERO_MATCH] ... treating as tokens-only DS` is expected.
- Build: `python3 generate.py` regenerates `dist/` (committed). Converter deps (esbuild, ts-morph, @types/react, react@18, react-dom@18) are installed in `.ds-sync/`; pass `--node-modules ./.ds-sync/node_modules --entry ./index.js`.
- Driver runs with `--no-render-check`: there are no previews to render, so playwright was never installed. `! [RENDER_SKIPPED]` is expected. So is `! [FONT_MISSING] "D2Coding"`: `design/guide.md` uses system fonts only and downloads no web fonts, so no `@font-face` ships. `[DTS_REACT]` is irrelevant with zero components.
- Published CSS is `dist/css/tempo-kit.css` (`cssEntry`): `generate.py` concatenates `dist/css/tempo.css` and `design/components.css`, so the part classes (`.card`, `.st.*`, `.bt*`, `.dial*`, `.stamp`, `.t-*`, …) reach the design agent. Element base styles apply only inside `[data-theme^="tempo-"]`, `.tempo-ember` and `.tempo-thread`. `design/guide.md` is the only guideline. The `design/cards/*.html` @dsCard cards are NOT synced; they target the older claude.ai/design bundle in `dist/claude-design/`.
- The artifact's `tokens.json` leaves out the `color-mix()` vars (`--ok-bg` `--warn-bg` `--err-bg` `--info-bg` `--tempo-glow-c` `--tempo-glow`), which the artifact page cannot read. They still ship in `components/bundle.css`, but only under `[data-theme="tempo-*"]` / `.tempo-*`; the conventions header tells the agent to set `data-theme`.

## Re-sync risks

- Conventions header names every semantic var and every part class (checked against `dist/css/tempo-kit.css`); a renamed or added token in `tokens.json` needs a matching edit in `.design-sync/conventions.md`.
- Node 18.19 was used; some converter deps declare `node >=20` (EBADENGINE warnings) but the build passed.
