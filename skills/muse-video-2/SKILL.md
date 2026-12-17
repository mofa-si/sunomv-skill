---
name: muse-video-2
description: Write production-ready prompts for Meta Muse Video 2 (4–30s 720p native stereo audio, T2V / I2V / R2V up to 20 reference images + 5 audio references) and run them end-to-end through the hosted SunoMV MCP server (https://suno.bi/api/mcp, default video model muse-video-2 at 32 credits/s). Use when the user asks for Muse Video 2 prompts, 30-second one-take AI videos, multi-reference character consistency, singing / MV shots, or wants to turn a song into a Muse Video 2 music video. Triggers - "muse video 2", "muse-video-2", "Muse Video 2 prompt", "30s music video", "用 Muse Video 2 写提示词", "Muse Video 2 做 MV".
---

# Meta Muse Video 2 Workflow & Prompt Skill

Uses the hosted SunoMV MCP server (`https://suno.bi/api/mcp`), where **`muse-video-2`** (`meta/muse-video-2/*`, `32 cr/s`) is the default clip video model and automatically routes 720p singing & character-reference MV shots.

If SunoMV MCP tools are not connected yet, ask the user to connect:
`claude mcp add --transport http sunomv https://suno.bi/api/mcp`
(Or configure `https://suno.bi/api/mcp` as an HTTP MCP server in Cursor / Codex / ChatGPT with OAuth or an `sk_mv_` API key from `https://suno.bi/user/integration`.)

## Verified Muse Video 2 Specs & Boundaries

- **Length**: `4–30` integer seconds per single take (no need to splice 5s clips for a 20–30s beat).
- **Resolution & Frame Rate**: `720p` (`24 fps`), 6 aspect ratios (`16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`).
- **Native Audio**: Always-on 48 kHz stereo dialogue, music, and SFX generated jointly with the video.
- **Input Modes**:
  - `T2V` (text-to-video): up to 10,000 characters; no negative prompt, no seed.
  - `I2V` (image-to-video): 1 first-frame image (inherits aspect ratio), prompt up to 9,964 characters.
  - `R2V` (reference-to-video): up to **20 reference images** (`@Image1`..`@Image20`) + up to **5 reference audio clips** (`@Audio1`..`@Audio5`, first 30s each).
  - `V2V` & `Continue Video`: edit 1–5 video clips (`@Video1`..`@Video5`) or seamlessly extend a clip (use `"Hard cut to <new location>"` for a clean scene break).
- **SunoMV Pricing**: `32 credits/sec` (`4s = 128 cr`, `10s = 320 cr`, `30s = 960 cr`). Every paid MCP step quotes first before charging.

## Prompt Structure That Works Best for Muse Video 2

When drafting a Muse Video 2 prompt for the user, structure it in 5 concrete blocks instead of vague quality buzzwords:

1. **Shot Plan & Timing (especially for 15–30s takes)**
   - Explicitly pace beats: `0–8s: ...`, `8–18s: ...`, `18–30s: ...` (or `"Hard cut to ..."` for deliberate cuts; `"one continuous unbroken tracking shot"` for one-takes).
2. **Subject & Reference Tagging**
   - Reference images in upload order: `@Image1` (lead character), `@Image2` (wardrobe/prop), `@Image3` (environment). Keep 1–3 clean character angles for movement-heavy street shots so identity stays locked across 20–30s.
3. **Camera, Lighting & Medium**
   - Name lens/movement (`35mm handheld tracking`, `slow push-in`, `overhead crane`), lighting (`warm practical tungsten + rain reflections`), and visual medium (`live-action 35mm`, `handmade stop-motion claymation at 12fps`, `cel-shaded anime`).
4. **Action & Physical Detail**
   - Describe continuous physical motion and facial micro-expressions; avoid contradictory actions inside the same beat.
5. **Native Audio Direction (Always On)**
   - Specify dialogue in quotes with speaker name, ambience, footsteps, and whether music should be present or explicitly `"no background music, ambient foley only"`.
   - For MV singing shots with `@Audio1`, anchor the singer's mouth/posture and note that in post-sync workflows shifting audio ~6 frames earlier can tighten drum/vocal lock.

## Executing a Full Music Video via SunoMV MCP

Follow the one-step-then-ask billing rule:

1. `create_mv_project(song, style?, aspectRatio?, story?)` — import a Suno link, `suno.bi` song, or audio URL, align lyrics, and draft the storyboard.
2. `generate_stills(projectId)` — quote first (omit `max_credits`), confirm price with the user, then draw stills and share `projectUrl`.
3. `shoot_clips(projectId, scenes?)` — quote first, then shoot clips with SunoMV's default **`muse-video-2`** routing (`32 cr/s`).
4. `lipsync_clips(projectId, scenes, tier?)` — optional tighter vocal sync on sung close-ups.
5. `export_mv(projectId)` — render the final MP4 and deliver by email + `list_my_mvs`.

## Real Examples & Reference Gallery

- Curated Muse Video 2 showcase & verbatim prompts: https://github.com/mofa-si/awesome-muse-video-2-videos
- Try Muse Video 2 on the web: https://suno.bi/muse-video
- Short-drama multi-shot workflows: https://drama.so/prompts/muse-video-2
