# Magic Seven

A desktop video editor with intelligence built in. Humans and AI agents collaborate on the same timeline — the agent builds the rough cut, the editor refines the art.

[Website](https://magicseven.ai) &nbsp;|&nbsp; [Download](https://magicseven.ai/download) &nbsp;|&nbsp; [MCP Bridge (npm)](https://www.npmjs.com/package/@magic-seven-ai/magic-seven-mcp)

## What It Does

Magic Seven is a full multi-track video editor that exposes 130 MCP tools at `localhost:7777`, letting any AI agent import footage, build timelines, add transitions, and render video — all through natural language.

Everything runs locally on your machine. No cloud processing, no per-minute fees.

### Intelligence Layer

- **Beat Detection** — Automatic beat/downbeat detection for music-synced editing
- **Face Recognition** — Client-side face clustering and identification
- **Visual Search** — CLIP embeddings for natural language footage search ("find the sunset shots")
- **Transcription** — Local Whisper speech-to-text with subtitle-ready timestamps
- **Shot Analysis** — Automatic shot boundary, motion intensity, and audio energy detection

### Editor Features

- Multi-track timeline (video + audio)
- 11 transition types (crossfades, wipes, slides, fades)
- Frame-accurate editing at 59.94fps
- Hardware-accelerated FFmpeg rendering
- Clip tagging, scenes, and markers
- Full undo/redo with agent action tracking

## Connect Your AI Agent

Magic Seven works with any MCP client. The recommended method is the bridge package, which auto-launches the app when your agent sends its first request.

> **Requirement:** [Node.js](https://nodejs.org) must be installed.

### Claude Desktop

Edit `claude_desktop_config.json` (Settings > Developer > Edit Config):

```json
{
  "mcpServers": {
    "magic-seven": {
      "command": "npx",
      "args": ["-y", "@magic-seven-ai/magic-seven-mcp@latest"]
    }
  }
}
```

### Claude Code

```bash
claude mcp add magic-seven -- npx -y @magic-seven-ai/magic-seven-mcp@latest
```

### Cursor

Edit `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "magic-seven": {
      "command": "npx",
      "args": ["-y", "@magic-seven-ai/magic-seven-mcp@latest"]
    }
  }
}
```

### Windsurf

Edit `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "magic-seven": {
      "command": "npx",
      "args": ["-y", "@magic-seven-ai/magic-seven-mcp@latest"]
    }
  }
}
```

### Other MCP Clients

Use the same pattern — run `npx -y @magic-seven-ai/magic-seven-mcp@latest` as a stdio command. For clients that only support HTTP, connect directly to `http://localhost:7777/mcp` (requires the app to already be running).

## Quick Start

Once connected, talk to your AI agent in plain language:

```
Import all footage from ~/Videos/wedding and create a 60-second
highlight reel with smooth crossfade transitions.
```

```
Assemble a rough cut from ~/Videos/interview-takes, put all clips
in order, and render it to my Desktop.
```

```
Clean up my timeline — fix any gaps, add crossfade transitions,
and remove clips shorter than half a second.
```

Magic Seven includes 10 built-in workflow prompts (highlight reel, full video, quick assembly, cleanup, and more) that give your agent step-by-step editing plans.

## Troubleshooting

**Tools seem stale or out of date:**

```bash
rm ~/.config/magic-seven/mcp-bridge-cache.json
```

Then restart your MCP client. The cache rebuilds automatically.

**`npx` not found by your MCP client:**

Run `which npx` in your terminal and use the full path (e.g., `/usr/local/bin/npx`) instead of `"npx"` in your config.

**Bridge logs:**

- **macOS:** `~/Library/Logs/Claude/mcp-server-magic-seven.log`
- **Windows:** `%APPDATA%\Claude\Logs\mcp-server-magic-seven.log`

## License

MIT
