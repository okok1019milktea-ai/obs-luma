# OBS Studio — Cartoon Buttons Build Kit

This repository is a small build kit for the OBS Studio source revision supplied by the user.
It does **not** reimplement OBS. GitHub Actions clones the exact upstream OBS commit, initializes
its official submodules, applies one focused UI patch, then uses the upstream Windows build and
packaging scripts.

## What changes

Only the main OBS control dock buttons are restyled with a soft cartoon / hand-drawn appearance:

- Start Streaming
- Start Broadcast (when available)
- Start Recording / Pause
- Replay Buffer / Save Replay
- Start Virtual Camera / Virtual Camera Settings
- Studio Mode
- Settings

Buttons use warm paper colors, pastel fills, slightly irregular rounded outlines, a thicker lower
edge, hover states, and a short press animation. Their existing Qt signals and OBS actions remain
unchanged. The rest of the OBS interface is intentionally kept as-is.

## Build on GitHub

1. Create an empty GitHub repository.
2. Upload the contents of this build-kit folder (not the outer folder itself).
3. Commit the files. The repository should contain:

   ```text
   .github/workflows/build-obs-cartoon-windows.yml
   patches/cartoon-buttons.patch
   README.md
   ```

4. Open **Actions**.
5. Select **Build OBS Cartoon Buttons (Windows x64)**.
6. Click **Run workflow** and select the `main` branch.
7. When the run succeeds, open the run summary and download the artifact
   `OBS-Cartoon-Buttons-Windows-x64`.
8. Extract the downloaded ZIP and launch the included `obs64.exe` (normally under `bin/64bit`).

The workflow pins the OBS source commit to `8057a2e642bd3700d3ace9dce987e12d3c99b0b8`, which
matches the source archive used to prepare this patch. It fetches the original OBS source and
submodules automatically; you do not need to upload the full OBS source tree or any dependency
folders to your own repository.

## Important: this is a portable application package, not a single-file OBS executable

OBS is made of an executable plus required DLLs, Qt plugins, OBS plugins, locales, and runtime
resources. Keep the extracted folder structure intact and run `obs64.exe` from inside it. Moving
only `obs64.exe` to another folder will not work.

## License

OBS Studio is distributed under GNU GPL version 2 or later. This build kit contains a modification
patch for OBS source code and does not remove or replace upstream copyright notices or license
files. The built application remains subject to the OBS license and the licenses of bundled
third-party components. See the upstream `COPYING` and `THIRD_PARTY_NOTICES` files in the source.
