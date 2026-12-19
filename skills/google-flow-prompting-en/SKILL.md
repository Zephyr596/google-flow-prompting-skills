---
name: google-flow-prompting-en
description: Write, improve, or troubleshoot Google Flow prompts in English for stills, edits, recurring characters, video, Flow Agent briefs, and Custom Tools. Use for workflows targeting Flow, including adapting a prompt from another tool, not for unrelated editing.
---

# Google Flow Prompting (EN)

Draft prompts and settings, not media. A request for a prompt does not authorize running Flow, spending credits, or changing project assets.

## Start with the request

- Respond in English by default. Write descriptions and directions in English unless asked otherwise. Preserve exact on-screen copy, subtitles, narration, dialogue, proper names, spelling, punctuation and actual `@` handles in their original language. Translate only on request; keep the real asset binding separate from any translated display name.
- Honor the requested mode, count, duration, budget and output format. Distinguish the number of prompt options from the number of renders. Never insert a stills pass before an explicit text-to-video request or a supplied start frame.
- Treat UI labels, model availability, limits and prices as changeable. Check the applicable reference against the user's current settings when relevant. If a combination is unsupported, explain the conflict and offer alternatives instead of silently changing a constraint. Ask only when the answer changes what can be delivered.

## Load only the relevant references

| Intent | Read |
| --- | --- |
| Still images, typography, image references, local edits, upscaling images | [Stills and edits](references/stills-and-edits.md) |
| Reusable props, locations, style boards, cast or character sheets | [Characters and assets](references/characters-and-assets.md) |
| Text, frames or ingredients to video, audio, editing, motion transfer or continuation | [Video and continuity](references/video-and-continuity.md) |
| Multi-shot briefs, batches, standing instructions or Custom Tools | [Agent and tools](references/agent-and-tools.md) |

For a mixed request, combine only the relevant guidance. For example, check video compatibility for a specific model in an Agent brief, but deliver a brief rather than an extra set of prompts.

## Draft for the selected mode

- For open exploration, leave room with a minimal phrase. For a directed still or text-to-video shot, prioritize composition, subject, action, setting, style and light. Put the key visual first. Use visible details, short sentences and spatial anchors for multiple subjects.
- Prefer positive descriptions **for visual scenes**. Keep explicit constraints on text, exclusions, layout, counts and approvals, including `not a grid` or `Do not generate video.`
- State each reference's role. Preserve only properties outside the requested change: for a wardrobe swap, keep the face and pose, not the old outfit. Never invent an existing asset name. Mark placeholders clearly in templates; omit unused bindings in final prompts.
- For continuity, repeat stable descriptors across shots. Use one clear beat per short clip. With a start frame, prioritize motion and any requested sound over restating the scene.
- Preserve the actual context and ages. Describe fictional staging when relevant, without inventing context to bypass safeguards. Prefer original characters and designs for new concepts.

## Deliver and verify

Default to a short mode/settings recommendation, the inputs to attach, a copy-ready fenced prompt and one useful next step. Omit irrelevant fields. If asked for just the prompt, give just the prompt. For a targeted revision, return the requested change rather than rebuilding the scene.

Before sending, compare literal text and handles with the request, check model/mode/duration compatibility, and ensure preservation clauses and generation steps do not contradict the requested edits, count or stopping point.
