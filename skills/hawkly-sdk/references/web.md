# Hawkly for the web (JavaScript)

Docs: https://hawkly.dev/docs/web/

For games written in JavaScript or TypeScript that run in the browser: Phaser, three.js, PixiJS, Babylon.js, plain canvas or DOM. A Godot or Unity game exported to the Web uses its engine's SDK instead: read that engine's file.

## Before editing

- Read `package.json` (bundler, game library and its version), the entry file that starts the game, and how the code changes level or screen. Without `package.json`, read the HTML page that loads the scripts.
- Supported: Chrome/Edge 98, Firefox 94, Safari 15.4, or later. On older browsers the SDK stays off.
- Check whether the game is also wrapped (Electron, Tauri, Capacitor) and whether the page sets a `Content-Security-Policy`: both need a step below.

## Install

1. With npm (or the package manager the project already uses):

```sh
npm install @hawkly-dev/web
```

Without a bundler, add the minified file before the game's script. It defines `window.Hawkly`. Pin the latest version from https://www.npmjs.com/package/@hawkly-dev/web:

```html
<script src="https://cdn.jsdelivr.net/npm/@hawkly-dev/web@0.1.1/dist/hawkly.min.js"></script>
```

2. Start it once, in the entry file, before the game's own code calls it:

```js
import { Hawkly } from "@hawkly-dev/web";

Hawkly.init({
  publicKey: "gh_pk_...",
  configUrl: "https://ingest.hawkly.dev",
  game: "my-game", // a fixed name for this game
  version: "1.4.0", // the game's version
  engine: "phaser 3.90", // optional
});
```

- `game`: pick a short name from the project and tell the developer it must never change after publishing: the player id is stored under it, so a new name turns every player into a new one.
- `version`: use the version the project already has (`package.json`, a constant, a build variable). Ask when there is none.
- There are no environment variables: if the project already reads its settings from one (`import.meta.env`, `process.env`), follow that.
- Calls made before `init` are ignored; calls made right after it are kept until it is ready.

3. Debug or release: `localhost`, `*.local` and files opened from disk count as tests; any other address counts as release. With Vite, pass `debug: import.meta.env.DEV`; it is `false` in every `vite build`, so it doesn't mark a staging site as a test. A staging site needs `debug: true`: with Vite, build it with `vite build --mode staging` and pass `debug: import.meta.env.MODE !== "production"` instead. A wrapped game runs from `localhost`, so its published build needs `debug: false`.
4. With a `Content-Security-Policy`, `connect-src` must allow `https://ingest.hawkly.dev` and the batch address that comes in its answer (`ingest_url`, in the browser's Network tab).

## API

```js
Hawkly.setScene("level_3");                       // every time the player changes level or screen
Hawkly.event("boss_killed", { boss: "dragon" });  // something happened
Hawkly.metric("level_time_s", 42.5, { level: "level_3" }); // a number to sum/average
Hawkly.progress("level_3", "complete");           // start | complete | fail
Hawkly.earn("gold", 50);                          // economy in
Hawkly.spend("gold", 30);                         // economy out
Hawkly.setSessionProperty("difficulty", "hard");  // context for the whole session; null removes
Hawkly.newPlayer();                               // once, when the first save is created
Hawkly.setConsent(false);                         // stop collecting, delete local data
Hawkly.forgetMe();                                // deletion request for this player
Hawkly.getPlayerId();                             // random id, for a privacy screen
Hawkly.close();                                   // the game leaves a page that stays open
```

Props are a flat object with text, number or boolean values.

**Scenes are not automatic here:** there is no engine to ask, so without `setScene` every event has an empty scene. Propose the call during setup, in the one place that changes level or screen (in Phaser, each scene's `create`).

New player, in the code that creates the first save. Use the game's own check for an existing save (`SAVE_KEY` is a placeholder): a wrong key marks every player as new.

```js
if (!localStorage.getItem(SAVE_KEY)) {
  Hawkly.newPlayer();
  createSave();
}
```

If the developer needs the player's permission before collecting anything, call `Hawkly.init` only after the player accepts.

## Verify

Open the game on `localhost`: the console prints `HAWKLY_SESSION s_...`, and the Network tab shows a `POST` to `/v1/batch` answered with `202` within a few seconds. An ad blocker can block it: turn it off for the page. Automated browsers (Playwright, Selenium) are ignored: to verify with one, pass `allowAutomation: true` only for that run.
