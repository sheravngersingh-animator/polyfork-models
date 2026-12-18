# Quaternius slim (push solution, zero quality compromise)
Original staged: 423 GLB, 5,430,644,232 bytes. Embedded PNG textures were 5.41 GB across 1,933 image refs but only 64 unique textures (174.8 MB) repeated in every file.
Slim: same 423 GLB with textures externalized once into textures/ (64 PNG, byte-identical originals), GLBs reference ../textures/<hash>.png relative URIs. Total 188 MB (GLB 21 MB + textures 167 MB on disk). Pixels/textures/resolution unchanged; no downscale, no recompress.
PNG lossless re-encode test (5 largest): only ~0.4-8.5% saving, pixels identical - not material, skipped to keep byte-identical textures. KTX2 not used: not truly lossless in normal modes and needs a transcoder in the renderer.
Repo layout: copy quaternius-slim/ as quaternius/ in repo (keep textures/ beside pack folders; relative URIs must stay valid). Three.js GLTFLoader resolves relative texture URIs against the GLB URL automatically.
Validation: 423/423 GLB parse, 0 missing texture refs.
