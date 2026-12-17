# Hawkly for Godot

Docs: https://hawkly.dev/docs/godot/

## Before editing

- Read `project.godot`: the Godot version, the autoloads, the main scene and how gameplay code is organized.
- Supported: Godot 4.4+ with GDScript. Error events need 4.5+. Godot 3 and .NET/C# Godot projects are not supported: say so before trying.

## Install

1. Get the addon from https://github.com/hawkly-dev/hawkly-godot (zip: https://github.com/hawkly-dev/hawkly-godot/archive/refs/heads/main.zip) and copy `addons/hawkly/` into the project. If the project already has `addons/hawkly/`, replace the folder only when the developer asks to update.
2. Enable the plugin: add `res://addons/hawkly/plugin.cfg` to `[editor_plugins] enabled` in `project.godot`, or ask the developer to enable **Hawkly** in Project › Project Settings › Plugins. Enabling it registers the `Hawkly` autoload; if you edit `project.godot` by hand, also add `Hawkly="*res://addons/hawkly/hawkly.gd"` under `[autoload]`.
3. Configure in `project.godot`, merging with the other settings:

```ini
[hawkly]
public_key="gh_pk_..."
config_url="https://ingest.hawkly.dev"
```

4. The game's version is `application/config/version` (Project › Project Settings › Application › Config › Version).
5. Check the export presets the game uses (`export_presets.cfg`): Android needs **Permissions › Internet** on, and a macOS build with App Sandbox needs the **Network Client** entitlement, or nothing is sent. Web exports need no setting; tell the developer about the Web caveats (players per browser and site, Safari forgets players after 7 days away): https://hawkly.dev/docs/godot/#platforms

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

`scene` events follow `current_scene`. If the project swaps levels inside a node that stays put (a `SubViewport`, a level container), `current_scene` never changes: call `Hawkly.set_scene(level)` right after adding each new level, in the code that swaps levels (needs addon 0.3.0+).

New player, in the code that creates the first save:

```gdscript
if not FileAccess.file_exists(SAVE_PATH):
    Hawkly.new_player()
    create_save()
```

## Verify

Run the game from the editor (F5): the output prints `HAWKLY_SESSION s_...`.
