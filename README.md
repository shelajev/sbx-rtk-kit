# RTK Docker Sandboxes Kit

Docker Sandboxes kit that installs [RTK (Rust Token Killer)](https://github.com/rtk-ai/rtk) and wires it into all supported AI coding agents — Claude Code, Cursor, GitHub Copilot, Gemini CLI, and Cline — so every sandbox automatically reduces LLM token usage by 60–90%.

## Quick start

```bash
sbx run --kit git+https://github.com/shelajev/sbx-rtk-kit.git claude .
```

That's it. RTK is on PATH and hooked into the agent. No credentials needed.

## Named sandbox

For a persistent sandbox you can re-attach to:

```bash
sbx create --name rtk-current \
  --kit git+https://github.com/shelajev/sbx-rtk-kit.git claude .

sbx run rtk-current
```

## How it works

Install (runs once at sandbox creation):

- Downloads the RTK binary to `~/.local/bin` via the official install script

Startup (runs each boot, idempotent):

- `rtk init -g` — hooks RTK into Claude Code (PreToolUse rewrite)
- `rtk init -g --agent cursor` — hooks RTK into Cursor
- `rtk init -g --copilot` — hooks RTK into GitHub Copilot
- `rtk init -g --gemini` — hooks RTK into Gemini CLI
- `rtk init --agent cline` — hooks RTK into Cline/Roo Code (project-scoped)
- Appends a short RTK usage hint to `CLAUDE.md` so the agent knows it's active

RTK works as a transparent command-rewriting proxy: when the agent runs `git status`, RTK intercepts it, filters and deduplicates the output, and returns a compact version. No configuration required.

## Local clone

If you clone this repo, `run.sh` runs a named sandbox using the local kit path:

```bash
./run.sh rtk-current
```

Use any sandbox name as the first argument:

```bash
./run.sh my-sandbox
```

## License

Apache 2.0.
