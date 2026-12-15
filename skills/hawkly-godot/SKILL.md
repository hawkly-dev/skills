---
name: hawkly-godot
description: Install the Hawkly analytics addon in a Godot 4.4+ game and instrument gameplay events with it. Use when a developer asks to add Hawkly to a Godot project, configure its key, wire Hawkly calls into gameplay code, or suggest analytics events. Event ideas are suggestions only; never add them unless the developer picks them.
---

# Hawkly for Godot

Hawkly is game analytics for retention and player behavior. Its Godot addon sends sessions, scenes, performance, errors and the game's own events. Documentation: https://hawkly.dev/docs/ (Markdown versions: https://hawkly.dev/llms.txt).

## Before editing

- Find `project.godot` and read the Godot version, the autoloads, the main scene and how gameplay code is organized.
- Hawkly supports Godot 4.4+ with GDScript. Error events need 4.5+. Godot 3 and .NET/C# projects are not supported: say so before trying.
- Keep setup and instrumentation apart. "Install Hawkly" means install and configure the addon; it does not authorize adding gameplay calls.

## Install

1. Get the addon from https://github.com/hawkly-dev/hawkly-godot (zip: https://github.com/hawkly-dev/hawkly-godot/archive/refs/heads/main.zip) and copy `addons/hawkly/` into the project. If the project already has `addons/hawkly/`, replace the folder only when the developer asks to update.
2. Enable the plugin: add `res://addons/hawkly/plugin.cfg` to `[editor_plugins] enabled` in `project.godot`, or ask the developer to enable **Hawkly** in Project › Project Settings › Plugins. Enabling it registers the `Hawkly` autoload; if you edit `project.godot` by hand, also add `Hawkly="*res://addons/hawkly/hawkly.gd"` under `[autoload]`.
3. Configure, with values from the developer's Hawkly dashboard (Keys and setup):

```ini
[hawkly]
public_key="gh_pk_..."
config_url="https://ingest.hawkly.dev"
```

Never invent a key. If the developer hasn't given one, leave the setting for them and say where to find it. The environment variables `HAWKLY_PUBLIC_KEY` and `HAWKLY_CONFIG_URL` override the settings (useful to keep a key out of a public repository).

4. Set `application/config/version` if it is empty: version comparisons depend on it.
5. Check the export presets the game uses (`export_presets.cfg`): Android needs **Permissions › Internet** on, and a macOS build with App Sandbox needs the **Network Client** entitlement, or nothing is sent. Web exports need no setting; tell the developer about the Web caveats (players per browser and site, Safari forgets players after 7 days away): https://hawkly.dev/docs/godot-platforms/

Change only what the integration needs. Don't refactor scenes, add dependencies or change gameplay to fit analytics.

## What is automatic

The addon already sends `session_start`, `session_end` (quit, idle, background, and crash rebuilt on the next launch), `scene` changes, `perf` (fps per scene) and `error` (Godot 4.5+). Never duplicate these with custom events.

## API

```gdscript
Hawkly.event("boss_killed", {"boss": "dragon"})          # something happened
Hawkly.metric("level_time_s", 42.5, {"level": "level_3"}) # a number to sum/average
Hawkly.progress("level_3", "complete")                    # start | complete | fail
Hawkly.earn("gold", 50)                                   # economy in
Hawkly.spend("gold", 30)                                  # economy out
Hawkly.set_session_property("difficulty", "hard")         # context for the whole session; null removes
Hawkly.new_player()                                       # once, when the first save is created
Hawkly.set_scene(level)                                   # only if levels swap inside a SubViewport/container (0.3.0+)
Hawkly.set_consent(false)                                 # stop collecting, delete local data
Hawkly.forget_me()                                        # deletion request for this player
Hawkly.get_player_id()                                    # random id, for a privacy screen
```

Calls never block or throw; invalid ones are skipped and counted.

`scene` events are automatic from `current_scene`. If the project swaps levels inside a node that stays put (a `SubViewport`, a level container), `current_scene` never changes: call `Hawkly.set_scene(level)` right after adding each new level, in the code that swaps levels (needs addon 0.3.0+).

## Rules for events

- Names: 1–64 chars from `a-z 0-9 _ . : -`, lowercase, no spaces, not starting with `_`. Stable `object_verb` names (`boss_killed`, `card_picked`).
- Props: flat dictionary, up to 20 keys (`a-z 0-9 _`, 1–40 chars, not starting with `_`), values text ≤ 256 chars, numbers or booleans. Whole event ≤ 2 KB.
- Props are low-cardinality dimensions (level id, mode, weapon), never ids of matches, timestamps or seeds. Numbers to sum go in `metric` values.
- Never send personal data: names, emails, chat or typed text, precise location, payment details.
- Emit at the authoritative moment (level actually completed, purchase actually granted), not on UI animations, every frame or speculative clicks.
- Values that describe the whole session (mode, difficulty, experiment variant) go in `set_session_property`.

## new_player()

If the game has a save file, call `Hawkly.new_player()` right before creating the first save. In an already released game, only when no save existed before this version, so existing players aren't marked as new. Propose this during setup; it improves retention numbers.

## Privacy

Don't add consent prompts, Steam ID (`set_steam_id`) or deletion flows unless the developer asks. If they ask, `set_consent(accepted)` after the player's choice and a "delete my data" button calling `Hawkly.forget_me()`.

## Suggesting events

For suggestions, read [references/event-ideas.md](references/event-ideas.md) and tailor a short list to the game's real code and the developer's questions. Present them clearly as suggestions, each with the question it answers, where it would be emitted and its properties. Implement only the ones the developer picks.

## Verify and hand off

- Run the game from the editor (debug build): the output prints `HAWKLY_SESSION s_...`, and the session appears in the dashboard's Sessions with "Include tests" on, within a minute or two. Debug sessions never count in the main numbers.
- A warning "Hawkly is off" means a missing key or a config URL that isn't https.
- Don't send test events to a production game without the developer's approval.

In the handoff, list the setup changes, values the developer still has to fill in, what you tested, and the event suggestions you did not implement.
