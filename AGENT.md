# Repository Instructions

This repository stores the Black Myth Wukong LiveSplit auto splitter and its
comment-free runtime distribution.

## Runtime contract

- Editable ASL and settings XML live under `Source/Runtime`.
- Repository `Components`, release archives, and the local LiveSplit
  `Components` directory are generated or synchronized outputs and must
  contain no comments.
- `Components/uhara10-BMW` is the required binary runtime dependency.
- The repository root must not contain ASL/XML mirrors. Release output must
  not include legacy `asl-help`; the BMW runtime depends only on
  `uhara10-BMW`.
- Do not edit generated runtime ASL or XML under `Components`; regenerate
  them from `Source/Runtime`.
- Preserve user-selected `State="true"` / `State="false"` values in
  `BMWukong.Settings.xml` unless the requested change explicitly covers them.
- Invoke delegates and collection methods stored on `vars` directly; do not
  add explicit delegate or collection type wrappers around the call. Use
  `vars.Log(...)`, `vars.IsSettingEnabled(...)`, and
  `vars.PendingSplits.Enqueue(...)`, not `((Action<string>)vars.Log)(...)`,
  `((Func<...>)vars.X)(...)`, or
  `((Queue<string>)vars.PendingSplits).Enqueue(...)`. Keep explicit delegate
  types when assigning an implementation to `vars`, such as
  `vars.Log = (Action<string>)(...)`.
- Keep structural source checks in `Source/test_wukong_runtime.ps1` aligned
  with the direct-call form.

## Source map

- `Source/Runtime/BlackMythWukong.asl`: editable UGuid actor/hook-based auto
  splitter source.
- `Source/Runtime/BMWukong.Settings.xml`: editable Simplified Chinese Boss
  split settings.
- `Source/Runtime/BMWukong.Settings.en.xml`: editable English Boss split
  settings.
- `Source/build_wukong_runtime.ps1`: comment stripping, generation, and
  LiveSplit synchronization.
- `Source/test_wukong_runtime.ps1`: comment/XML checks, bilingual LSS
  consistency checks, and LiveSplit ASL parse verification.
- `lss/黑猴-主线-分章节.lss`: Chinese 42-segment main-Boss chapter split file.
- `lss/Black Myth Wukong - Main Bosses - By Chapter.lss`: English counterpart;
  only the category and segment labels may differ from the Chinese file.
- `Source/comment_tools.ps1`: shared comment removal and verification helpers.
- `Source/AslParseProbe.cs`: loads LiveSplit's ASL parser for tests.
- `Components/*.asl` and `Components/*.xml`: generated runtime files. Do not
  edit them directly.
- `Components/uhara10-BMW`: required binary runtime dependency. Do not ship
  `asl-help` with this splitter.
- Repository root: must not contain `BlackMythWukong.asl`,
  `BMWukong.Settings.xml`, or `BMWukong.Settings.en.xml` mirrors.
- `TECHNICAL_NOTES.md`: maintenance notes for the UGuid, montage, slow-motion,
  Despawn, and Dual signal model.

## Runtime synchronization

Run from the repository root after editing `Source/Runtime`:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass `
  -File .\Source\build_wukong_runtime.ps1 -SyncLiveSplit
```

The command regenerates comment-free files in `Components`, removes the
obsolete root ASL/XML mirrors and `Components/asl-help`, then synchronizes
`BlackMythWukong.asl`, both settings XML files, and `uhara10-BMW` to
`D:\soft\e-game\LiveSplit_1.8.37\Components`.

Before overwriting a local runtime file, the script compares SHA-256 and
`LastWriteTime`. For generated ASL/XML, compare `Components/<file>` with the
local LiveSplit copy, not `Source/Runtime/<file>`; source and generated runtime
intentionally differ in comments and formatting. A newer differing local file
must be inspected and merged back into `Source/Runtime` first. After copying,
SHA-256 equality is verified.

- LiveSplit automatically reloads the ASL when the file changes. A full
  LiveSplit exit/restart is never required for ASL changes, including when
  adding or removing `vars` fields or delegates.
- Keep validated action diagnostics out of production. The action-change log
  should stay minimal (`uid`, `action`, `deathAction`); do not restore periodic
  Montage-state, AnimInstance, array-header, or item-pointer logging.

## Verification

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass `
  -File .\Source\test_wukong_runtime.ps1
```

The test must report `WUKONG_LSS_TEST_OK`, `ASL_PARSE_OK`, and `WUKONG_RUNTIME_TEST_OK`. Release archives include both `Components` and the two `lss` split files.

## Release guidance

- Keep `dist` limited to the current release staging directory, archive,
  standalone split files, current release notes, and `SHA256SUMS.txt`.
