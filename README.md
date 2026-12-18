# Polyfork GLB Models — Mirror

All free low-poly 3D models from [Polyfork](https://polyfork.dev) by Lucas Martinic, as GLB files.

## License

Polyfork meshes are licensed **CC BY 4.0** — free for commercial use, with attribution to Polyfork / Lucas Martinic.

## Why this mirror exists

Some sandboxes (for example the claude.ai code-execution sandbox) can reach GitHub but cannot reach `polyfork.dev` — its network allowlist covers GitHub, npm and PyPI, not `polyfork.dev`. This repo mirrors the models on GitHub so those environments can download the GLBs directly.

## Contents

- `*.glb` — 3,940 models (one per asset id, e.g. `purple-flame-dragon-base.glb`)
- `MANIFEST.json` — index of every file with `id`, `size_bytes` and `md5`

3,940 of Polyfork's 3,941 assets are included. One asset, `kid-in-a-cardboard-670f7d` ("Kid in a Cardboard Robot Costume"), has no published GLB on Polyfork (its CDN URL returns HTTP 404), so it could not be mirrored.

## Source

Models: https://polyfork.dev
Catalog API: https://polyfork.dev/api

## Additions (18 Dec 2026)

4,051 new models added: 358 new Polyfork (root, CC BY 4.0, attribution
Polyfork / Lucas Martinic) plus CC0 libraries in folders — kenney/ (1,229),
kaykit/ (504), kkyqr/ (838), gobkit/ (453), quaternius/ (423, shared
textures in quaternius/textures/), avramania/ (207), mint/ (39).
Each folder has LICENSE.txt. MANIFEST.json lists every model with source,
license, quality_tier and best_use. Contact sheets: contact-sheets/.
Shuriken Studio models are not included (license forbids redistribution).
