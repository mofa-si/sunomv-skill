# SunoMV Skill

Agent skills and MCP config for [SunoMV](https://suno.bi?utm_source=github&utm_medium=sunomv-skill): turn a Suno song into a music video powered by **Meta Muse Video 2** (4–30s 720p with native 48 kHz stereo audio, `32 cr/s`, default video model) from Claude, ChatGPT, Cursor or any MCP client.

The hosted MCP server is live at `https://suno.bi/api/mcp` (OAuth 2.1 + PKCE, or an `sk_mv_` API key from [suno.bi/user/integration](https://suno.bi/user/integration?utm_source=github&utm_medium=sunomv-skill)).

Docs: [suno.bi/mcp](https://suno.bi/mcp?utm_source=github&utm_medium=sunomv-skill) · Muse Video 2: [suno.bi/muse-video](https://suno.bi/muse-video?utm_source=github&utm_medium=sunomv-skill) · Skill page: [suno.bi/skills](https://suno.bi/skills?utm_source=github&utm_medium=sunomv-skill) · Showcase: [mofa-si/awesome-muse-video-2-videos](https://github.com/mofa-si/awesome-muse-video-2-videos)

## Install

Skills only (Claude Code, Codex, Cursor, Gemini CLI, …):

```bash
# Install all SunoMV skills (song-to-mv + muse-video-2)
npx skills add mofa-si/sunomv-skill

# Or install a single skill
npx skills add mofa-si/sunomv-skill --skill song-to-mv
npx skills add mofa-si/sunomv-skill --skill muse-video-2
```

Claude Code plugin (MCP server + skills in one go), inside Claude Code:

```
/plugin marketplace add mofa-si/sunomv-skill
/plugin install sunomv@sunomv
```

## Connect

```json
{
  "mcpServers": {
    "sunomv": { "type": "http", "url": "https://suno.bi/api/mcp" }
  }
}
```

Claude Code: `claude mcp add --transport http sunomv https://suno.bi/api/mcp`

## Tools

| Tool | What it does | Credits |
|---|---|---|
| `create_mv_project` | Import a Suno link, suno.bi song or audio / video link; align lyrics; write the storyboard | Free for members; one-time song unlock otherwise |
| `get_mv_project` | Progress, every shot and scene with status and URLs, and the next step | Free |
| `generate_stills` | Draw storyboard stills, many shots per call | Per image |
| `shoot_clips` | Turn scenes into video clips (default model: **Meta Muse Video 2**, `32 cr/s`, 4–30s 720p native stereo) | Per second of video |
| `lipsync_clips` | Make the singer's mouth follow the vocals | Per scene |
| `export_mv` | Render the MP4; email with the link when ready | Free for members; one-time song unlock otherwise |
| `list_my_mvs` | Finished videos | Free |

Every paid tool quotes first: call it without `max_credits` to get the price, then call again with `max_credits` after the user agrees.

## Skills

- [`skills/song-to-mv`](skills/song-to-mv/SKILL.md) — full song-to-MV workflow, one approved step at a time: stills first, video only after you like them, then optional lip sync and export.
- [`skills/muse-video-2`](skills/muse-video-2/SKILL.md) — Meta Muse Video 2 prompt engineering (4–30s pacing, `@Image1..20` + `@Audio1..5` reference tagging, native stereo direction) and direct SunoMV MCP execution.

## License

MIT
