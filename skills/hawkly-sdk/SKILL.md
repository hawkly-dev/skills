---
name: hawkly-sdk
description: "Install the Hawkly analytics SDK in a game (Godot 4.4+, Unity 2022.3+, or a browser game in JavaScript/TypeScript: Phaser, three.js, PixiJS, plain canvas) and instrument gameplay events with it. Use when a developer asks to add Hawkly to a game project, configure its key, wire Hawkly calls into gameplay code, or suggest analytics events. Event ideas are suggestions only; never add them unless the developer picks them."
---

# Hawkly SDK

Hawkly is game analytics for retention and player behavior. Its SDK sends sessions, scenes, performance, errors and the game's own events. Every engine's SDK sends the same data with the same rules; only the install steps and the names of the calls differ. Documentation: https://hawkly.dev/docs/ (Markdown versions: https://hawkly.dev/llms.txt).

## 1. Detect the engine, then read its file

Look at the project root (ask which project to use if there is more than one candidate):

| Found | Engine | Read |
|---|---|---|
| `project.godot` | Godot | [references/godot.md](references/godot.md) |
| `ProjectSettings/ProjectVersion.txt` and `Assets/` | Unity | [references/unity.md](references/unity.md) |
| None of the above, and a `package.json` or an `index.html` that runs the game | Browser game (JavaScript) | [references/web.md](references/web.md) |

Read the engine's file before any change: it has the supported versions, the install steps, the exact API, the platform settings and how to verify. Any other engine (Unreal, GameMaker, Defold, a custom engine) has no Hawkly SDK yet: say so, and tell the developer to ask for it at contato@hawkly.dev.

Keep setup and instrumentation apart. "Install Hawkly" means install and configure the SDK; it does not authorize adding gameplay calls.

## 2. Configure

The developer's Hawkly dashboard (Keys and setup) gives a **public key** (`gh_pk_...`) and the **config URL** (`https://ingest.hawkly.dev`). Never invent a key. If the developer hasn't given one, leave the setting for them and say where to find it. The environment variables `HAWKLY_PUBLIC_KEY` and `HAWKLY_CONFIG_URL` override the project settings in Godot and Unity (useful to keep a key out of a public repository).

Set the game's version if it is empty (the engine file says where): version comparisons depend on it.

Change only what the integration needs. Don't refactor scenes, add dependencies or change gameplay to fit analytics.

## What is automatic

Every SDK already sends `session_start`, `session_end` (quit, idle, background, and crash rebuilt on the next launch), `perf` (fps per scene) and `error`. Godot and Unity also send `scene` changes; in a browser game they come from the set scene call. Never duplicate these with custom events.

## The calls

The same calls exist in every SDK, named in each language's style (the engine file has the exact syntax):

| Call | Use |
|---|---|
| event(name, props) | Something happened: count it, filter it, put it in funnels |
| metric(name, value, props) | A number to sum, average or see in percentiles |
| progress(step, status) | Progression funnels; status is `start`, `complete` or `fail` |
| earn(currency, amount), spend(currency, amount) | Game economy |
| set_session_property(key, value) | Context for the whole session (mode, difficulty, experiment variant); null removes |
| new_player() | Once, when the first save is created (see below) |
| set_scene(...) | Godot and Unity: only when levels swap without the engine's scene changing. Browser game: on every change of level or screen |
| set_consent(granted), forget_me(), get_player_id(), set_steam_id(id) | Privacy, only when the developer asks |

Calls never block or throw; invalid ones are skipped and counted.

## Rules for events

- Names: 1–64 chars from `a-z 0-9 _ . : -`, lowercase, no spaces, not starting with `_`. Stable `object_verb` names (`boss_killed`, `card_picked`).
- Props: a flat dictionary, up to 20 keys (`a-z 0-9 _`, 1–40 chars, not starting with `_`), values text ≤ 256 chars, numbers or booleans. No nested dictionaries or lists. Whole event ≤ 2 KB.
- Props are low-cardinality dimensions (level id, mode, weapon), never ids of matches, timestamps or seeds. Numbers to sum go in metric values.
- Never send personal data: names, emails, chat or typed text, precise location, payment details.
- Emit at the authoritative moment (level actually completed, purchase actually granted), not on UI animations, every frame or speculative clicks.
- Values that describe the whole session go in a session property.

## New players

If the game has a save file, mark the new player right before creating the first save. In an already released game, only when no save existed before this version, so existing players aren't marked as new. Propose this during setup; it improves retention numbers.

## Privacy

Don't add consent prompts, Steam ID or deletion flows unless the developer asks. If they ask: set consent after the player's choice, and a "delete my data" button calling forget me.

## Suggesting events

For suggestions, read [references/event-ideas.md](references/event-ideas.md) and tailor a short list to the game's real code and the developer's questions. Present them clearly as suggestions, each with the question it answers, where it would be emitted and its properties. Implement only the ones the developer picks.

## Verify and hand off

- Run the game from the editor, or on `localhost` in a browser game (a debug build): the SDK prints `HAWKLY_SESSION s_...`, and the session appears in the dashboard's Sessions with "Include tests" on, within a minute or two. Debug sessions never count in the main numbers.
- A warning "Hawkly is off" means a missing key or a config URL that isn't https (in a browser game, also a missing `game` or `version`).
- Don't send test events to a production game without the developer's approval.

In the handoff, list the setup changes, values the developer still has to fill in, what you tested, and the event suggestions you did not implement.
