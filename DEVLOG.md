# AMER-4GB — Development Log

## Project objectives

- Fix black menus and loading screens.
- Investigate gameplay glitches if they arise.
- Improve stability on 4 GB VRAM GPUs.
- Investigate MiniXS alternative lighting.
- Target 15–20 native FPS and 30 FPS with frame generation.
- Preserve visual quality wherever possible.

## Target hardware

- CPU: Intel Core i7-11800H
- GPU: RTX 3050 Ti Laptop (4 GB VRAM)
- RAM: 16 GB DDR4 3200 MT/s
- OS: Windows 11

## Entry #001 — 2026-12-14

### Repository initialization

- Upstream: https://github.com/MorizBrasco/amer
- Version: v5.2.5
- Baseline commit: 43caa0d
- Development branch: dev/4gb
- Repository folder: amer-4gb
- Source modifications: None

### Known issues

- Black main menu despite functional navigation.
- Black loading screen.
- RGB reflection artifacts with 6 GB optimization disabled.

    ### Gameplay observations

    - AMER: Gameplay and collision generally working correctly
    during testing.
    - Jason's personal vehicle previously failed to start,
    but the issue no longer appears to occur.
    Cause unknown.
    - MiniXS: Collision and texture streaming issues observed.
    Not currently reproduced in AMER.

### Previous diagnostic tests for black loading/menu screen

| Test | Result |
|---|---|
| Fullscreen / windowed | No improvement |
| DLSS disabled | No improvement |
| Shader heap 1024 MiB | No improvement |
| Shader heap 2048 MiB | No improvement |
| 6 GB optimization disabled | UI still broken |
| LARP_PRESENT_QUEUE=0 | UI still broken |

Presentation queue override was not independently
verified inside the runner.

### Findings

- Menu navigation works despite invisible rendering.
- Half-resolution UI is unlikely to be the root cause.
- Disabling 6 GB optimization reintroduces RGB artifacts.
- UI compositing and display-plane handling are suspects.

### Rollback

- Presentation queue environment override removed.
- No source modifications to revert.

### Next steps

- Create isolated development runtime.
- Compile unmodified baseline.
- Verify baseline behavior.
- Investigate UI compositing and presentation code.

## Entry #002 — 2026-12-15 — Black menu diagnostics

- **Verified:** Launcher removes all inherited `LARP_*` variables.
- **Location:** `launcher/LarpUniversalLauncher.cs:3244–3250`.
- **Consequence:** Previous PowerShell presentation queue test was invalid.
- **Diagnostic tool:** Created `AMER-DEV/launch-test.ps1` to bypass launcher environment overrides.
- **Baseline:** Direct launch reproduces the black menu.
- **Test A:** `LARP_HOST_FLOAT=0` — black menu persists; menu remains responsive.
- **Test B:** `LARP_PRESENT_QUEUE=0` — black menu persists; menu remains responsive.
- **Conclusion:** Neither environment override resolves the black menu independently.
- **Verified:** RT ON (Standard executable) displays the menu and loading screens correctly. RT OFF (Legacy executable) produces black menu and loading screens.
- **Verified:** Frame generation is disabled throughout testing.
- **Observed:** RGB reflection artifacts occur less frequently when background applications are closed.
- **Hypothesis:** RAM/VRAM pressure contributes to RGB reflection artifacts. Causation remains unconfirmed.
- **Storage:** Increased available SSD space from approximately 62 GB to 142 GB.
- **Source modifications:** None.
- **Root cause of black menu:** Still unknown.
- **Next step:** Investigate legacy UI rendering, resource copying and compositing paths.

## Entry #003 — 2026-12-15 — Legacy compositor root signature mismatch

- **Branch:** `dev/4gb-legacy`
- **Base commit:** `fb37790` (upstream/amer-legacy, v5.2.5)
- **Reference:** Standard branch, commit `43caa0d`.
- **File modified:** `crates/larp-gpu/src/planes.rs`
- **Location:** Line 211.
- **Verified defect:** Legacy introduces a fourth shader constant (`soft`) without increasing the D3D12 root signature constant capacity.
- **Original:** `Num32BitValues: 3`
- **Modified:** `Num32BitValues: 4`
- **Purpose:** Correct the root signature mismatch while preserving Legacy exposure softening functionality.
- **Hypothesis:** Invalid root constants may contribute to the black menu and loading screens.
- **Diff verification:** Passed. Exactly one line changed.
- **Compilation:** Passed.
- **Runtime testing:** Passed.
- **Performance impact:** Unmeasured.
- **Rollback:** Revert commit `3d5fc22`.
- **Root cause of black menu:** Legacy compositor root signature mismatch, supported by controlled A/B/A testing.

### Runtime validation
- Release compilation successful.
- Main menu, loading screens, pause menu, map and HUD restored.
- Gameplay and driving stable during initial testing.
- Relaunch verification passed.
- Controlled A/B/A comparison passed:
  - Original Legacy: black menu.
  - Fixed Legacy: fully functional UI.
  - Identical executable location, settings and cache.
- Subjective performance improvement; not benchmarked.
- RGB reflection artifacts remain unresolved.

Status: Validated.
Fix commit: 3d5fc22.

### Next steps
- Investigate RGB reflection artifacts.
- Evaluate VRAM pressure and resource residency.

## 2026-12-15 — Phone screen fix

### Changes
- Ported the daytime phone screen fix from AMER 5.2.7 Legacy.
- File: `crates/larp-shader/src/emit/by_hash/code.rs`
- Shader: `PS_DeferredTextured` (`909d7b7af414d9e0`).
- Added all three GFX10 patch spans (42 insertions).
- Retained original GPL-3.0-or-later attribution to
  cicicitroen/pascal-gtx10 and DanShag/deVIant (e55e9739).

### Validation
- Cargo check and release build passed.
- Shader tests: 207 passed, 0 failed, 4 ignored.
- Phone screen working under direct sunlight.
- No obvious lighting or performance regression.
- Nighttime behavior not independently tested.
- No manual shader cache deletion required.

### Upstream comparison
- AMER 5.2.7 contains the same compositor correction as PR #24.
- Comparable FPS between 5.2.7 and AMER-DEV.
- DEV showed better lows in captured screenshots.
- 5.2.7 showed improved RGB artifact stability during testing.
- Rare radio stutters occur in both builds.

### Rollback
- `AMER-DEV/larp-legacy-pre-phone.exe`

### Next priorities
1. RGB artifact stability.
2. Indirect lighting and interiors.
3. VRAM and performance optimization.
4. Extended gameplay and FG validation.