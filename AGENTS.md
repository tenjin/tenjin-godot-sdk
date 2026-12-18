# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot and others) working in this repository.

Godot 4.3+ addon that wraps the native Tenjin Android and iOS SDKs and exposes them to GDScript as the
`Tenjin` autoload. It's a source repo: CI builds every native binary, and each GitHub release ships
`tenjin-godot-sdk-<version>.zip` (just `addons/tenjin` plus `LICENSE`), which is what game developers install and
what the Godot Asset Library listing downloads. User docs are `README.md` and `SUBSCRIPTIONS_TRACKING.md`;
internals and long procedures are in `CONTRIBUTING.md`.

## Commands

```bash
./scripts/build-android.sh          # JDK 17 + Android SDK; runs ./gradlew :plugin:buildAddon in android/
./scripts/build-ios.sh              # macOS, Xcode, scons (pipx install scons); iOS xcframeworks + macOS stub
./scripts/build-stub.sh linux       # no-op desktop stub: macos | linux | windows
./scripts/update-ios-sdk.sh         # re-download TenjinSDK.xcframework (pinned version + SHA-256)
./scripts/update-ios-sdk.sh <path>  # use a local TenjinSDK.xcframework (deletes the current bin/ios copy first)

# Headless smoke test, as CI's `sample` job runs it (needs at least the stub for your desktop in bin/)
godot --headless --path sample --import
godot --headless --path sample --quit-after 120   # must print no SCRIPT ERROR, ERROR or "No GDExtension library found"

shellcheck scripts/*.sh             # not in CI, but the scripts are currently clean
```

All outputs land in `addons/tenjin/bin/`. Device export commands (Android APK, iOS Xcode project) are in the
`export-android` / `export-ios` jobs of `.github/workflows/ci.yml`; they need editor settings and export templates
that CI sets up.

## Where things live

- `addons/tenjin/` is the shipped addon and the only source of truth for it. `sample/addons/tenjin` is a symlink to
  it: edit the addon, never a copy.
- `addons/tenjin/bin/` is gitignored and fully generated (scripts locally, `ci.yml` for releases). Never commit
  binaries. `ios/godot-cpp/` and `ios/build/` are also generated.
- `addons/tenjin/tenjin.gd` is the public API. `TenjinGodotPlugin.kt` and `ios/src/tenjin_ios.{h,mm}` are private
  bridges whose only caller is `tenjin.gd`.
- `ios/` builds both the real iOS bridge and the desktop stubs (`ios/SConstruct`, `TENJIN_STUB` define).
- `.github/assetlib/` holds the Asset Library listing icon and the manual listing-update procedure.
- Values that must change together:
  - Native singleton name `TenjinSDK`: `NATIVE_SINGLETON` in `tenjin.gd`, `getPluginName()` and the
    `org.godotengine.plugin.v2.TenjinSDK` meta-data in `android/plugin/src/main/AndroidManifest.xml`,
    `register_singleton` in `ios/src/register_types.cpp`.
  - Android SDK version: `tenjinAndroidSdkVersion` in `android/plugin/build.gradle.kts` and
    `TENJIN_ANDROID_DEPENDENCY` in `addons/tenjin/tenjin_export_plugin.gd`, plus the versions at the top of
    `README.md`.
  - iOS SDK version: `TENJIN_IOS_SDK_VERSION` and `TENJIN_IOS_SDK_SHA256` in `scripts/update-ios-sdk.sh`, plus
    `README.md`.
  - Minimum Godot: `GODOT_CPP_BRANCH` (`ci.yml`, `build-ios.sh`, `build-stub.sh`), `compatibility_minimum` in
    `addons/tenjin/tenjin.gdextension`, `godotVersion` in `android/plugin/build.gradle.kts`, and the oldest CI matrix entry.

## Architecture

- Call path: `Tenjin.event_with_name("x")` → `_call("eventWithName", [...])` → `_native.callv(...)` on
  `Engine.get_singleton("TenjinSDK")` → Android `TenjinGodotPlugin.eventWithName` (`@UsedByGodot`) or iOS
  `TenjinIOS::eventWithName` (`ClassDB::bind_method`). Diagram and details: `CONTRIBUTING.md`.
