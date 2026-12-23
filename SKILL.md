---
name: wonkyink
description: Turn an existing image into a deliberately inept black gel-pen doodle on white paper while retaining its scene, composition and expression. Use for WonkyInk requests, 灵魂画手/笨画 redraws, or explicit Gear 1–5 edits. Not a generic pencil sketch, ink illustration, or transcription task.
---

# WonkyInk

**看得很准，画得很歪。** Rich observation, dumb technique.

Use an image-editing model to redraw the source, rather than running a line-art/edge-detection filter or merely describing a prompt. The source supplies what to draw; WonkyInk supplies how badly to draw it.

## Resolve the request

- Use the attached or explicitly selected source image. If none is available, ask for one. If several sources are selected, edit each separately unless the user explicitly requests a combined composition.
- Use Gear 3 by default. Honor explicit Gear 1–5 (also 挡/档); if the requested number is outside 1–5, ask which supported gear they intend.
- For relative revisions, change the previous gear by one step unless the user names another value. “画得更笨一点” moves down; “保留更多环境细节，不要画得更精细” moves up. At a limit, keep the gear and adjust the requested attribute within it.
- An explicitly requested composition or text change takes precedence over the corresponding default. Do not add anything else.

## Build the edit

1. Inspect the source. Identify the overall crop and layout; prominent subjects and poses; distinctive objects; the expression of visible faces; and near, middle and far background anchors. Keep this short observation internal. For a portrait or a minimal source, preserve its actual setting; the background floor is not a license to invent scenery.
2. Use the chosen gear below to compress or expand **observed** scene information. Preserve relative positions, scale, viewpoint, recognizable identity and facial attitude. For faces, keep head tilt, gaze, eyebrow angle, eyelid shape and mouth attitude where legible; simplify the anatomy, not the emotion. Do not replace the face with a polished anime/comic face or an idealized beauty template. Use a handful of asymmetric marks at low gear; recognizable attitude outranks accurate anatomy.
3. Pass the actual source to the available image-editing capability as the composition/content reference. If supported, use [rainy-campus.png](examples/reference-gallery/rainy-campus.png) and [campus-trees.png](examples/reference-gallery/campus-trees.png) as style references only (especially Gear 4–5); never borrow their objects, layout or subject matter. If the capability does not accept source images, explain that the edit cannot be executed in that environment rather than falsely claiming a result.
4. Combine the source-specific anchors, gear constraints and mark language below into a single direct editing prompt. Ask for one complete redrawing, same overall framing/aspect ratio as practical, black gel pen on plain white paper. Do not make a comparison sheet, a framed illustration, or a prompt-only answer unless requested.

## Gear: scene coverage, not draftsmanship

| Gear | Keep from the source | Local marks |
|---|---|---|
| 1 极简笨拙 | Main subject, pose/silhouette, and at least the dominant observed setting anchors. Merge small repeated things into a few crude clusters. | Barely finished shapes: bicycle as two lopsided rings and a few junction marks, windows as crude corners, no detailed hair/spokes/brickwork; irregular spacing and closures. |
| 2 轻松笨画 | Main structures, support objects and a readable foreground/background relationship. | Loose symbolic marks, uneven proportions, sparse detail. |
| 3 标准灵魂 (default) | Main objects and the recognizable full scene layout, enough repeated cues to recognize the place. | Unsteady short ink contours, crude interiors and scattered marks; low finish. |
| 4 丰富笨画 | Add smaller observed objects, overlapping silhouettes, background fragments and repeated details. | Same awkward proportions and rough contours as Gear 3; many objects, few marks each. |
| 5 爆满笨画 | Retain as many observed objects, layers, repetitions and scene cues as possible. | Dense but messy; fragmented leaf/people/window symbols, occasional scribbled dark clusters, not more realistic rendering. |

At every gear: if the source has an environment, it remains visible. Lower gears simplify the background, not remove it. Higher gears add more observed things, not more technique. Do not turn distant objects into polished micro-drawings.

## Mark language (all gears)

- Pure black freehand pen marks on white paper; irregular, shaky, hand-guessed paths with crooked corners, gaps, duplicate starts and occasional overlapping strokes. Uneven local geometry, not uniformly wavy outlines or smooth vector tracing.
- Use crude graphic shorthand: disconnected little leaf loops, lopsided windows, a knot of marks for a crowd, a few scratchy lines for wet pavement. Preserve the source's global arrangement; let local forms be awkward.
- Scattered short scribbles or dense black knots may show observed darkness or texture. Avoid tidy repeated wave outlines, uniform decorative hatching and polished manga/illustration facial conventions. No systematic cross-hatching, tonal pencil shading, smooth gradients, photorealistic rendering, digital sketch polish, ornamental borders, or professional line-weight hierarchy.
- Added captions, labels, artist signatures and explanations are off by default. Preserve a source sign as minimal marks or a brief readable fragment only when important. Never add written labels to compensate for missing visual detail.

## Inspect and repair

Compare the returned image against the source, not merely the prompt. Check scene recognition and framing, the key subjects/expressions, background retention, gear-specific coverage, awkward ink contours, white-paper/black-only treatment, and absence of unsolicited text.

If there is a clear mismatch, make one focused repair using the original source and, if supported, the first output. State what drifted and what should change; retain the successful aspects. Do not repeatedly regenerate to chase subjective perfection. If the editor still misses a material requirement, show the actual result and identify the limitation. Deliver the edited image, not just the prompt.