- GitHub sanitizes CJK Release asset filenames (for example to `-.-.lss`).
  Use a stable ASCII asset `name` plus a Chinese `label`, and document the
  actual download filename in release notes and checksums.
- Before publishing, synchronize both settings XML files and both LSS files,
  regenerate runtime components, run all three runtime tests, verify package
  hashes, and replace the existing release assets when updating a release.

## Behavior notes

- The splitter observes all `UGuid___*` actors for appearance/despawn logs but
  performs split logic only for configured Boss settings through `uhara10-BMW`.
- Some Boss actors use runtime names such as
  `GUID-TAMER_hfm_hou_01a_C_1@_1` instead of `UGuid___*`. These use direct
  `Montage_TAMER_*`, `Slow_TAMER_*`, or `Despawn_TAMER_*` settings;
  appearance logs include both the resolved Tamer key
  and the raw object name. `Action_TAMER_*@pattern` also counts as a tracked
  Tamer setting. Action patterns support exact, `foo*`, `*foo`, and `*foo*`.
- Detailed live lookup and resource-table workflow:
  [docs/TAMER_ACTOR_LOOKUP.md](docs/TAMER_ACTOR_LOOKUP.md).
- Action Montage detection reads `AnimInstance+0x88`, `+0x128`, and `+0x138`,
  tries both `item+0` and `item+0x18` pointer layouts, and accepts only objects
  whose class name contains `AnimMontage`.
- Split signals are death montage and global boss-kill slow motion.
  Boss-kill slow motion requires `0.001 < timeDilation < 0.16`; this excludes
  perfect dodge, See-Through, and Thrust attacks. It is ignored when more than
  one enabled Boss Actor is present.
- `Montage_UGuid.*` only accepts death-montage. `Slow_UGuid.*` only accepts
  single-Boss kill slow motion. `Despawn_UGuid.*` only splits when the Actor
  disappears, for bosses whose health bar hides mid-fight before the real kill.
- `Seq_<sequenceName>` splits on the `LevelSequencePlayer.Play` callback
  when the runtime sequence name matches the setting id exactly.
- `Dual_UGuid.A+UGuid.B` requires death-montage edges from both Actors before
  queueing. Dual settings ignore slow-motion signals; the list is parsed once
  during init. Actor `bHidden` is not observed for split logic.
- Each chapter wraps Main Bosses, All Yaoguai Kings, and Yaoguai Chiefs. The
  user-maintained Main Boss list is preserved; remaining entries follow the
  ArtBook CardDesc `UnitType` classification (`0` = king, `2` = chief).
  GUID-TAMER actors use direct `Montage_TAMER_*` / `Slow_TAMER_*` /
  `Despawn_TAMER_*` setting ids. There is no runtime
  Boss alias table; the setting id itself is the Actor-to-config mapping.
- All Boss settings default to `State="true"`. Production logging includes all
  UGuid appearance/despawn edges plus loading/cutscene transitions, queued and
  actual splits, and exceptions. `LogEnabled` defaults to false; when enabled,
  each `vars.Log` line is also appended to
  `LiveSplit/Logs/BlackMythWukong.log`.
- `AutoSplitEnabled` is the master automatic-split switch and defaults to true.
- `RemoveCutscenes` defaults to true. Cutscene state is captured through uHara
  `UnrealEngine/Events` hooks on `LevelSequencePlayer`. Bink participates in
  `isLoading` only when its object name is exactly `BinkMoviePlayer_Chapter`; all
  other Bink events are diagnostic logs only. The coarse `PlayLevelSequence`
  notification is intentionally absent because it cannot reliably drive the end
  of loading state. Do not use CameraManager view-target classes or periodic
  GUObjectArray scans as the loading decision.
- Settings resolve by full culture, then base language, then the Simplified
  Chinese default.
- Keep logs under the local LiveSplit `Logs` directory out of this repository.

## Change rules

- Make behavior changes only in `Source/Runtime`, then regenerate.
- Do not commit game binaries, save files, logs, crash dumps, release archives,
  or machine-specific generated output.
- Do not commit or push unless the user explicitly asks.

## Loading removal (2026-11-14)

The production model is:

```csharp
isLoading = WorldPending
         || NativeLoadingPending
         || (RemoveCutscenes && CutscenePending);
```

`isLoading` only pauses LiveSplit Game Time. A Real Time timer keeps advancing by design.

### Native loading state

Fast travel and title-to-game loading cannot be identified reliably from the world
name alone. `GWorld` may still point at the old gameplay world during the
loading window.

The verified native path is:

```text
GetCurLoadingScreenState UFunction
  -> native accessor
  -> module static slot
  -> root pointer + 0x240
  -> EGSLoadingScreenState byte
```

Current enum values:

```text
0 = Idle
1 = SlateThreadUpdating
2 = GameThreadWaitingMovieFinish
3 = MainThreadUpdating
```

