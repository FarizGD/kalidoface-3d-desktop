# Kalidoface 3D Desktop

This branch wraps the last published Kalidoface 3D web build in a lightweight Tauri 2 desktop shell.

## Current milestone

- Native Windows WebView2 window
- Existing Kalidoface 3D tracking UI and VRM renderer kept intact
- NSIS `.exe` and MSI bundle targets
- GitHub Actions Windows build workflow
- No Electron runtime

## Development

Requirements:

- Node.js 20+
- Rust stable
- Microsoft C++ Build Tools with **Desktop development with C++**
- Microsoft Edge WebView2 Runtime

Install dependencies:

```powershell
npm install
```

Run the desktop application:

```powershell
npm run desktop:dev
```

Build Windows installers:

```powershell
npm run desktop:build
```

Bundles are written below `src-tauri/target/release/bundle/`.

## Important upstream quirk

The latest upstream `glitch` branch contains the compiled application under `docs/`, but references a Svelte `src/` tree that is no longer present in the repository history available from the current branch. For the first desktop milestone, Tauri therefore packages the known-working compiled `docs/` build directly.

## Next milestone

1. Add a desktop streamer/capture mode.
2. Add a configurable solid green background for OBS chroma key.
3. Hide UI overlays while capture mode is active.
4. Improve webcam selection and persistence.
5. Investigate replacing or reconstructing the missing frontend source incrementally.
