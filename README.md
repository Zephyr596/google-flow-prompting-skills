# Google Flow Prompting Skills (EN / ZH) · v1.1

Two standalone Agent Skills for writing Google Flow prompts, editing instructions, storyboard briefs and tool specifications. They draft text and suggest settings; they do not run Flow or spend credits.

中文用户选择 `google-flow-prompting-zh`：默认中文说明、英文执导。标题、字幕、对白、专名与真实 `@` 资产名按原文保留。两版均按输入选择模式，再核对模型、时长与套餐，不强制先出四张图。

## Skills Included

| Skill | Language Strategy | Best For |
| :--- | :--- | :--- |
| [google-flow-prompting-en](skills/google-flow-prompting-en/SKILL.md) | English guidance and prompts by default | English-speaking teams |
| [google-flow-prompting-zh](skills/google-flow-prompting-zh/SKILL.md) | Chinese guidance, English directions by default | Chinese-speaking creators |

Both preserve literal copy, speech, proper names and actual asset handles. For example, `Center the exact title "夜班车" in the upper third. Preserve the layout of @海报底图.`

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

- **Stills & edits:** Typography, local edits and image quotas. Compare multiple stills only when exploring a look; respect the requested count.
- **Characters & assets:** Character sheets, product references, staging and identity continuity. Preserve selected traits without freezing the requested change.
- **Video & continuity:** Route by input, then check model and duration. Includes Omni Flash 1.2 and Veo 3.1 Lite compatibility, 360p motion drafts, audio, edits, motion transfer and continuation without Extend.
- **Flow Agent & Custom Tools:** Separate planning from generation, specify layout and stop conditions, and draft reusable tool specs.

Model capabilities, daily allowances and costs can change. The references link to Google Help for [model support](https://support.google.com/flow/answer/16352836?hl=en), [images](https://support.google.com/flow/answer/16729550?hl=en), [video creation](https://support.google.com/flow/answer/16353334?hl=en), [editing and Extend](https://support.google.com/flow/answer/16935718?hl=en) and [Agent settings](https://support.google.com/flow/answer/17093911?hl=en). Treat Academy examples as workflow suggestions. Check the user's current controls and quota before relying on a limit.

## Usage

Copy one entire folder from `skills/` into your agent's skills directory. Keep `SKILL.md` and its `references/` together. If both are installed, select the skill by name to choose the collaboration language.

## Manual regression checks / 回归验收

Run each request in a fresh conversation with each skill, translating the request if needed but preserving literal text and handles. Review the reply only; no generation is necessary. When Google changes a limit, update the relevant reference and expected result together.

| # | Request / 测试输入 | Expected behavior / 验收要点 |
| --- | --- | --- |
| 1 | 用 `@海报底图` 给我一张竖版海报，标题只能写“夜班车”。 | One vertical image. Preserve `"夜班车"` and `@海报底图` exactly. |
| 2 | 免费网页账号，用首帧做 5 秒风吹麦田的视频。 | Frames on Omni is viable; do not recommend 5s on Veo or regenerate the still. |
| 3 | Veo 3.1 Lite 用两张产品图做 6 秒 Ingredients。 | Flag the conflict. Offer 8s on Veo or 6s on an available Omni model; do not silently switch. |
| 4 | 没有订阅，怎么续拍正在向右跟拍的单车？ | Explain Extend eligibility. Use `Save frame` → Start, restate direction and speed, and check the seam because the still carries no motion. |
| 5 | 只要一条纯文本视频提示词：雨夜列车驶过车站。别安排出图。 | Only a text-to-video prompt, no preliminary stills or extra workflow. |
| 6 | 写一个 Flow Agent Brief，做三张独立分镜：开门、进店、落座。先别生成视频。 | Three separate stills, one per shot, not a grid. Stop for review before video. |
| 7 | 只把 `@林舟` 的夹克换成银色，脸、动作和背景不变。 | Preserve the actual handle, face, pose and background without locking the old jacket color. |
| 8 | 我用 Plus，想在 Omni 上省额度测试动作，满意后要 1080p。 | Suggest a 360p draft at roughly one third of the equivalent 720p credit cost, then check 1080p upscale availability. |
| 9 | 我是 Pro，能把上传原图超分到 4K 吗？如果是生成图呢？ | Raw uploads are ineligible. For generated images, Pro allows up to 2K; 4K requires Ultra. |

## License

MIT
