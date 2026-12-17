# Sonus Backend Project (Sonus app se non-UI extraction)

Ye bundle aapke Sonus app me add karne ke liye hai: **poora non-UI layer + uski wiring**, bina app ke UI ke.

## Summary

| Category | Files | Size |
|---|---|---|
| lib-non-ui | 613 | 6417 KB |
| lib-ui-dependency | 35 | 756 KB |
| lib-wiring (app.dart) | 1 | 13 KB |
| rust-backend | 988 | 8715 KB |
| android-native | 267 | 1672 KB |
| third-party-plugin | 289 | 2326 KB |
| build-script | 9 | 48 KB |
| flutter-patch | 1 | 0 KB |
| project-config | 6 | 104 KB |
| asset-runtime | 1 | 153 KB |
| asset-license | 10 | 122 KB |

**Total: 2220 files.** Har file `MANIFEST.tsv` me hai.

## Structure

- `lib/` - non-UI code (613 files) + direct UI dependencies (35) + `app.dart` (wiring root), original paths par.
- `rust_backend/` - Rust backend: core, extensions, mobile, network, providers, link, cast, desktop, bindgen + vendored patched crates.
- `android/` - native Android shell: MainActivity bridge, DownloadService, SAF, native audio, history DB, Gradle.
- `third_party/` - path-pinned plugins used by `pubspec.yaml`.
- `assets/` - sirf backend/runtime assets (pinyin data + license texts).
- `scripts/`, `patches/` - build scripts + Flutter SDK patch.
- `pubspec.yaml`, `pubspec.lock`, `.fvmrc` - exact dependency versions.

## Kya chhoda gaya (UI)

- `lib/screens/`, `lib/widgets/`, `lib/theme/`, `lib/l10n/`, `lib/routes/` (jitne non-UI code import nahi karta)
- UI assets: fonts, icons, brand/readme images, shaders

### UI coupling (important)

Non-UI code seedha 35 UI files import karta hai (inhe bundle me shamil kiya hai). Unka **transitive closure 425 UI files** tak jaata hai - matlab poora layer akele compile nahi hoga; aapke app ka UI in imports ko provide karna hoga. Isliye ise apne app ke saath merge karke build karna hai, standalone nahi.

Included set ke jo imports resolve nahi hote wo sirf chhodi hui UI hain: {'screens': 11, 'theme': 40, 'widgets': 245, 'routes': 1} (dir -> import count).

## Bootstrap (`lib/main.dart`)

1. `WidgetsFlutterBinding` + activity attachment, licenses register
2. SharedPreferences, installation state, runtime profile, orientation, dynamic colors
3. `runApp` - `app.dart` provider scope + router + lifecycle observers
4. First frame ke baad: backend implementations, music player init/restore, widget service, browser playback

## Method channels (Android bridge)

`com.ishu.sonus/backend`, `/audio_output`, `/audio_route`, `/usb_pcm`, `/media3_player`, `/surface`, `/covers`, `/link`, `/link_now_playing`, `/cast`, `/discord`, `/haptics`, `/open_audio`, `/system_bars`, `/window`, `/taskbar`, `/windows_media_player`, `xyz.luan/audioplayers`

## Streaming vs download

- **Playback/streaming:** `lib/services/music_player_service.dart`, `lib/services/streaming/` (relay, resolver, playlists, ICY), `lib/services/media_kit_playback_deck.dart`, `lib/providers/music_player_provider.dart`, `lib/providers/preview_player_provider.dart`, `lib/services/link/`.
- **Download:** `lib/services/download_*.dart`, `lib/providers/download_queue_*.dart`, `android/.../DownloadService.kt`, `NativeDownload*`/`NativeFinalizer*`, `rust_backend/crates/mobile` + `crates/network`.
- **Extensions:** `lib/services/backend/*` (FFI/method-channel backend), `lib/services/platform_bridge.dart`, `lib/providers/extension_provider.dart`, `lib/controllers/extension_auth_launcher.dart`, `rust_backend/crates/extensions`, `third_party/audio_service`. Extension stream callback (`getStreamUrl`) Sonus-Extension repo me implement hai; app side isi ko invoke karna hoga.

## Integration checklist

1. `pubspec.yaml` dependencies merge karo (same version pins).
2. `lib/` ko apne project me copy karo; jo files already hain unhe apne versions se reconcile karo.
3. `android/` ke AndroidManifest permissions/services apne project me merge karo - blindly replace mat karo agar aapke app ke apne components hain.
4. `rust_backend/` ko repo root me wahi path par rakho (`android/app/build.gradle.kts` `../rust_backend` expect karta hai) aur `scripts/` + `patches/` bhi.
5. `flutter pub get`, phir `dart scripts/prepare_flutter_sdk.dart` + `dart scripts/gen_l10n.dart` (patched Flutter + localization), phir `bash scripts/build_android.sh` ya `flutter build apk`.
6. Apne UI se providers ko call karo: `extensionProvider`, `downloadQueueProvider`, `musicPlayerProvider`, `settingsProvider`, `localLibraryProvider`, `repoProvider`.
