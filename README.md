# Hawkly agent skills

Skills that teach Claude Code, Codex, Cursor and other coding agents to work with [Hawkly](https://hawkly.dev), game
analytics for retention and player behavior.

| Skill | What it does |
|---|---|
| [`hawkly-godot`](skills/hawkly-godot/SKILL.md) | Installs and configures the Godot addon, adds the calls you choose and suggests events that answer your questions (without adding them on its own) |
| [`hawkly-unity`](skills/hawkly-unity/SKILL.md) | Installs and configures the Unity package, adds the calls you choose and suggests events that answer your questions (without adding them on its own) |
| [`hawkly-analytics`](skills/hawkly-analytics/SKILL.md) | Answers questions about your players with the Hawkly MCP tools: retention, funnels, version comparisons, sessions, noisy events. Needs the [Hawkly connector](https://hawkly.dev/docs/mcp/) |

## From the dashboard

In [the Hawkly dashboard](https://app.hawkly.dev), open your game's setup page and choose **Copy installation prompt**.
Paste it into your coding assistant with the game project open. The prompt asks it to install the skills in the project
and configure the SDK with the public key and config URL from the dashboard.

## Use without installing

Ask your agent to follow the skill by its link, for example:

> Install the Hawkly addon in my Godot project following https://raw.githubusercontent.com/hawkly-dev/skills/main/skills/hawkly-godot/SKILL.md

> Install the Hawkly package in my Unity project following https://raw.githubusercontent.com/hawkly-dev/skills/main/skills/hawkly-unity/SKILL.md

## Install

With Node.js 22.20 or later, from your project:

```sh
npx skills add hawkly-dev/skills
```

It detects your agents (Claude Code, Codex, Cursor and others) and installs the skills where each one reads them. Add
`-g` for every project, or `--skill hawkly-godot` (or `hawkly-unity`) for one skill.

**Claude (web and desktop):** download the zip of a skill from the
[latest release](https://github.com/hawkly-dev/skills/releases/latest) and upload it in
**Settings › Capabilities › Skills**.

**By hand:** copy `skills/<name>/` into the skills folder your agent reads (`.claude/skills/` for Claude Code,
`.agents/skills/` for Codex).

## About this repository

Documentation: [hawkly.dev/docs](https://hawkly.dev/docs/). Questions and suggestions: open an issue or write to
contato@hawkly.dev.

## License

[MIT](LICENSE).
