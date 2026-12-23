# WonkyInk Prompt Examples

Attach a photo in an image-capable environment and invoke the skill.

- `WonkyInk` (defaults to Gear 3)
- `WonkyInk Gear 1` (much simpler, retain dominant scene anchors)
- `WonkyInk Gear 5` (dense observed details, still crude)
- `画得更笨一点` (one gear down from the previous result)
- `保留更多环境细节，但不要变精细` (one gear up)
- `WonkyInk Gear 2，保留人物的生气表情` (specific expression constraint)

## Example edit prompt, not a substitute for the image

For a courtyard photograph with a bicycle, a foreground person under an umbrella, and a campus building:

> Edit the attached source photo into WonkyInk Gear 3, with pure black gel pen on plain white paper. Keep the original vertical framing, viewpoint, bicycle at the left, umbrella holder at the right and their skeptical eyebrow/mouth, path, distant people, hedge and campus building. Retain a readable foreground, midground and background, including simplified window and leaf clusters. Rough, uneven, hand-guessed contours; crooked details, some disconnected and restarted marks, a few scratchy pavement lines, few marks per object. Not a polished ink sketch, traced edge filter or realistic shading. No added writing, border, colors or invented objects.

A high-gear edit adds details that are actually present in the photograph, not objects from a gallery image. A low-gear edit reduces detail and local finish without dropping the building/tree/path entirely.

## Targeted revision

> Keep the scene layout and the person's skeptical expression from the source. The current result looks too clean and has dropped the background. Break up the contours and restore the observed building, path and tree using crude, incomplete shapes. No extra objects or writing.
