# claude-skill-dev-server

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that manages dev servers via tmux sessions.

## Features

- Start/stop/restart dev servers in background tmux sessions
- Session names derived from project directory name (e.g., `my-blog/` → session `my-blog`)
- Auto-detect dev command from `package.json`
- Log viewing and health checks
- Monorepo support (`{name}-backend`, `{name}-frontend`)
- Port conflict recovery

## Prerequisites

- [tmux](https://github.com/tmux/tmux) must be installed
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI

## Install

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/arahansa/claude-skill-dev-server.git ~/.claude/skills/dev-server
```

## Usage

Once installed, Claude Code automatically triggers this skill when you say things like:

- "서버 띄워" / "dev 서버 시작"
- "start dev server" / "run dev server"
- "서버 재시작" / "restart server"
- "서버 로그" / "server logs"

### Examples

```
> 서버 띄워
# Starts a tmux session named after your project directory

> 서버 로그 보여줘
# Shows recent dev server output

> 서버 재시작
# Kills and restarts the tmux session
```

## How It Works

1. **Pre-check**: Looks for an existing tmux session named after the current directory
2. **Start**: Creates a new tmux session running the detected dev command
3. **Health check**: Waits 3 seconds, then reads the tmux pane output to verify startup
4. **Ongoing**: Logs, status, stop, and restart commands all target the same session

## Session Naming

| Project type | Command | Session name (in `my-blog/`) |
|---|---|---|
| Next.js | `pnpm dev` | `my-blog` |
| NestJS | `pnpm run start:dev` | `my-blog` |
| Monorepo | backend + frontend | `my-blog-backend`, `my-blog-frontend` |
| Vite | `pnpm dev` | `my-blog` |

## License

MIT