Therefore `NativeLoadingPending` is simply `state != 0`.

The current build resolves the static slot with this unique AOB:

```text
48 8B 05 ?? ?? ?? ?? C3 CC CC CC CC CC CC CC CC 48 89 5C 24 08 48 89 74 24 10 57 48 83 EC 20 48 8B 81 E8 00 00 00
```

`ScanRel` uses offset `3`. In the tested build the slot resolved to
`0x15D1763A0` (module RVA `0x1D1763A0`); the AOB is the production anchor.

Expected diagnostic transitions:

```text
isLoading=True world=old_world native=True cutscene=False
isLoading=False world=new_world native=False cutscene=False
```

Important failures from earlier attempts:

- `BGWGameInstance.OpenLoadingScreen` / `CloseLoadingScreen` were not reliable
  loading events. uHara class filters match exact runtime class names, and the
  actual subclass is `BGW_GameInstance_B1`.
- Do not copy PBZ's `GEngine + 0x12E0 + 0x7A2`; BMW uses its own accessor and
  field.
- Do not use `GWorld == None` as the primary fast-travel signal.
- Treat `WXLogin_P` and `SetConfig_P` as non-gameplay worlds. After a game restart their native loading can be zero while the login/setup flow is still active; without both worlds in `WorldPending`, Game Time leaks for several seconds.
- `onStart` unconditionally pauses Game Time like PBZ; the next `isLoading` evaluation restores it. This prevents the first-tick leak when starting from a menu.
- Auto-start from the menu by arming when the world starts with `Startup`.
  When the current world reaches `MGD_PersistentLevel`, return true even
  if native loading is still active; Game Time remains paused until loading ends.

### Cutscene / Bink state

Reference implementations:

- `D:\code\b1-mod\mods\TeleportRecall\CutsceneSpeed.cs`
- `D:\code\b1-mod\mods\TeleportRecall\BinkMediaSpeed.cs`
- The installed `PhantomBladeZero.asl` uses its own `uhara10-PBZ`
  `UnrealEngine/Events`; BMW uses the separately named `uhara10-BMW` copy.

Runtime hooks:

- Create `vars.Events = vars.Uhara.CreateTool("UnrealEngine", "Events")`.
- Register `*LevelSequencePlayer*` `Play`, `Stop`, and `SetDisableCameraCuts`
  hooks. `SetDisableCameraCuts` indicates camera/control handoff and can end a
  cutscene earlier than the eventual `Stop` call.
- Do not register the coarse `PlayLevelSequence*` notification hook. It can set
  state without a reliable matching terminal signal.
- Register `BinkMediaPlayer` `Play` and `Stop` hooks. Only
  `BinkMoviePlayer_Chapter` sets `ActiveBinkPlayer` and participates in
  `CutscenePending`; all other Bink events remain diagnostic-only.
- Do not use `CalliopeLevelSequenceActor` or `BGULevelSequenceActor` instance
  fallbacks. They depend on initialization-time discovery and a fixed `+0x2B8`
  player offset; the Play/Stop/status and camera-cuts hooks are the supported
  source of truth.
- Read the sequence name from:
  `LevelSequencePlayer + 0x290 -> LevelSequence`, then `LevelSequence + 0x18`.
- Read playback state from `LevelSequencePlayer + 0x288`.
- Identify chapter-end Bink by the exact object name `BinkMoviePlayer_Chapter`;
  do not read the Bink URL.
- `CutscenePending` is cleared when both the active SequencePlayer and the
  chapter-end BinkPlayer are inactive.
- Ignore a matching `SetDisableCameraCuts` within 200 ms of Sequence Play to avoid
  the setup call. Later matching camera-cuts events are treated as control return.
- Ignore a chapter-end Bink Stop within 200 ms of Play; the final Stop ends the
  Bink state.
- Do not use generic `CineCameraActor`, CameraManager targets,
  `BGUChapterCameraActor`, periodic `GUObjectArray` scans, or fixed 5-second
  holds as loading signals.

Observed chapter-end pattern:

```text
bink play: player=0x... name=BinkMoviePlayer_Chapter
bink stop: player=0x... match=True elapsedMs=1 earlyStop=True
bink stop: player=0x... match=True elapsedMs=18799 earlyStop=False
```

The first Stop is ignored; the second Stop ends the chapter-end Bink state.
Non-chapter Bink events do not change `CutscenePending` or `isLoading`.

### Validation matrix

1. Title -> Continue.
2. Normal fast travel and combat teleport.
3. Map-to-map loading.
4. Boss intro and post-boss CG.
5. Bink-only CG.
6. Pause page, inventory, and ordinary gameplay LevelSequence.
7. Death reload.
8. Fresh process launch and AOB re-resolution.
