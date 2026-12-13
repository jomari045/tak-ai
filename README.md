# tak-ai

This repo sets up five free Claude Code tools. Open the folder in Claude Code and trust it when you are asked: the plugins and the MCP server then install by themselves.

| # | Tool | What it does | Source |
|---|------|--------------|--------|
| 01 | **Impeccable** | Front-end design skill with an anti-"AI slop" detector (`/impeccable`) | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| 02 | **Claudex Loop** | Claude plans, Codex reviews the plan adversarially, then they swap jobs to build and inspect | [chaseai-yt/claudex-loop](https://github.com/chaseai-yt/claudex-loop) |
| 03 | **Playwright MCP** | Lets Claude control a real browser to test front ends | [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) |
| 04 | **HyperFrames** | Write HTML, render video | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) |
| 05 | **/last30days** | Researches a topic across Reddit, X, YouTube, HN, Polymarket, TikTok and more | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) |

## Where it is configured

- `.claude/settings.json`: the four plugin marketplaces and the plugins to enable
- `.mcp.json`: the Playwright MCP server

## Install by hand (for example, for every project)

```
/plugin marketplace add pbakaus/impeccable
/plugin install impeccable@impeccable
/plugin marketplace add chaseai-yt/claudex-loop
/plugin install claudex-loop@claudex-loop
/plugin marketplace add heygen-com/hyperframes
/plugin install hyperframes@hyperframes
/plugin marketplace add mvanhorn/last30days-skill
/plugin install last30days@last30days-skill
claude mcp add playwright npx @playwright/mcp@latest
```

## Requirements

- **Node.js** (for `npx`, used by Playwright MCP and the HyperFrames CLI)
- **Python 3.10+** (used by Claudex Loop and last30days)
- **Claudex Loop** also needs the Codex CLI, installed and logged in (`npm i -g @openai/codex`, then `codex login`)
- **last30days** works without keys. Some sources, such as X, need API keys: see its README.
