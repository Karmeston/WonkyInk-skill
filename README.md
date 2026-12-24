# WonkyInk

**看得很准，画得很歪。**

WonkyInk is an image-editing skill for turning an existing photo into a deliberately low-skill black gel-pen doodle while preserving the source scene, important details, and the attitude of prominent subjects.

> **Rich observation, dumb technique.**

WonkyInk is not a generic sketch filter. It aims for visibly irregular hand-drawn contours, crude symbolic shorthand, preserved scene identity, background presence at every gear, expression fidelity for prominent people, rich scenes without professional rendering, and minimal added text.

## Gear system

| Gear | Character |
|---|---|
| **Gear 1** | 极简笨拙挡 — very crude and simplified, while still keeping environment anchors |
| **Gear 2** | 标准灵魂挡 — balanced default |
| **Gear 3** | 丰富笨画挡 — maximum scene information, minimum local polish |

> **Lower gear compresses the background. It does not delete the background.**

> **Higher gear adds more observed things, not more drawing skill.**

## Usage

WonkyInk is a model instruction skill, not a local pixel filter. It needs an image editor that can accept an existing image as a reference and return an edited image.

For Codex installations that discover skills from `$CODEX_HOME/skills` (usually `~/.codex/skills`):

```bash
git clone --branch codex/wonkyink-v1.2 https://github.com/Karmeston/WonkyInk-skill.git "${CODEX_HOME:-$HOME/.codex}/skills/wonkyink"
```

These commands install the three-gear preview branch, not the older default branch. After the new version is merged, the branch flag can be omitted.

On Windows PowerShell:

```powershell
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME ".codex" }
git clone --branch codex/wonkyink-v1.2 https://github.com/Karmeston/WonkyInk-skill.git (Join-Path $codexHome "skills/wonkyink")
```

Start a new session if your skill list has not refreshed. Attach a source photo and invoke `$wonkyink` or ask for WonkyInk by name. For another skill-capable agent, load [`SKILL.md`](SKILL.md) before making the edit. In an environment without an image-editing capability the skill cannot render an image.

```text
WonkyInk
WonkyInk Gear 1
WonkyInk Gear 2
WonkyInk Gear 3
```

Gear 2 is the default. Only Gear 1–3 are supported. The former Gear 1/3/5 become the new Gear 1/2/3; former intermediate tiers are removed. This changes the meaning of Gear 3 from v1.1.0. For a revision, “画得更笨一点” lowers the previous gear; “保留更多环境细节，但不要变精细” raises it. The skill keeps the original image as the content reference for revisions.

## Reference Gallery

The two [official style references](examples/) illustrate the dense, raw pen-mark language, particularly useful at higher gears. They are style anchors, not source scenes to copy. Read [prompt examples](prompts/examples.md) for source-specific instructions and targeted revisions.

## Validation

The skill frontmatter and structure can be validated with the Codex skill-creator validator. Image quality must be checked visually against a source: scene and expression preservation, gear separation, awkward pen marks, environment retention, and no added text. See [evaluation protocol](examples/evaluation.md) and the [executed rainy-courtyard smoke test](examples/evaluations/rainy-courtyard/README.md).

## Core rules

- **Keep the scene. Kill the polish.**
- **The line should look hand-guessed, not hand-traced.**
- **Readable shape, unsteady path.**
- **Few marks per object, many objects per scene.**
- **Simplify facial structure, not facial attitude.**
- **Richness comes from drawing, not writing.**

## Text policy

Added descriptive text is off by default. Existing signs and labels may be reduced to pseudo-text or short fragments. Extra playful text should only appear when explicitly requested.

## Version

**v1.2.0** — three distinct gears, default Gear 2; retains the v1.1.0 edit workflow.

## License

No open-source license has been selected yet.
