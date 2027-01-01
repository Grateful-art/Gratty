# Production Architecture Decision

## Why the sample engine is not adopted as Kivo's visual renderer

The supplied `toi-style` skill contains a Node.js canvas renderer built around 1920x1080 drawing helpers and a flat, graphic character pipeline. Its timing, shot-function, camera-planning and quality-control concepts are useful. Its example character design and renderer are not a match for Kivo's established polished 3D cartoon look.

We will therefore reuse the production discipline, not silently force Kivo into that 2D design.

## Intended pipeline

1. Audio master and phrase alignment.
2. Shot cards and continuity bible.
3. Approved 3D character/environment/prop assets.
4. Rigging and animation in the appropriate tool (Rigby2D only where its actual capabilities suit the asset; it is not connected to GitHub).
5. Shot rendering/generation with approved free or explicitly authorized credits.
6. Edit and mix against the unchanged narration.
7. Quality control: visual consistency, frame integrity, dialogue sync, intelligibility, export playback.

## Current constraints

- The GitHub repository stores source, plans and production metadata; it does not itself render the finished film.
- Exact audio phrase timings are pending verification.
- No paid generation is authorized.
- Do not claim a shot or full video is complete until an actual render has been created and checked.
