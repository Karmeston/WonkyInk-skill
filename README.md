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

Use the [current Codex local skill discovery locations](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills). For a user-wide installation on macOS/Linux:

```bash
git clone --branch codex/wonkyink-v1.2 https://github.com/Karmeston/WonkyInk-skill.git "$HOME/.agents/skills/wonkyink"
```

On Windows PowerShell:

```powershell
git clone --branch codex/wonkyink-v1.2 https://github.com/Karmeston/WonkyInk-skill.git (Join-Path $HOME ".agents/skills/wonkyink")
```

Alternatively, from a Git repository root, install only for that project:

```bash
git clone --branch codex/wonkyink-v1.2 https://github.com/Karmeston/WonkyInk-skill.git .agents/skills/wonkyink
```

The commands install the preview branch; after it is merged the branch flag can be omitted. If a prior installation uses `$CODEX_HOME/skills` and your client discovers it, update that copy instead of installing a second copy with the same name. If the skill list does not refresh, start a new session.

Attach a source photo and explicitly invoke `$wonkyink` in Codex CLI or IDE, or select WonkyInk from the desktop skill picker. For another skill-capable agent, load [`SKILL.md`](SKILL.md) before editing. An environment without an image editor cannot render the image. Branded explicit invocation is recommended: [newer Codex CLI versions](https://learn.chatgpt.com/docs/build-skills#skill-descriptions-in-codex-cli) may not expose descriptions to the model initially, so an unbranded request such as “灵魂画手” alone may not select this skill.

**Discovery smoke test (Linux, Codex CLI 0.172.0-alpha.2):** the app-server's `skills/list` returned `wonkyink` with `enabled: true` at both the isolated repository and isolated user discovery paths. This verifies discovery in that version, not automatic prompt routing, image editing through Codex, or installation on your machine.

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
