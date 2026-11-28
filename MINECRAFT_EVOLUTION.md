# Minecraft Evolution

Minecraft Evolution is an Android-first, single-player project derived from Starling/Horizon. The goal is to preserve the recognizable Minecraft: Java Edition experience while developing additional gameplay systems as a separate, maintainable fork.

## Product direction

- Android first, landscape orientation, touch-first controls close to Minecraft Bedrock.
- Single-player worlds; no multiplayer or server work is in the initial scope.
- Creative mode is the first test target. Survival-specific expansion follows after the core experience is validated.
- Vanilla appearance is the baseline: original proportions, block textures, lighting, colors, models, HUD behavior and familiar animations. New visual effects must be optional and must not silently change the vanilla look.
- Device-aware graphics presets should scale quality to available hardware. Compatibility and performance must be measured on real devices; no universal device support is assumed.
- Keep vanilla world/save compatibility wherever possible. Additions should be isolated behind clear systems and settings.

## Development principles

1. Preserve the upstream game behavior unless a deliberate Evolution feature requires a documented change.
2. Work in small, reviewable commits on the `minecraft-evolution` branch. Never develop directly on upstream's `starling` branch.
3. Build and test Android arm64 first; expand ABI coverage only after the primary device path is stable.
4. Keep copyrighted Minecraft assets and game data out of the repository. The app must prepare resources from a player's own legally obtained copy or use original/licensed assets.
5. Keep authentication, package identity, signing keys and release credentials independent from Starling and Horizon. Never reuse their private credentials or application registrations.
6. Every gameplay change should include a reproducible test or a clear manual test procedure.

## Milestones

### M0 — Establish a reliable Android baseline
- Make the Evolution branch build independently in GitHub Actions.
- Produce a debug/preview APK artifact for arm64.
- Record build failures and fix only issues introduced by the fork.
- Verify installation, first launch, resource preparation and creative single-player world creation.

### M1 — Vanilla parity and mobile usability
- Audit player movement, collision, block targeting, breaking/placing, inventory, hotbar, hand/item transforms, camera and touch controls against Java/Bedrock references.
- Fix regressions before adding new systems.
- Verify world save/reload and lifecycle behavior on Android.

### M2 — Device-aware performance
- Establish repeatable FPS, frame-time, memory and thermal measurements.
- Add conservative automatic graphics presets and a manual override.
- Test on at least one lower-end and one higher-end Android device before claiming compatibility.

### M3 — Evolution gameplay systems
- Add new mechanics as independent modules with explicit settings and compatibility boundaries.
- Keep the vanilla creative experience available unchanged.
- Introduce survival expansion only after the creative baseline is stable.

## Build setup

The first CI pass targets `arm64-v8a` only, matching the primary Android phone target. Other ABIs are deferred until the first arm64 APK is installed and verified.

GitHub Actions has not reported any workflow runs for this branch yet. If this is a fork with Actions disabled by GitHub, enable Actions in the repository's **Actions** tab; the next push to `minecraft-evolution` will start the build.

## Current status

- [x] Fork created under the user's GitHub account.
- [x] Dedicated `minecraft-evolution` branch created from `starling`.
- [x] Android APK workflow configured to run on pushes to this branch.
- [ ] First Evolution-branch Android build completed and artifact inspected.

The repository owner enabled GitHub Actions on 2026-11-28. A fresh commit on this branch is being used to trigger the initial arm64 preview build.
- [ ] Baseline installed and tested on a physical Android device.
