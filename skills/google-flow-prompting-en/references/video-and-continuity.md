# Video Generation, Native Audio, and Cross-Shot Continuity

## 1. Route by input, then check feasibility

| Input and goal | Mode | Prompt focus |
| --- | --- | --- |
| Text only | Text → video | Describe the shot, movement and sound directly. No preliminary still required. |
| Finished start image, optionally an end image | Frames → video | Place images in Start / End. Describe movement or the transition between them. |
| Separate character, product or style references | Ingredients → video | Assign each reference a role. Specify scene, lighting, action, camera and sound. |
| An existing clip | Video edit, motion reference or Extend | Change the clip, borrow its motion, or continue it respectively. Distinguish video input from still ingredients. |

**Compatibility snapshot, not automatic routing.** Check the [model table](https://support.google.com/flow/answer/16352836?hl=en) and current mode, model, duration, platform and plan when a limit matters. Do not infer the active model from the mode or subscription.

| Model | Text / Frames | Ingredients | Video editing | Extend |
| --- | --- | --- | --- | --- |
| Omni Flash 1.2 | 3–10s without a subscription; 3–15s on Plus/Pro/Ultra. Frames on web only. | Same durations | Same durations | Web, Plus/Pro/Ultra only; add 3–10s, up to 3 image references |
| Veo 3.1 Lite | 4s, 6s or 8s; first or first + last frame | 8s only | Not supported | Not supported |

For example, a 5s start-frame shot can use Omni on web even without a subscription. For a 6s Veo Ingredients request, offer 8s on Veo or 6s on Omni if available. Do not silently round the duration, switch models or drop references.

**Motion drafts:** When testing movement cheaply, consider Omni 360p for generation or editing on any plan. The listed credit cost is one third of 720p for an equivalent job. Check the displayed price before running. If the draft works, Plus/Pro/Ultra can upscale to 1080p and Ultra to 4K where offered. Otherwise suggest a separately priced higher-resolution render if needed; the motion may differ.

## 2. Direct motion and pacing

- **Frames:** Start with one camera move and one action. Mention static details only to clarify motion, continuity or a requested change. Example: `Slow orbit around the dancer as desert wind billows the pleated vermilion coat outward. One continuous move.` For pacing fixes, reuse the prompt and adjust motion words first.
- **Camera:** Pair a shot size (wide, medium, close-up) with a move (static, pan, tilt, push-in, tracking). Specify angle or focus separately if it matters.
- **Timing:** Give one clear beat room to land. Keep hand-object interactions simple. For longer clips, place timing cues within the selected duration: `At 2 seconds, a snail glides into frame. At 5 seconds, she notices it and smiles.`

## 3. Native Audio and Spoken Dialogue Format

Keep lines short when writing new dialogue. Preserve supplied lines verbatim and place each speaker's visual cue and tone next to their line. Distinguish spoken dialogue from a voice reference: [custom voice references](https://support.google.com/flow/answer/16353334?hl=en) use Omni Ingredients, not Text or Frames.

```text
[Shot size, setting, lighting, and camera move.]

[Speaker A, visual/position cue and voice tone]: "Exact short line." [Speaker B, visual/position cue and voice tone]: "Exact short reply."

Sound: [concrete sound effects, ambient layer, optional music]. Language: [English / target language].
```

## 4. Video Editing and Export Specs

- **Targeted edit:** Select or upload the clip in a supported editor, check the allowed duration and trim only with the user's agreement. Name the change and preserve unrelated details:

```text
In this clip, change the satin jacket to metallic silver. Preserve the cut of the jacket, the walking pace and the background.
```

- **Reference edits:** Attach supported images or character assets using the available picker. Identify which traits to borrow and which to keep.
- **Download:** Use available export options. Distinguish native output from upscaling; confirm plan and cost before recommending a resolution.

## 5. Continue or bridge shots

- **[Extend](https://support.google.com/flow/answer/16935718?hl=en):** If eligible, select the clip and choose Extend. Describe how the existing motion continues, then review the seam for speed, identity and lighting drift. Simplify a jumpy continuation or add image references where available.
- **Without Extend:** Pause on the last usable frame, choose `Save frame`, and use that image as the next Start frame in Frames. A still cannot carry over camera momentum. Restate camera direction, speed and subject motion, then check the cut. Example: `Continue tracking right at walking speed as the cyclist pedals past the gate.`
- **Start + End:** Use both slots for a specific landing composition. Describe the camera path and action that connect the two images, not just the destination.
- **New angle or location:** Use Ingredients to carry identity without forcing a shared frame.
- **Motion transfer:** Attach the clip with the current video picker or drag it in. Check duration and whether output length follows the clip. Flow Academy's `this video` is a useful way to refer to a single attached clip, not mandatory syntax. Use a selectable `@` handle when supported; disambiguate multiple clips by their actual names or roles.

```text
Replace the walker in this video with @Otis and transform the setting into rain-slicked dusk cobblestones past warm amber-lit bookshop windows, keeping the exact brisk walking pace and low-angle tracking camera. Subtle footsteps and rain ambience.
```

## 6. Four Sequence Cohesion Habits

1. Match time of day, weather and light direction within a scene unless the shot calls for a change.
2. Reuse exact wardrobe, prop and setting descriptors for unchanged details.
3. Reattach relevant identity and style references where the selected mode accepts them.
4. Save useful frames as new starting images or visual references.