- No singleton (editor, desktop stubs, CI smoke test): `_native` is null, `_call` returns its `default` argument,
  and game code needs no platform checks. `is_available()` reports which case applies.
- Android: Godot v2 Android plugin AAR (`GodotPlugin`). Godot and the Tenjin SDK are `compileOnly`; at export
  `tenjin_export_plugin.gd` adds the AAR, `com.tenjin:android-sdk`, and the Google Play services ads-identifier and
  appset dependencies (the Tenjin SDK doesn't bring those in). Gradle build must be on in the export preset.
  `consumer-rules.pro` keeps the plugin class, so new `@UsedByGodot` methods survive R8.
- iOS: GDExtension built against godot-cpp as a static library per slice. `SConstruct` merges godot-cpp into it
  with `libtool`, because nothing else links godot-cpp into the game. The export plugin embeds the dynamic
  `TenjinSDK.xcframework` and adds `NSUserTrackingUsageDescription` and `SKAdNetworkItems` to Info.plist, controlled
  by the `tenjin/ios/*` project settings it registers.
- `tenjin.gdextension` sets `android_aar_plugin = true` so the extension stays out of Android exports; the iOS
  bridge is the only real library in it, the desktop entries are stubs that register nothing.
- Editor plugin (`tenjin_editor_plugin.gd`) adds the `Tenjin` autoload on enable and the export plugin + project
  settings in `_enter_tree`. The sample also declares the autoload directly in `sample/project.godot`.
- Threading: native callbacks arrive on SDK threads. Android calls `emitSignal` from those threads; iOS wraps every
  emit in `call_deferred("emit_signal", ...)`; `tenjin.gd` `_init` connects every native signal with
  `CONNECT_DEFERRED`. Game-facing signals therefore always fire on the main thread; keep that pattern.
- Payloads: native signals and dictionary-returning methods carry JSON strings, parsed by
  `_parse_json_dictionary` into a Dictionary (bad JSON yields `{}`). Exceptions: `attribution_info_failed` (plain
  error string) and `tracking_authorization_received` (int, iOS only).
- Init lifecycle (also in README "Usage"): `initialize` → settings/consent → `register_deep_link_handler` → ATT on
  iOS → `connect_sdk`, and `connect_sdk` again on every resume. Android `initialize` needs the Godot activity and
  every other Android method is a no-op (or reports "not initialized") until `instance` is set. `initialize` also
  reports the plugin version to the native SDK (`BuildConfig.PLUGIN_VERSION` / `TENJIN_GODOT_PLUGIN_VERSION`).
- Platform asymmetries, all documented in `tenjin.gd` doc comments: Android `attribution_info_failed` only fires
  when not initialized; Android deep links are one-shot per `register_deep_link_handler()` call and add
  `clicked_tenjin_link` / `is_first_session`; `request_tracking_authorization()` emits `AUTHORIZED` immediately off
  iOS.

## Adding or changing a public API method

Native names must be the identical camelCase string on both platforms; argument lists may differ (e.g. `subscription`),
and `tenjin.gd` then branches per platform. Ordered checklist (also in
`CONTRIBUTING.md`):

1. `android/plugin/src/main/java/com/tenjin/godot/TenjinGodotPlugin.kt`: `@UsedByGodot fun myMethod(...)` calling
   `instance?.…`. Only Godot-compatible types (`String`, `Int`/`Long`, `Double`, `Boolean`, `Array<String>`,
   `Dictionary`); pass anything structured as a JSON string. Return a safe default (`""`, `"{}"`) when `instance`
   is null.
2. `ios/src/tenjin_ios.h`: declare it in the matching section.
3. `ios/src/tenjin_ios.mm`: implement it (use the `to_ns` / `from_ns` / `json_from_dictionary` helpers) and add
   `ClassDB::bind_method(D_METHOD("myMethod", "arg"...), &TenjinIOS::myMethod)` in `_bind_methods`. If it needs a
   new SDK category header (as the ILRD networks do), `#import` it at the top. Check selectors in the downloaded framework's
   `Headers/` (`addons/tenjin/bin/ios/...`); some are instance methods on `[TenjinSDK sharedInstance]`.
4. `addons/tenjin/tenjin.gd`: snake_case wrapper calling `_call("myMethod", [args], default)`, a `##` doc comment,
   and an `_is_android` / `_is_ios` guard (plus "Android only." / "iOS only." in the doc) if only one SDK has it.
   Map GDScript enums to strings as `_APP_STORE_NAMES` does.
5. New callback: same signal name on both sides (Kotlin `SIGNAL_*` constant + `getPluginSignals()` + `emitSignal`;
   iOS `ADD_SIGNAL` + `call_deferred("emit_signal", ...)`), a typed signal in `tenjin.gd`, connected in `_init`
   with `CONNECT_DEFERRED` (guarded by platform if only one side declares it), re-emitted from an
   `_on_native_*` handler.
6. New ad network for impression revenue: a `when` branch in Kotlin `eventAdImpression`, an `else if` branch plus
   header import in `tenjin_ios.mm`, and an `event_ad_impression_<network>` wrapper in `tenjin.gd`.
7. `sample/main.gd`: add an entry to the `actions` dictionary if it's useful to tap on a device.
8. `README.md` (and `SUBSCRIPTIONS_TRACKING.md` for subscription APIs) if users need to know about it.
9. Rebuild both platforms and run the headless smoke test; verify behaviour on a device.

## Conventions

- No formatter or linter is configured (no `.editorconfig`, gdlint or ktlint); match the surrounding code.
- GDScript: tabs, static typing everywhere (`:=`, typed params, `-> void`), `##` doc comments with Godot BBCode
  (`[method ...]`, `[signal ...]`, `[code]`), private members prefixed `_`.
- Kotlin: `kotlin.code.style=official`, four-space indent, log tag `TenjinGodot`. Catch `JSONException` and log
  with `Log.w`; never throw into Godot.
- Objective-C++: tabs (Godot style), ARC, helpers in an anonymous namespace, warnings via
  `UtilityFunctions::push_warning`. Native files start with `// Copyright (c) Tenjin. All Rights Reserved.`
- Naming: GDScript methods snake_case, native methods camelCase, signals snake_case everywhere.
- `tenjin.gd`, `TenjinGodotPlugin.kt` and `tenjin_ios.h/.mm` keep the same section order (Lifecycle, Privacy,
  Settings, Events & revenue, SKAdNetwork, ILRD, User, Async); one side may skip a section it lacks.
- Shell scripts: `#!/usr/bin/env bash`, `set -euo pipefail`, resolve `ROOT` from the script path.

## Gotchas

- **Name mismatches don't fail early.** A typo in a `_call` name, a missing `bind_method`, or a missing
  `@UsedByGodot` is invisible in the editor and CI (no singleton there); on a device Godot only logs a `callv`
  error and returns null.
- **Don't name a method `connect`.** It collides with `Object.connect`; the SDK's connect is `connectSdk` /
  `connect_sdk`.
- **godot-cpp stays on the 4.3 branch.** It keeps one binary working on every Godot 4.3+. Raising it means raising
  `compatibility_minimum` in `tenjin.gdextension`. The scripts clone `ios/godot-cpp` only if it's missing, so
  delete it after changing `GODOT_CPP_BRANCH`.
- **`build-ios.sh` downloads `TenjinSDK.xcframework` only if it's missing.** After bumping the iOS SDK, run
  `./scripts/update-ios-sdk.sh` yourself or you'll keep building against the old framework (CONTRIBUTING's "then run
  `build-ios.sh`" is not enough). CI starts clean.
- **The desktop libraries are no-op stubs** (`TENJIN_STUB`). They exist so editors and desktop exports can load
  the extension without "No GDExtension library found". They register no singleton. Other platforms (ARM desktop,
  Web) have no stub and log that error; that's a known limitation in README.
- **Three `USER ERROR` lines at Android startup are expected** (README "Known limitations"): the gdextension is
  excluded from Android exports but still listed in the project's extension list.
- **Keep `_export_file` skipping `bin/`** in `tenjin_export_plugin.gd`. Without it the iOS framework's `.abi.json`
  files get packed into every export; `export-android` in CI fails if `addons/tenjin/bin/` shows up in the APK.
- **`SKADNETWORK_IDS` mirrors the public tenjin-ios-sdk README.** Update it only from there.
- **Sample key stays a placeholder.** `SDK_KEY` in `sample/main.gd` is `"YOUR_SDK_KEY"`; put a real key in only
  locally and never commit it.
- **Don't commit CI-only preset tweaks.** `export-ios` appends `export_project_only` and a dummy team ID to
  `sample/export_presets.cfg` at runtime.

## Testing and verification

- There are no unit tests. Before a PR: build what you touched (`build-android.sh`, `build-ios.sh`, or a stub)
  and run the headless smoke test above.
- CI (`ci.yml`, every PR) builds the Android AARs, the iOS xcframeworks + macOS stub, and the Linux/Windows stubs;
  assembles the `tenjin-godot-sdk` artifact; runs the sample headless on Godot 4.3 and a recent 4.x (matrix in
  `ci.yml`), failing on `SCRIPT ERROR`, `^ERROR` or "No GDExtension library found"; exports an Android APK and
  checks the Tenjin, bridge and Play services classes are in it and the addon's binaries aren't; exports the iOS
  Xcode project and links it for the simulator, unsigned.
- The CI smoke test only exercises the no-op stub path. Native behaviour (events reaching Tenjin, callbacks, ATT,
  deep links) can only be checked by exporting the sample to a real device with a real SDK key; see README
  "Testing your integration" for the dashboard and log tags.

## Releases and versioning

- release-please (`release-please.yml`, `release-type: simple`) runs on every push to `main` and maintains a
  release PR. Tags are the bare version (`1.2.3`, no `v`).
- Version lines bumped by release-please via `x-release-please-version` markers (the `extra-files` list in
  `release-please-config.json`): `addons/tenjin/plugin.cfg` (start/end block), `addons/tenjin/tenjin.gd`
  (`VERSION`), `android/plugin/build.gradle.kts` (`pluginVersion` → `BuildConfig.PLUGIN_VERSION`), `ios/SConstruct`
  (`PLUGIN_VERSION` → `TENJIN_GODOT_PLUGIN_VERSION`). Don't edit them by hand, and keep the markers when touching
  those lines. `CHANGELOG.md` and `.release-please-manifest.json` are also release-please's.
- `release-please-config.json` still has `"release-as": "1.0.0"` from the first release, which is already tagged. Remove
  it in its own `chore:` PR before the next release, or no automatic bump happens.
- Merging the release PR tags and creates the GitHub release, then calls `ci.yml` (`workflow_call`) to build from
  source and uploads `tenjin-godot-sdk-<version>.zip`. Releases never contain locally built binaries.
- The release PR is opened with the default `GITHUB_TOKEN`, so GitHub runs no PR checks on it; the build runs after
  merge.
- The Asset Library listing uses the Custom download provider pointing at the release zip and is updated by hand
  after each release: `.github/assetlib/README.md`. Only that zip is distributed, so root files like this one never
  reach users.
- Native SDK bumps are ordinary `feat:`/`fix:` PRs touching the files listed under "Values that must change
  together"; see `CONTRIBUTING.md` "Bumping the native SDKs".

## Commits and pull requests

- Conventional Commits with an imperative, lower-case summary: `feat:`, `fix:`, `docs:`, `chore:`, `ci:`, `build:`,
  `refactor:`, `test:`. PRs are squash-merged, so the PR title becomes the commit and the CHANGELOG entry.
- Bumps: `fix:` → patch, `feat:` → minor, `!` or `BREAKING CHANGE` → major; `chore:`, `docs:`, `ci:` and the like
  don't cut a release.
- No commitlint or git hooks are configured; the title convention is enforced by review.
- Fill in `.github/pull_request_template.md`. Its tracker-link field is for maintainers; external contributors can
  leave it blank. `CODEOWNERS` assigns reviewers.
- Security issues go through `SECURITY.md`, not public issues.
