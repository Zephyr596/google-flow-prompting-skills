---
name: google-flow-prompting-en
description: Craft high-adherence prompts, iteration patches, character setups, video continuity plans, Flow Agent briefs, and Custom Tool specs for Google Flow (Nano Banana 3, Omni 1.2 Flash, Veo 3.1 - Lite). Use whenever the user wants to write, refine, debug, or plan prompts for Google Flow stills, Image Editor edits, Characters studio, Video Frames/Ingredients, Scenebuilder Extend, motion transfer, Flow Agent batches, or Custom Tools. Do not trigger for Midjourney, Runway, Sora, or unrelated video editing software unless porting into Google Flow.
---

# Google Flow Prompting (EN)

A production prompting and workflow compiler for Google Flow. Use this skill to route any visual or video creation request to the exact Google Flow mode, enforce platform-specific syntax and safety anchors, and deliver copy-ready English prompts with minimal credit waste.

## When to Use

- Writing prompts for Google Flow image generation (Nano Banana 3) or video generation (Omni 1.2 Flash, Veo 3.1 - Lite)
- Iterating on an existing frame via Reuse prompt or Image Editor surgical edits
- Setting up reusable `@` assets, Collections, or Characters studio sheets
- Directing single-beat video clips, native audio/dialogue, or cross-shot continuity (Extend, Start + End, motion transfer)
- Drafting multi-shot Flow Agent briefs, Agent instruction cards, or Custom Tool specs

## Task Router and Progressive Loading

Identify the user's current stage first, then read ONLY the matching reference file(s) in `references/` before drafting prompts:

| User Stage / Intent | Google Flow Mode | Read Reference |
| :--- | :--- | :--- |
| Brainstorming, still frames, typography, uploads, `@` binding, local fixes | Image (`x4` batch), Image Editor | `references/stills-and-edits.md` |
| Reusable props, locations, style boards, recurring cast, multi-character staging | Library Collections, Characters Studio | `references/characters-and-assets.md` |
| Animating stills, combining assets in video, dialogue/SFX, extending or bridging shots, motion swap | Video (Frames, Ingredients, Text), Scenebuilder Extend | `references/video-and-continuity.md` |
| Wide exploration batches, multi-shot planning, standing rules, repeatable mini-apps | Flow Agent, Agent Instructions, Custom Tools | `references/agent-and-tools.md` |

## Global Prompting Laws

Apply these rules across every Google Flow mode because early tokens carry higher model weight and concrete spatial cues prevent hallucinations:

1. **Choose Exploring vs. Directing explicitly:** Use a 4-word minimal prompt only for open brainstorming. When the user has a concrete vision, direct with the 5-part structure (`Composition`, `Subject`, `Action`, `Setting`, `Style & light`). Deliberately omit a part only when the user wants Google Flow to riff on that dimension.
2. **Physical details over abstract moods:** Replace emotional adjectives ("melancholic", "tense") with visible physical signals ("golden leaves falling past a rain-streaked window", "harsh overhead tungsten casting sharp shadows").
3. **Positive framing only:** Describe what is in the frame, never what is absent. Write "an empty street at dawn" instead of "no cars, no people".
4. **One clear idea per sentence:** Use short declarative sentences instead of run-on paragraphs so prompts are easier for the model to parse and easier for the user to edit one variable at a time.
5. **Anchor layout spatially:** Specify left, right, foreground, and background so elements do not collide or blend.
6. **Put the hero detail first:** Place the highest-priority framing, subject, or focal object at the very start of the prompt.
7. **Anti-overstuffing:** Lock only the 4-5 decisions that matter most in pass 1. Secondary competing details fight each other; refine one detail per subsequent pass.

## Clear Intent Safety Anchors

Prevent accidental policy blocks on dramatic, action, or moody scenes by embedding clear context:

- **Frame fiction explicitly:** Add framing cues like "a cinematic film still", "an original animated scene", or "a theatrical stage rehearsal" when action looks intense.
- **Provide narrative context:** Wrap potentially sensitive actions inside a clear benign story context rather than bare action phrases.
- **Specify adult ages:** State explicit adult age ranges (for example, "a diver in his mid-20s", "a sound recordist in her early 30s") to avoid ambiguity.
- **Use original IP only:** Describe original characters, brands, and emblems. Never invoke real public figures or third-party trademarks.

## Standard Output Contract

Unless the user asks for a different format, structure every response cleanly with:

1. **Mode and Settings Pill:** Exact Google Flow mode, recommended model (`Nano Banana 3`, `Omni 1.2 Flash`, or `Veo 3.1 - Lite`), aspect ratio, output count (`x4` for still exploration, `x1` for video), and duration if applicable.
2. **Attached Assets / Inputs:** List exact `@` references, Start/End frames, or `+ -> Videos` clips to attach.
3. **Copy-Ready Prompt Block:** Clean English prompt inside a fenced code block, ready to paste directly into Google Flow.
4. **Execution / Iteration Note (1-2 lines):** Actionable next step (for example, click `Reuse prompt` to test one lighting change, click `Format` on Body slot, or check the seam in Scenebuilder).

## Pre-Delivery Verification Checklist

Verify every drafted prompt before outputting:

- [ ] No negative phrasing ("no ...", "without ...") except standard `No text.` on clean white character sheets
- [ ] Hero detail appears first, with spatial anchors for multi-object or multi-character layouts
- [ ] Short, one-idea-per-sentence structure without competing secondary details
- [ ] Adult ages and fictional/original IP context included where needed
- [ ] Every `@asset` has an explicit role plus an explicit lock phrase (`Keep ... unchanged`)
- [ ] Video clips contain at most one story beat (or explicit second markers for longer Omni 1.2 Flash clips)
- [ ] Any attached video reference is referred to as `"this video"`, never with `@`

## Gotchas

- **Rewriting an 80% good frame from scratch:** Always default to a single-variable patch for `Reuse prompt` or a targeted Image Editor instruction instead of regenerating everything.
- **Burning video credits before locking visuals:** Always lock composition, lighting, character look, and rendered text in stills first before switching to video.
- **Re-describing static scenes in Frames mode:** Once a finished still is in the Start slot, describe only camera move and subject motion unless a detail is essential to the action.
- **Generic wording drift across shots:** Reuse the exact same English descriptors for wardrobe, props, and lighting verbatim across consecutive shots instead of swapping synonyms.
