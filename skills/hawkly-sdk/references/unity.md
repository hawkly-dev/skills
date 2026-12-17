# Hawkly for Unity

Docs: https://hawkly.dev/docs/unity/

## Before editing

- Read `ProjectSettings/ProjectVersion.txt` (Unity version), `Packages/manifest.json`, the scenes in the build settings and how gameplay code is organized.
- Supported: Unity 2022.3+ with Mono or IL2CPP, on Windows, macOS, Linux, Android, iOS and WebGL. Older versions are not supported: say so before trying.

## Install

1. Add the package to `Packages/manifest.json` (or ask the developer to use Window › Package Manager › + › Add package from git URL):

```json
"dev.hawkly.sdk": "https://github.com/hawkly-dev/hawkly-unity.git#v0.1.0"
```

Pin the latest tag from https://github.com/hawkly-dev/hawkly-unity/tags. If the project already has `dev.hawkly.sdk`, change its tag only when the developer asks to update.

2. Configure in Edit › Project Settings › Hawkly: **Public Key** and **Config URL**. The first change creates `Assets/Resources/HawklySettings.asset`, the asset that goes into builds. If you can't open the editor, ask the developer to fill both fields.
3. Nothing goes into a scene: the package creates a hidden `Hawkly` object before the first scene loads.
4. The game's version is Player › Version (`bundleVersion` in `ProjectSettings/ProjectSettings.asset`).
5. Android needs Player › Other Settings › Internet Access set to **Require** (`ForceInternetPermission: 1`). A macOS build with App Sandbox needs the `com.apple.security.network.client` entitlement. WebGL needs no setting; tell the developer about the Web caveats (players per browser and site, Safari forgets players after 7 days away): https://hawkly.dev/docs/unity/#platforms

## API

`Hawkly` is a static class in the global namespace. Call it from the main thread.

```csharp
using System.Collections.Generic;

Hawkly.Event("boss_killed", new Dictionary<string, object> { ["boss"] = "dragon" });          // something happened
Hawkly.Metric("level_time_s", 42.5, new Dictionary<string, object> { ["level"] = "level_3" }); // a number to sum/average
Hawkly.Progress("level_3", "complete");          // start | complete | fail
Hawkly.Earn("gold", 50);                         // economy in
Hawkly.Spend("gold", 30);                        // economy out
Hawkly.SetSessionProperty("difficulty", "hard"); // context for the whole session; null removes
Hawkly.NewPlayer();                              // once, when the first save is created
Hawkly.SetScene("Levels/Level3");                // only if levels don't change the active scene
Hawkly.SetConsent(false);                        // stop collecting, delete local data
Hawkly.ForgetMe();                               // deletion request for this player
Hawkly.GetPlayerId();                            // random id, for a privacy screen
```

Props are a flat `Dictionary<string, object>` with `string`, number or `bool` values.

`scene` events follow the active scene (its path without `Assets/` and `.unity`). If the project loads levels additively or swaps level prefabs inside a scene that stays put, call `Hawkly.SetScene("Levels/Level3")` right after each new level loads, in the code that swaps levels.

New player, in the code that creates the first save:

```csharp
if (!File.Exists(savePath))
{
    Hawkly.NewPlayer();
    CreateSave();
}
```

## Verify

Press Play: the console prints `HAWKLY_SESSION s_...`. Window › Hawkly shows the events per minute of the session in Play Mode, to spot a noisy event.
