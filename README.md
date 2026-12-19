# Google Flow Prompting Skills (EN / ZH)

Reusable, multi-file Agent Skills for compiling high-adherence Google Flow prompts across **Nano Banana 3**, **Omni 1.2 Flash**, and **Veo 3.1 - Lite**.

Both skills follow a progressive-loading architecture: a concise `SKILL.md` router plus four task-specific reference modules under `references/`, keeping context windows lean while enforcing Google Flow's exact syntax, safety anchors, and credit-saving workflows.

## Skills Included

| Skill | Language Strategy | Best For |
| :--- | :--- | :--- |
| `skills/google-flow-prompting-en` | Full English reasoning & output | English-native prompting agents and global teams |
| `skills/google-flow-prompting-zh` | Chinese collaboration & reasoning, **strictly English Google Flow prompt bodies** | Chinese-speaking creators who want maximum prompt adherence in Google Flow |

## Repository Structure

```text
google-flow-prompting-skills/
├── README.md
├── LICENSE
└── skills/
    ├── google-flow-prompting-en/
    │   ├── SKILL.md
    │   └── references/
    │       ├── stills-and-edits.md
    │       ├── characters-and-assets.md
    │       ├── video-and-continuity.md
    │       └── agent-and-tools.md
    └── google-flow-prompting-zh/
        ├── SKILL.md
        └── references/
            ├── stills-and-edits.md
            ├── characters-and-assets.md
            ├── video-and-continuity.md
            └── agent-and-tools.md
```

## Covered Workflows

- **Stills & Edits:** Exploring vs. Directing, 5-part structure, `x4` batching, 80% single-variable `Reuse prompt` diffs, typography rules, `@` explicit binding, Image Editor surgical edits, and History branching.
- **Characters & Assets:** Non-character reusable cards (Product card, Logo, Location sheet, Style board), Collections, 3-step Characters Studio workflow (`1:1` Portrait -> `16:9` Body triptych via `Format` -> Voice & Character info), and multi-character anti-blending fallback.
- **Video & Continuity:** `Frames -> video` (motion-only), `References -> video (Ingredients)`, `Text -> video`, single-beat pacing & timestamp choreography, native audio/dialogue formatting, Scenebuilder `Extend`, `Start + End` transitions, and `+ -> Videos` motion transfer (`"this video"` syntax).
- **Flow Agent & Custom Tools:** 4-part Agent Brief (`separate still images (one image per shot, not a grid)`), `Confirm before generating = Always`, 3 standing Agent Instruction cards, template Remixing, and 5-part `Create tool` specs.

## Usage

Copy either skill folder into your agent's skills directory (for example, `.claude/skills/`, `.gemini/skills/`, or your custom agent workspace), or install directly from your GitHub repository once published.

## License

MIT
