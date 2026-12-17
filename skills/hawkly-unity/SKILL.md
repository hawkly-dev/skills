---
name: hawkly-unity
description: Install the Hawkly analytics package in a Unity 2022.3+ game and instrument gameplay events with it. Use when a developer asks to add Hawkly to a Unity project, configure its key, wire Hawkly calls into gameplay code, or suggest analytics events. Event ideas are suggestions only; never add them unless the developer picks them.
---

# Hawkly for Unity

Hawkly is game analytics for retention and player behavior. Its Unity package sends sessions, scenes, performance, errors and the game's own events, the same data as the Godot addon. Documentation: https://hawkly.dev/docs/unity/ (Markdown versions: https://hawkly.dev/llms.txt).

## Before editing

- Read `ProjectSettings/ProjectVersion.txt` (Unity version), `Packages/manifest.json`, the scenes in the build settings and how gameplay code is organized.
- Hawkly supports Unity 2022.3+ with Mono or IL2CPP, on Windows, macOS, Linux, Android, iOS and WebGL. Older Unity versions are not supported: say so before trying.
- Keep setup and instrumentation apart. "Install Hawkly" means install and configure the package; it does not authorize adding gameplay calls.

## Install

1. Add the package to `Packages/manifest.json` (or ask the developer to use Window › Package Manager › + › Add package from git URL):

```json
"dev.hawkly.sdk": "https://github.com/hawkly-dev/hawkly-unity.git#v0.1.0"
```

Pin the latest tag from https://github.com/hawkly-dev/hawkly-unity/tags. If the project already has `dev.hawkly.sdk`, change its tag only when the developer asks to update.

2. Configure, with values from the developer's Hawkly dashboard (Keys and setup): in Edit › Project Settings › Hawkly, **Public Key** (`gh_pk_...`) and **Config URL** (`https://ingest.hawkly.dev`). The first change creates `Assets/Resources/HawklySettings.asset`; that asset is what goes into builds. Never invent a key. If the developer hasn't given one, leave the setting for them and say where to find it. The environment variables `HAWKLY_PUBLIC_KEY` and `HAWKLY_CONFIG_URL` override the asset (useful to keep a key out of a public repository).

3. Nothing goes into a scene: the package creates a hidden `Hawkly` object before the first scene loads.

4. Set Player › Version (`bundleVersion` in `ProjectSettings/ProjectSettings.asset`) if it is the default: version comparisons depend on it.

5. Android needs Player › Other Settings › Internet Access set to **Require** (`ForceInternetPermission: 1`), or requests may be blocked. A macOS build with App Sandbox needs the `com.apple.security.network.client` entitlement. WebGL needs no setting; tell the developer about the Web caveats (players per browser and site, Safari forgets players after 7 days away): https://hawkly.dev/docs/unity-platforms/

Change only what the integration needs. Don't refactor scenes, add dependencies or change gameplay to fit analytics.

## What is automatic

The package already sends `session_start`, `session_end` (quit, idle, background, and crash rebuilt on the next launch), `scene` changes (the active scene's path without `Assets/` and `.unity`), `perf` (fps per scene) and `error` (exceptions and `Debug.LogError`). Never duplicate these with custom events.

## API

```csharp
using System.Collections.Generic;

Hawkly.Event("boss_killed", new Dictionary<string, object> { ["boss"] = "dragon" });          // something happened
Hawkly.Metric("level_time_s", 42.5, new Dictionary<string, object> { ["level"] = "level_3" }); // a number to sum/average
Hawkly.Progress("level_3", "complete");     // start | complete | fail
Hawkly.Earn("gold", 50);                    // economy in
Hawkly.Spend("gold", 30);                   // economy out
Hawkly.SetSessionProperty("difficulty", "hard"); // context for the whole session; null removes
Hawkly.NewPlayer();                         // once, when the first save is created
Hawkly.SetScene("Levels/Level3");           // only if levels don't change the active scene
Hawkly.SetConsent(false);                   // stop collecting, delete local data
Hawkly.ForgetMe();                          // deletion request for this player
Hawkly.GetPlayerId();                       // random id, for a privacy screen
```

`Hawkly` is a static class in the global namespace. Calls never block or throw; invalid ones are skipped and counted. Call them from the main thread.

`scene` events follow the active scene. If the project loads levels additively or swaps level prefabs inside a scene that stays put, the active scene never changes: call `Hawkly.SetScene("Levels/Level3")` right after each new level loads, in the code that swaps levels.

## Rules for events

- Names: 1–64 chars from `a-z 0-9 _ . : -`, lowercase, no spaces, not starting with `_`. Stable `object_verb` names (`boss_killed`, `card_picked`).
- Props: flat `Dictionary<string, object>`, up to 20 keys (`a-z 0-9 _`, 1–40 chars, not starting with `_`), values `string` ≤ 256 chars, numbers or `bool`. No nested dictionaries, lists or objects. Whole event ≤ 2 KB.
- Props are low-cardinality dimensions (level id, mode, weapon), never ids of matches, timestamps or seeds. Numbers to sum go in `Metric` values.
- Never send personal data: names, emails, chat or typed text, precise location, payment details.
- Emit at the authoritative moment (level actually completed, purchase actually granted), not on UI animations, every frame (`Update`) or speculative clicks.
- Values that describe the whole session (mode, difficulty, experiment variant) go in `SetSessionProperty`.

## NewPlayer()

If the game has a save file, call `Hawkly.NewPlayer()` right before creating the first save. In an already released game, only when no save existed before this version, so existing players aren't marked as new. Propose this during setup; it improves retention numbers.

## Privacy

Don't add consent prompts, Steam ID (`SetSteamId`) or deletion flows unless the developer asks. If they ask, `Hawkly.SetConsent(accepted)` after the player's choice and a "delete my data" button calling `Hawkly.ForgetMe()`.

## Suggesting events

For suggestions, read [references/event-ideas.md](references/event-ideas.md) and tailor a short list to the game's real code and the developer's questions. Present them clearly as suggestions, each with the question it answers, where it would be emitted and its properties. Implement only the ones the developer picks.

## Verify and hand off

- Press Play in the editor (a debug build): the console prints `HAWKLY_SESSION s_...`, and the session appears in the dashboard's Sessions with "Include tests" on, within a minute or two. Play Mode and Development Builds never count in the main numbers.
- Window › Hawkly shows the events per minute of the session in Play Mode, to spot a noisy event.
- A warning "Hawkly is off" means a missing key or a config URL that isn't https.
- Don't send test events to a production game without the developer's approval.

In the handoff, list the setup changes, values the developer still has to fill in, what you tested, and the event suggestions you did not implement.
