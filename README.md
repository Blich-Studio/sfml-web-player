# SFML Web Player

Build a C++ SFML game for the browser, embed it in Vue 3 or plain TypeScript, or export a standalone ZIP for itch.io. Your game keeps its own `main()`, window, event loop and drawing code. The player runs WebAssembly and renders through WebGL without SDL.

[Quick start](#quick-start) · [Add a game](#add-a-game) · [Player API](docs/player-api.md) · [itch.io](#publish-on-itchio) · [Contributing](CONTRIBUTING.md)

![Orbit Breaker running in the Vue player with score, lives and playback controls](docs/orbit-breaker.png)

## Quick start

Install Node.js 22.12+ or 24, npm, Git, Python 3, CMake 3.28+, Ninja and `patch`. The first build downloads the compiler and SFML sources. Allow several minutes and a few GB of disk space. A native SFML installation is optional.

```sh
git clone https://github.com/Blich-Studio/sfml-web-player.git
cd sfml-web-player
npm ci
npm run setup:wasm
npm run dev
```

Open the URL Vite prints. **Orbit Breaker** ships with this repository. Launch with **Space**, a click or a tap. Move with **← / →**, the mouse or a finger. The demo has pause, restart, fullscreen and a source viewer.

`setup:wasm` installs Emscripten 4.0.23 in `.build/emsdk/` and compiles the configured games. You can skip it if a compatible `emcmake` is already on your PATH.

### Daily workflow

Run commands from the repository root. After editing C++ or assets, keep Vite running, run **`npm run build:wasm`** in a second terminal and reload the page. Vue and CSS changes use Vite's live reload.

| Goal | Command | Result |
| --- | --- | --- |
| Develop locally | `npm run dev` | Incremental C++ build and Vite dev server |
| Recompile games | `npm run build:wasm` | JS, Wasm and optional data in `public/games/` |
| Build the full demo | `npm run build` | Type-checked production site in `dist/` |
| Preview the demo | `npm run preview` | Local HTTP server for `dist/` |
| Export one game | `npm run build:itch -- orbit` | `releases/orbit.zip` and an unpacked copy |
| Check types | `npm run check` | Vue and TypeScript diagnostics |
| Run fast tests | `npm run test:unit` | Clock, frame scheduling and CLI argument checks |
| Run all tests | `npm test` | Production build, unit tests and Chromium tests |

Before the first full test run, install Chromium with `npx playwright install chromium`. See [Contributing](CONTRIBUTING.md) for focused checks.

## Add a game

Start with the included [Orbit Breaker sources](examples/orbit-breaker/) or your own SFML 3 project. Add a target to [CMakeLists.txt](CMakeLists.txt). Include all C++ translation units.

```cmake
sfml_web_game(my_game
    SOURCES
        games/my_game/main.cpp
        games/my_game/Game.cpp
    ASSETS games/my_game/assets
)
```

Omit `ASSETS` for games without packaged files. The directory is mounted at `/assets` in the virtual filesystem. A file named `games/my_game/assets/ship.png` is available to C++ as `assets/ship.png`. Use `target_include_directories(my_game PRIVATE ...)` for extra include paths.

Restart `npm run dev` after adding a target. Select it from the game switcher or open `/?game=my_game`. The player reads the canvas dimensions from SFML. Games that draw their own interface need no extra JavaScript exports.

To build and test just this game, use its standalone page.

```sh
npm run build:itch -- my_game
npm run preview -- --outDir releases/my_game
```

To embed it in your own Vue app, run `npm run build:wasm` and serve the generated game files together. A component next to [SfmlGame.vue](src/SfmlGame.vue) can mount the JS loader directly.

```vue
<script setup lang="ts">
import { ref } from 'vue'
import SfmlGame from './SfmlGame.vue'

const player = ref<InstanceType<typeof SfmlGame>>()
</script>

<template>
  <SfmlGame ref="player" src="./games/my_game.js" title="My game"
    @ready="player?.focus()" @error="console.error" />
  <button @click="player?.restart()">Restart</button>
</template>
```

The [player API](docs/player-api.md) covers the files to copy, plain TypeScript, events, pause and optional C++ exports.

### Keep an external game private

Declare local projects in `games.local.cmake` at the repository root. This optional, ignored file uses the same helper as [CMakeLists.txt](CMakeLists.txt). For example, the following configuration builds an external project without changing its native build.

```cmake
set(game_dir "/absolute/path/to/my-game")
sfml_web_game(my_game
    SOURCES "${game_dir}/src/main.cpp" "${game_dir}/src/Game.cpp"
    ASSETS "${game_dir}/assets"
)
```

Local targets appear in the development server. Keep that server private. The production demo includes only Orbit Breaker, and standalone builds contain only the selected target. Keep private assets out of the repository and review the contents of a ZIP before distributing it.

## Publish on itch.io

```sh
npm run build:itch -- orbit
npm run preview -- --outDir releases/orbit
```

1. Try the unpacked build at the local preview URL. Click inside the game to give it keyboard focus.
2. Upload **`releases/orbit.zip`** as an **HTML Game** for browser play. The build checks [itch.io's archive limits](https://itch.io/docs/creators/html5#zip-file-requirements) and puts `index.html` at the root with relative URLs.
3. Choose **Embed in page** at your game's native size, such as **960 × 540** for Orbit Breaker. Keep Click to Play enabled and optionally enable itch.io's fullscreen button.
4. Check the hosted draft before publishing. See [itch.io's HTML5 guide](https://itch.io/docs/creators/html5) for embed options.

Replace `orbit` with any configured target. With no argument, `npm run build:itch` uses `SFML_DEFAULT_GAME` from your environment or `.env.local` and falls back to `orbit`. See [.env.example](.env.example). Exporting a ZIP leaves `dist/` untouched. Include relevant credits in [third-party notices](public/third-party-notices.txt) before distributing a build.

## Compatibility and troubleshooting

This project builds C++20 source using a [pinned community port of SFML 3.1](https://github.com/Zombieschannel/SFML/tree/e6411bb48741e93045a2b1c3adc8e6783fcd6f70) and a [local patch](cmake/sfml-web.patch). Each instance supports one window, Graphics, Window and System. Audio and Network are disabled. The renderer uses EGL, OpenGL ES 2 and WebGL 1. Desktop executables, native plugins and arbitrary desktop OpenGL calls cannot run directly.

| Symptom | What to check |
| --- | --- |
| `emcmake` is missing | Run `npm run setup:wasm` in the repository root. |
| A source change is missing | Rebuild with `npm run build:wasm` and reload, or regenerate the ZIP for a release. |
| Blank game or missing assets | Serve over HTTP. Check filename case, relative URLs and the server's `application/wasm` MIME type. Keep the loader, Wasm and data together. |
| The page freezes | Ensure each iteration reaches `window.display()` or returns from `main()`. Avoid blocking waits, sleeps and desktop frame limiters. |
| Keyboard controls do nothing | Click the game canvas. Tab moves focus out of the player. |

For setup problems or reproducible bugs, see the [contribution guide](CONTRIBUTING.md) or [open an issue](https://github.com/Blich-Studio/sfml-web-player/issues).

## License

SFML Web Player is available under the [MIT License](LICENSE). The demo and standalone builds include a copy as `sfml-web-player-license.txt`. Third-party components retain their [own licenses](public/third-party-notices.txt).
