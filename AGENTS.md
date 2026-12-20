# How To Build Podcast Player

HarmonyOS smart watch codelab with a one-screen podcast player: three episodes (two bundled rawfile MP3s and one HTTPS stream from archive.org), play/pause and skip buttons, a progress bar, album artwork and title read at runtime with `AVMetadataExtractor`, short `SoundPool` sound effects on taps, skips and episode end, and a `commonEventManager` backbone that pauses on low battery, picks a stream buffer size from the active bearer (Wi-Fi or cellular) and publishes an `EPISODE_COMPLETED` event. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | Media Kit (`AVPlayer`, `AVMetadataExtractor`, `SoundPool`), Audio Kit (interrupts, output device changes), Basic Services Kit (`commonEventManager`), Network Kit (`connection`), Image Kit, Localization Kit (`getRawFd`) |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.GET_NETWORK_INFO`, `ohos.permission.KEEP_BACKGROUND_RUNNING`; ability declares `backgroundModes: ["audioPlayback"]` |
| Bundle | `com.hmosdemos.wearable.how_to_build_podcast_player` |
| Tested on | Huawei Watch 5, DevEco Studio wearable simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Binds the context to every service, starts the common event subscriber and SoundPool, releases them in `onDestroy` |
| `entry/src/main/ets/components/MainPlayerView.ets` | Player UI and state: episode dots, artwork, header, progress, controls; stale metadata guarded by a token |
| `entry/src/main/ets/components/PlayerControls.ets`, `EpisodeHeader.ets` | Transport buttons and the title block |
| `entry/src/main/ets/model/Episode.ets` | `SAMPLE_EPISODES` (rawfile, URL, rawfile) and the stream URL |
| `entry/src/main/ets/services/AudioPlayerService.ets` | `AVPlayer` wrapper: `fdSrc` for rawfiles, `createMediaSourceWithUrl` + `setMediaSource` for URLs, load token, interrupt and device-change pauses |
| `entry/src/main/ets/services/CommonEventService.ets` | Subscribes to battery low, power connected, connectivity change; `publish()` for app events |
| `entry/src/main/ets/services/ConnectivityService.ets` | Bearer check, sets 5 s (Wi-Fi) or 15 s (cellular) preferred buffer |
| `entry/src/main/ets/services/MetadataService.ets` | Title, duration and album cover from rawfile episodes; static fallback for the stream |
| `entry/src/main/ets/services/SoundEffectService.ets` | `SoundPool` with 3 streams for `sfx_tap`, `sfx_skip`, `sfx_chime` |
| `entry/src/main/ets/constants/AppConstants.ets` | Bundle name, event name, sound file names, buffer durations |
| `entry/src/main/resources/rawfile/` | Two 24-second public domain MP3 episodes, three CC0 OGG effects, `README.md` with sources |

## Before it runs

- The second episode streams from `ia902804.us.archive.org`; the watch needs internet access, and that episode shows "Audio unavailable" when offline.
- Missing sound effect files are tolerated; missing episode MP3s are not (the player reports an error).

## How playback works

- Every `load()` takes a new token and releases the previous `AVPlayer`; listeners ignore callbacks from stale players. Keep that check when adding listeners.
- The UI reacts through direct callbacks (`onStateChange`, `onTimeUpdate`, `onEnded`, `onError`); the common event bus is only for system events and `EPISODE_COMPLETED`.
- `AppConstants.BUNDLE_NAME` must match `AppScope/app.json5` if the bundle name changes.
- No continuous task (`backgroundTaskManager`) or AVSession is started, so background playback is not actually requested despite the permission and `backgroundModes`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (SDK 6.0.0(20)); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Release `AVPlayer`, `AVMetadataExtractor` and `SoundPool` instances and unsubscribe common events; the services already do this in `onDestroy`.
- Bundled audio must be public domain or CC0; record the source in `rawfile/README.md`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
