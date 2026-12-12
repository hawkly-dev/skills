---
name: hawkly-analytics
description: Answer questions about a game's players with the Hawkly MCP tools (retention, funnels, version comparisons, sessions, event volume). Use when the Hawkly connector is available and the user asks how their game is doing, where players quit, what changed between versions, or which events are noisy.
---

# Analyzing a game with Hawkly

Hawkly is game analytics; its MCP server (`https://api.hawkly.dev/mcp`) exposes read-only tools over the user's games, plus `create_panel`. Documentation: https://hawkly.dev/docs/mcp/ and https://hawkly.dev/docs/queries/.

## Start every analysis

1. With several games, call `list_games` and confirm which one.
2. Call `event_catalog` before writing filters: it lists the event names, their properties and the session properties the game actually sends. Never guess names.
3. Read the header of every answer: game, period, time zone, builds and sampling. Repeat it to the user when it matters ("release builds, last 7 days, estimated at 20%").

Defaults: last 7 days in the account's time zone, release builds only (`builds: "debug"` or `"all"` only if the user asks about tests), the account's only game.

## Pick the tool

| Question                                                         | Tool                                                                                  |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| How is the game doing?                                           | `overview`                                                                            |
| Any count, sum, average or percentile, grouped by up to 3 fields | `explore`                                                                             |
| Compare versions                                                 | `explore` with `group_by: ["build"]` (or `retention` / `sequence` grouped by `build`) |
| Where do players give up?                                        | `sequence` with the progression steps                                                 |
| Do players come back? D1/D7/D30                                  | `retention`                                                                           |
| What happened in a session?                                      | `sessions_search`, then `session_trace`                                               |
| Which events cost the most volume?                               | `event_volume`                                                                        |
| Is the SDK losing data?                                          | `sdk_health`                                                                          |
| How are rules, sampling and keys set?                            | `get_game_setup`                                                                      |
| What does a panel show?                                          | `list_panels`, then `get_panel`                                                       |

## Filter language

`field:value` equals, `-field:value` not equal, `field:pre*` prefix, `field:>N` (`>=`, `<`, `<=`) numeric, `field:(a OR b)` any of, space = AND. Fields: `type`, `name`, `scene`, `from`, `build`, `os`, `player`, `session`, `reason`, `value`, `prop.<key>`, `session.<key>`.

Sequences (`steps` of `sequence`, `query` of `sessions_search`): filters joined by `->` (later, anything in between) or `=>` (the very next game event), up to 6 steps.

Hawkly's shortcuts: progression is `name:_progress` with `prop.step` and `prop.status` (`start`, `complete`, `fail`); economy is `name:_economy` with `prop.currency` and `prop.flow` (`earn`, `spend`), the amount in `value`.

Example funnel:

```text
name:_progress prop.step:tutorial prop.status:start -> name:_progress prop.step:tutorial prop.status:complete -> name:_progress prop.step:level_1 prop.status:complete
```

A filter error comes back with the field and position: fix it and call again.

## Interpreting

- **Estimated:** with sampling on, counts are scaled by each player's weight. Say so.
- **Retention:** day N means exactly the Nth UTC day after the first, not "within N days". Without the `new_player()` marker, players from before the integration count as new and retention looks better than reality; the tool says when the marker is missing. Recommend the marker when it is.
- **Aggregated events** (by a rule) count right in totals but appear as one summary line in traces.
- **Small numbers:** with few players, call differences noise and say how many players are behind each number.
- Compare like with like: same period length, release builds, and mention version or sampling changes in the period.

## Changes are the developer's

You can't change rules, sampling, keys or the kill switch. When the analysis suggests one (for example, aggregating a noisy event found by `event_volume`), explain why and point to the screen: **Collection and rules** in the dashboard.

## Panels

When an answer has charts worth keeping (a funnel, retention by mode, a version comparison), offer `create_panel` with those widgets and give the user the link, so they can check the same numbers on screen. Create only what the user agrees to; never more than one panel per request.
