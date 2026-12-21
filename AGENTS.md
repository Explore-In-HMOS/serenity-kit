# Serenity - Rain & Relaxation Sounds

HarmonyOS smart watch player for ambient sounds: a Lottie splash (5 seconds), a grid of 20 sounds, and a player page with play and pause, previous and next, stop and a 5, 10 or 15 minute sleep timer. Audio is streamed with `AVPlayer`. The sound URLs are empty in the repo. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `PageMap` builder (no route map) |
| SDK | HarmonyOS 5.0.1(13), target and compatible (`build-profile.json5`); `modelVersion` 5.1.1 |
| Kits | Media Kit through `@ohos.multimedia.media` (`AVPlayer`), Audio Kit, AVSession Kit, Ability Kit, Basic Services Kit |
| OHPM packages | `@ohos/lottie` ^2.0.20 (`entry/oh-package.json5`) |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.KEEP_BACKGROUND_RUNNING`; background mode `audioPlayback` on `EntryAbility` |
| Bundle | `com.hmosdemos.wearable.serenity_kit` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/SplashPage.ets` | Entry page: animation, root `Navigation`, `PageMap` |
| `entry/src/main/ets/pages/Index.ets` | Sound grid |
| `entry/src/main/ets/pages/DetailPage.ets` | Player controls and timer |
| `entry/src/main/ets/model/SoundModel.ets` | `SOUNDS` list with the `url` fields, `PlayerState` |
| `entry/src/main/ets/service/AudioPlayerService.ets` | Singleton `audioService`: player state machine, AVSession, timer |
| `entry/src/main/ets/service/AVSessionManager.ets` | Older AVSession wrapper; not used |
| `entry/src/main/ets/animation/LottieAnimation.ets` | Canvas wrapper for Lottie |
| `entry/src/main/resources/rawfile/meditate.json` | Splash animation |

## Before it runs

- Every `url` in `SOUNDS` (`model/SoundModel.ets`) is an empty string: set a direct audio URL for each sound, or nothing plays.
- The watch needs internet access, because the sounds are streamed.
- `audioService.setContext()` is never called, so `initAVSession` stops with "Context not set" and there are no system media controls. Call it with the ability context first, for example in `EntryAbility`.
- No continuous task is started (`backgroundTaskManager.startBackgroundRunning` is missing). Add it before you rely on playback in the background.

## How the player works

- `play()` brings the player to `idle` (stop, reset), sets `url`, waits for `initialized`, sets `audioRendererInfo`, prepares, waits for `prepared`, then plays. Keep this order.
- `waitForState` polls every 50 ms and rejects on timeout.
- Sounds loop: `endOfStream` seeks to 0 and plays again while `shouldLoop` is true.
- `resume()` works only from `paused`. After the sleep timer calls `stop()`, the play button does nothing until a sound is chosen again.
- There is one state callback; each page replaces the previous one with `setCallback`.
- Leaving the player page does not stop the sound; `release()` exists but is never called.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Control audio only through `audioService`; do not create a second `AVPlayer`.
- `entry/src/test/`, `entry/src/ohosTest/` hold only the DevEco template tests. They import `@ohos/hypium`, which no `oh-package.json5` declares: add it to `devDependencies` before running tests.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
