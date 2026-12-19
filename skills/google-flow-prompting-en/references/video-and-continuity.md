# Video Generation, Native Audio, and Cross-Shot Continuity

Use this reference when animating stills, generating video from text or references, directing dialogue and sound, editing video clips, or chaining shots across a sequence.

## 1. Choosing the Video Entry Mode

| Mode | How to Trigger | Best For | Key Rule |
| :--- | :--- | :--- | :--- |
| **Frames -> video** | Hover still -> `Animate` (loads Start slot) or `Video -> Frames` | Animating a finished still whose framing, wardrobe, and lighting are already locked | Describe **motion only** (1 camera move + 1 action). Runs Omni 1.2 Flash (Pro/Ultra, 720p) or Veo 3.1 - Lite (Free, 720p). Hides `+` and Agent. |
| **References -> video (Ingredients)** | Default Video box + attach `@` / `+` assets | Combining separate `@Character` and `@product` assets on the fly without pre-building a first frame | Runs Omni 1.2 Flash automatically. Describe setting, light, action, camera move, and sound. |
| **Text -> video** | Default Video box (text only) | Open exploration or dialogue scenes built from scratch | Follow 5-part structure + cinematography + audio block. |

*Shortcut:* Users who prefer not to pick a mode manually can brief Flow Agent, which selects the appropriate video mode automatically.

## 2. Directing Motion, Pacing, and Cinematography

- **Frames mode rule (Motion only):** Because the Start frame locks wardrobe and set, skip re-describing the static scene unless a detail is needed to explain the motion. Example: `Slow orbit around the dancer as desert wind billows the pleated vermilion coat outward. One continuous move.` If pacing feels wrong, click `Reuse prompt` and tweak motion words only.
- **Cinematography vocabulary:** Pair explicit **shot size** (`Wide`, `Medium`, `Close-up`) with explicit **camera move** (`Static`, `Pan`, `Tilt`, `Push-in`, `Pull-out`, `Tracking`, `Crane`, `Handheld`, `Aerial`, `Low angle`, `Rack focus`).
- **One story beat per clip:** Never cram 3-4 sequential actions into one short clip (causes jumps, morphing, and tangled hands). Give one clear beat room to land, then cut or extend. Keep hand-object interactions simple.
- **Timestamp pacing for longer clips:** Omni 1.2 Flash supports `3s-10s` (Free tier) and up to `15s` (Google AI Plus, Pro, Ultra). Choreograph beats with plain second markers: `At the 2-second mark, a tiny garden snail glides into frame; at the 5-second mark, she notices it and smiles.`

## 3. Native Audio and Spoken Dialogue Format

Both Omni 1.2 Flash and Veo 3.1 - Lite generate native ambience, SFX, and spoken dialogue. Keep multi-speaker exchanges short and visually anchor who speaks next to their exact quoted line so voices do not swap:

```text
[Shot size, setting, lighting, and camera move.]

[Speaker A, visual/position cue and voice tone]: "Exact short line." [Speaker B, visual/position cue and voice tone]: "Exact short reply."

Sound: [concrete sound effects, ambient layer, optional music]. Language: [English / target language].
```

## 4. Video Editing and Export Specs

- **Targeted video edits:** Upload external clips via `+` (up to `10s` Free / `15s` Paid; longer clips open Google Flow's trimmer) or click any generated clip on desktop and type one focused change in `Describe how to edit this video`:

```text
In this clip, change the satin jacket to metallic silver. Keep everything else the same.
```

- **Reference-guided video edits:** With Omni 1.2 Flash, click `+` inside the video edit bar to attach an image or `@Character` reference (or drag the clip into Agent mode / `Video -> Ingredients`).
- **Download & upscale:** Export via `Download` (grid or Scenebuilder) in `720p Original`, `1080p Upscaled`, `4K Upscaled`, or `270p Animated GIF`.

## 5. Working Across Shots (3 Continuity Mechanisms)

| Approach | Inputs | Continuity Behavior | Best For |
| :--- | :--- | :--- | :--- |
| **01. Extend (Scenebuilder)** | Existing `3s-30s` clip + `3s-10s` extension (default `4s`, Omni 1.2 Flash) | Reads final seconds; preserves ongoing motion, camera speed, and light seamlessly | Letting a single beat breathe longer |
| **02. Start + End Frames** | Two stills in `Start` and `End` slots (`Video -> Frames`, `⇄` to swap) | **No prior motion data** (even if Start was saved from a video). Strictly bridges frame A to frame B | Deliberate transitions or exact final landing poses |
| **03. Video -> Ingredients (`@Refs`)** | `@Character` / `@product` (+ optional `+ -> Videos` motion clip) | Locks identity across brand-new camera angles or locations without shared frames | Multi-angle coverage, reverse shots, or exact motion transfer |

### Mode-Specific Rules

- **Extend rules:** On desktop, open clip in Scenebuilder -> click `+` at the right end of timeline -> `Extend`. Prompt ONLY the grounded physical continuation of what is already on screen; do not introduce sudden new objects. Always play across the join; if motion jumps or identity drifts, undo, simplify motion, and attach the `@Character` reference via `+`.
- **Start + End rules:** Describe the exact camera trajectory bridging the opening composition to the closing frame (for example, `Smooth camera push-in from the exterior window into an interior close-up of the face.`).
- **Motion transfer (`+ -> Videos`) CRITICAL syntax:** Attach a short motion clip (`<=10s` Free / `<=15s` Paid; output locks to `Length based on ingredient`). **Videos cannot be `@`-mentioned.** Always refer to the clip as `"this video"`:

```text
Replace the walker in this video with @Otis and transform the setting into rain-slicked dusk cobblestones past warm amber-lit bookshop windows, keeping the exact brisk walking pace and low-angle tracking camera. Subtle footsteps and rain ambience.
```

## 6. Four Sequence Cohesion Habits

1. **Match light and time:** Hold time of day, weather, and primary light direction constant within a scene.
2. **Repeat descriptors verbatim:** Copy-paste identical English wardrobe, prop, and environment phrases across prompts instead of paraphrasing.
3. **Carry `@` references everywhere:** Keep attaching the same `@Character`, `@product`, and style board tiles across cuts.
4. **Harvest frames with `Save frame`:** Pause any clip on a strong moment and click `Save frame` (bottom-right of preview) to save that exact still to the grid as a fresh Start frame or style/scene reference.
