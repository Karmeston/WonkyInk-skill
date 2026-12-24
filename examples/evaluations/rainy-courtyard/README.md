# Rainy courtyard — v1.1.0 smoke test, relabeled for v1.2.0

Date: 2026-12-23. Base: `e441609`. Editor: ChatGPT image-generation/editing tool. Source is a deliberately constructed synthetic photograph; no personal photo or third-party copyrighted source was used. Gallery files are resized WebP presentation copies of the actual output images, not additional edited results. The original run used former Gear 1/3/5; these unchanged images are relabeled as new Gear 1/2/3 respectively. No new image generation was performed for the renumbering.

| Original | Gear 1 (repaired) | Gear 2 | Gear 3 |
|---|---|---|---|
| ![Source](source.webp) | ![Gear 1](gear-1.webp) | ![Gear 2](gear-2.webp) | ![Gear 3](gear-3.webp) |

## Observations

- All three initial outputs retained the main composition, bicycle and basket, tree, foreground umbrella holder, background pedestrians, building and scooters. No extra captions or border.
- Gear 1 initial: source identity and background retained, but facial rendering and bicycle detail were still overfinished. [Initial candidate](gear-1-initial.webp).
- Gear 2: visibly more leaves, pavers, window and garment marks than Gear 1 initial; expression recognizable, face remains somewhat stylized.
- Gear 3: denser observed details, scribbles in branches and clothing, and more surface marks. The foreground face still leans toward stylized illustration, and the umbrella's water drops are enlarged into symbols.
- Gear 1 repaired once: much simpler bicycle, foliage and face, with the source's sceptical attitude and setting still present. The result has visibly fewer marks/detail than Gear 2; identity is more schematic and gaze is approximate.

The progression is visually useful on this fixture, but not a universal style-quality pass. Gear 2/3 facial marks remain more polished than the intended aesthetic. Gear 3 used the two existing style refs; differences cannot be attributed solely to gear text. Other source types, model variations, automatic skill routing/loading, and packaging on the user's local machine were not tested. The Codex skill-creator's frontmatter validator did pass.

## Input and prompt setup

Synthetic source: vertical candid rainy university courtyard photo with a basket bicycle under a tree at left, young adult under an umbrella at right glancing backwards with sceptical expression, two distant umbrella people, brick building with windows/steps, hedge and two scooters. No text or brand.

Each first-pass edit used the original photo and direct WonkyInk instructions: preserve vertical framing, original objects and spatial relationships, foreground subject's turned-back gaze/eyebrow/mouth, and coarse pen marks on white paper; no invented objects, labels, borders, polished vector tracing, systematic hatching, or realistic shading. The specific additions were:

- Gear 1: barely finished shapes; compress canopy/hedge into a few scratchy clusters; retain a rough façade and windows, door, bike, people and umbrella; very few marks per object.
- Gear 2: recognizable full scene, more repeated leaves and windows, pavers, short irregular contours; crude local objects and no precise rendering.
- Gear 3: maximum observed leaves/window/steps/bike/scooter/garment details, scattered dark knots and low local polish. Input images 2 and 3 were the existing rainy-campus and campus-trees style references, explicitly style only, not content.

The Gear 1 repair took the original photo first and the initial edit second and asked for fewer, clumsier marks; explicitly rejected the prior elegant manga-like face, clarified bicycle wheels as two lopsided rings and crude windows, retained the eyebrow/gaze/mouth attitude as a few irregular marks, and preserved the actual background. This observed issue motivated explicit anti-polish face guidance and more concrete Gear 1 mark examples in `SKILL.md`.

Use this as a qualitative reference, not a deterministic image benchmark. See [the evaluation protocol](../../evaluation.md) for other cases.
