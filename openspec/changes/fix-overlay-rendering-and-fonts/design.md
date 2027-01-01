## Context

See `proposal.md`. Current state:

- `menus::build_font()` uses `ecm/fonts/` relative to the working directory and expects `NotoSansJP-Regular.ttf`. The repository contains `NotoSansJP-Regular.otf`. The audit confirmed that ImGui's default font contains `ñ` and `á` but not Cyrillic, Japanese, `č`, or typographic apostrophes.
- `select_frame_callback()` permanently chooses the first of `EndScene` or `Present`. `EndScene` normally wins, so the overlay runs at every `EndScene`.
- `hkPresent` renders without `BeginScene` and `EndScene`. The bundled ImGui DX9 example opens a scene first.
- The ImGui backend keeps a reference to the device it was initialized with.
- `ImGui::End()` is only called when `ImGui::Begin()` returns true.

GameFlowState, playlist context, pause, and chyron behavior are unaffected. First-frame initialization still waits for loaded settings.

## Goals / Non-Goals

**Goals:** readable names in real packages, one overlay pass per frame, and safe device changes.

**Non-Goals:** a new renderer backend or a new input model.

## Decisions

### D1. Deploy fonts under `ecm-r/fonts/`
Resolve them beside the plugin with the path layer of `fix-non-ascii-install-paths`. Correct the Japanese extension. Copy the fonts and `OFL.txt` in the post-build step and in both workflows, and extend the staging check.
- Alternative: embed fonts in the plugin. Rejected: it adds about 6 MB to a DLL loaded by a 32-bit process and prevents replacement.
- Alternative: use Windows fonts. Rejected: availability differs, especially under Proton.

### D2. Limit glyph ranges
Load Latin, Latin Extended-A, Cyrillic, general punctuation, ImGui's Japanese range, and the emoji blocks present in the bundled monochrome font. Measure atlas size and startup time. Reduce ranges if the texture exceeds 4096 pixels per side.

### D3. Prefer Present after measuring callbacks
First count `EndScene` calls per `Present` on native D3D9, dgVoodoo2, and DXVK. If the count is above one, draw from `Present`, inside its own scene, on the back buffer, restoring the previous render target. Continue to use `EndScene` when no `Present` callback arrives.
- If the count is always one, keep `EndScene` as the primary path and correct only the `Present` fallback.

### D4. Track the active device
Compare the callback device with the initialized device. On a change, shut down and initialize the DX9 backend while keeping the ImGui context and audio state. Release the old reference when capture sees a new `CreateDevice` call, because a retained reference can block exclusive mode.

### D5. Filter in the Playlist menu
Keep a filtered index list rebuilt when the text or metadata changes, and draw it with `ImGuiListClipper`. Add the new label to both bundles and to the compiled defaults. Letter-case folding covers ASCII only.

## Risks / Trade-offs

- [Packages grow] → record the compressed size in the PR notes.
- [Drawing at Present differs between wrappers] → keep the measured fallback per callback, not per wrapper name.
- [Keyboard text also reaches the game] → keep the search box optional and record any in-game side effect for the input study.

## Validation

Release | Win-x86 build, package inspection, mixed-script names, resolution changes, Alt+Tab, and native D3D9, dgVoodoo2, and DXVK.

## Canonical files

`src/app/menus/menus.cpp`, `src/app/hook/impl/d3d9_impl.cpp`, `fonts/`, `lua/windows.lua`, `.github/workflows/build.yml`.
