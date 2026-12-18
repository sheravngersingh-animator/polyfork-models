# Model library additions (18 Dec 2026)

These files are additions to this repo (sheravngersingh-animator/polyfork-models).
Existing root Polyfork GLBs are unchanged; new Polyfork GLBs join the root.
Other sources are in folders: kenney/ kaykit/ quaternius/ kkyqr/ avramania/ gobkit/ mint/
(each with LICENSE.txt). MANIFEST-staging.json lists every added model with
source, license, quality_tier, best_use, size, md5, triangles.

## Quality + usage guidance (pick the right model for the shot)
- Polyfork, Kenney, KayKit, Quaternius: high quality, close-up safe.
- Mint: medium-high, selected monsters/props, mid/close shots.
- Avramania: medium-high medieval, mid shots.
- kkyqr: flat-colour, town/background wide shots.
- Gobkit: CRUDE low-detail (240-508 tris, grey/washed) — far/background/small
  only, never a close-up hero monster.
- Shuriken Studio models are NOT included here: their license forbids
  asset-pack redistribution (staged separately pending owner decision).

## Texture guarantee
External textures were embedded LOSSLESSLY: original texture bytes copied
unchanged into each GLB (no resize/recompress/colour change; UVs, materials,
geometry, animation untouched). Before/after render compares were
pixel-identical for every source. Mint WebP textures were converted to PNG
with exact decoded pixels (EXT_texture_webp removed) and re-compared identical.

## Known gaps / warnings
- Quaternius Ultimate Monsters (50) not included: Google Drive quota exceeded
  upstream; retry later.
- Quaternius folder is ~5.4 GB: each model embeds full-res shared textures
  losslessly. Pushing may need chunked pushes or Git LFS decision.
- kid-in-a-cardboard-670f7d still has no GLB upstream (404).
