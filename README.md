# Whack Attack!

A camera-controlled arcade game where your hands become the controls. Sweep through incoming ninjas, avoid dynamite, and survive increasingly busy waves.

**Whack Attack is now live on the App Store!** The published iOS game launched in November 2026 with on-device hand tracking, optional touch controls, ten story chapters, endless mode, local two-player gameplay, leaderboards and cosmetics.

**[Download on the App Store](https://apps.apple.com/gb/app/whack-attack/id6825754515)** | [Official website](https://playwhackattack.netlify.app)

This repository is a historical snapshot of the early Unity test port, not the source code or documentation of the current released game. The sections below describe that prototype as it stood during development.

![Moonlit dojo environment](Assets/WhackAttack/Art/Maps/rooftop.png)

*One of the included environment images; this is background artwork, not a screenshot of the Unity build.*

## Historical prototype build

This repository contains the first Unity test port. The gameplay and native tracking integrations are implemented in source, but Unity compilation and physical-device testing are still pending. The menus and character models are simpler than those in the browser prototype.

### Gameplay

- All-edge survival, rooftop encounters, a 60-second rush, and practice mode.
- One-hit defeats, escalating waves, three survival lives, and dynamite hazards.
- Hand aura or extended wrist daggers with swept collision detection.
- Six environments: a moonlit dojo, London, desert, snow, Chinatown, and a pirate ship.
- Difficulty selection, pause/restart, local high scores, combos, and saved points.
- Mouse and touch controls for testing without camera tracking.

### Tracking

Android uses MediaPipe Hand Landmarker; iOS uses Apple Vision. Both integrations estimate the palm centre and feed a shared C# gameplay layer. Smoothing, stale-frame rejection, and tracking-loss handling help prevent unintended hits.

The current camera path uses Unity `WebCamTexture` and native inference workers. Device testing will determine latency, reliability, and where further optimisation is needed. Desktop webcam preview is available; desktop hand detection is not implemented.

## Run locally

1. Download or clone the project and add its root folder in Unity Hub.
2. Open it with Unity 6 and allow the initial import to finish.
3. The setup script creates the game scene, prefabs, materials, and build settings on first import.
4. Press **Play**, then choose **Mouse / touch**. Hold the left mouse button and sweep across enemies.

If the scene does not open automatically, choose **Whack Attack > Open Game Scene**.

For Android, install Unity's Android Build Support module with SDK/NDK Tools and OpenJDK, connect a phone with USB debugging enabled, then use **Build And Run**. The hand model is bundled; the first Android build downloads the native library dependencies.

iPhone installation requires an Xcode build and signing on macOS after Unity export.

See [START-HERE.md](START-HERE.md) for the full setup guide and troubleshooting.

## Project structure

| Location | Purpose |
| --- | --- |
| `Assets/WhackAttack/Scripts` | Game rules, UI, combat, camera processing, and model generation |
| `Assets/WhackAttack/Art/Maps` | Environment artwork |
| `Assets/WhackAttack/Editor` | Automatic scene setup, build hooks, and combat checks |
| `Assets/Plugins/Android` | Java bridge to MediaPipe |
| `Assets/Plugins/iOS` | Objective-C++ bridge to Apple Vision |
| `Assets/StreamingAssets` | Bundled hand-tracking model and license |

The scene, editable prefabs, and tuning assets are generated during the first Unity import. Subsequent imports preserve them. This version uses Unity's built-in renderer.

## Original prototype milestones

- Complete the first Unity import and Android device build.
- Validate camera orientation, hand association, tracking loss, and sustained performance.
- Compare movement-to-screen latency with the browser prototype.
- Bring the native character animation and menus closer to the browser version.
- Test the iOS build on a physical iPhone.

Cosmetics, a spendable-points shop, and store release preparation remain future work. Browser changes require corresponding Unity implementation; there is no automatic JavaScript-to-C# export.

## Validation and dependencies

Source syntax, image integrity, and archive checks have been completed. These do not substitute for a successful Unity build or real-device testing. See [VALIDATION.md](VALIDATION.md) for the exact status.

Third-party libraries and model attribution are documented in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Project by [David Bowl](https://github.com/DavidBowl999).
