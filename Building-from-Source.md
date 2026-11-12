# Building from Source

Requirements: Windows 10/11, Node.js 20+, Rust (stable, MSVC toolchain), and the [Tauri prerequisites](https://tauri.app/start/prerequisites/).

```sh
npm install
npm run tauri dev      # development: Vite on port 1420 + the Rust app
npm run tauri build    # release build + NSIS installer
```

The installer lands in `src-tauri/target/release/bundle/nsis/`.

## Tests

```sh
cd src-tauri && cargo test   # tracking engine, database, stats, Windows sampler
npx vitest run               # frontend time helpers
```

## Frontend only

```sh
npm run build   # tsc --noEmit + vite build into dist/
```

## Releasing

1. Bump `version` in `src-tauri/tauri.conf.json` and `package.json`.
2. Run `npm run tauri build`.
3. Copy the new `Dayframe_<version>_x64-setup.exe` into `landing/public/download/` and update the download links in `landing/index.html`.
