# FullDex for the AYN Thor: real dual-screen support

Fork: `StonedModder/fulldex` (branch `thor-dual-screen`), upstream `mamesj/fulldex`.
Device: AYN Thor, Android 13 (SDK 33), arm64-v8a, wireless ADB.

## 1. What the hardware actually is (read off the device)

`dumpsys display`:

| displayId | name | resolution (landscape) | touch | flags |
|---|---|---|---|---|
| `0` | Built-in Screen | 1920 x 1080 | INTERNAL | `FLAG_ALLOWED_TO_BE_DEFAULT_DISPLAY` |
| `4` | **Screen-2** | **1240 x 1080** | **EXTERNAL** | `FLAG_PRESENTATION` |

Both run at 120 Hz. Display `4` is a presentation-capable secondary display, i.e. the
thing gba-duo targets with `DisplayManager.DISPLAY_CATEGORY_PRESENTATION` + `Presentation`.

## 2. Why the current build does not use the second screen

Three independent faults, all confirmed in source:

1. **`tools/android/allgames/java/io/github/mamesj/pokemonds/SecondScreen.java:78`**
   contains a bare `tou;` statement inside `setMode(int)`. It is not valid Java, so the
   checked-in source cannot compile. (The APK on the device is versionName `0.1.0`,
   versionCode `1`, built 2026-11-29 — it predates or bypasses this file.)
2. **The menu canvas is the main screen's buffer.** `Canvas canvas` is `Resize(outW, outH)`
   from the main window only; `menu.Draw(canvas, ...)`, the frosted backdrop and the settings
   previews all read/write that buffer. The R3/Start menu, the Settings hub and the Companion
   pages therefore have nowhere to draw on display 4.
3. **The second display only ever receives DS frames.** `renderFrame` submits a frame only for
   modes 2 (DS SPLIT), 3 (DS SWAPPED) and 4 (COMPANION). Mode 1 (EXTRA TOUCH) submits a raw
   framebuffer with no UI, and mode 0 submits nothing, leaving the display on the system's
   secondary launcher. Nothing submits menu UI.

## 3. What gba-duo does that we adopt

From `khumam/gba-duo`, `app/src/main/java/com/khumam/gbaduo/companion/`:

- `ScreenSetup` — discovers displays with `DISPLAY_CATEGORY_PRESENTATION`, caches the answer.
- `CompanionPlacement` — a **target ladder**: `Presentation(displayId)` when a presentation
  display exists that is neither the game's display nor the main one; `Activity(mainDisplayId)`
  when the game itself runs on a secondary display (a `Presentation` cannot go on the main
  display); `Overlay` on single-screen devices.
- `CompanionPresentation` — a `Presentation` whose window is `FLAG_NOT_FOCUSABLE`, so touching
  the second screen never steals controller focus from the game, with `dispatchKeyEvent`
  forwarded to the host activity.
- A `DisplayManager.DisplayListener` so the companion is re-synced on add/remove/change.

We keep FullDex's existing C++-driven design (the emulator owns the pixels, Java owns windows)
and add gba-duo's discovery, focus and re-sync semantics.

## 4. Design

### 4.1 Second screen modes

Keep the existing five, add one:

| mode | second screen shows |
|---|---|
| 0 OFF | nothing (system launcher) |
| 1 EXTRA TOUCH | DS touch screen |
| 2 DS SPLIT | DS touch screen + COMPANION toggle bar |
| 3 DS SWAPPED | DS top screen |
| 4 COMPANION | Companion window |
| 5 MENUS | **the Companion during play, and the R3/Start menu when it opens** |

`MENUS` is the mode that makes the Thor a dual-screen console: the game stays whole and
unobstructed on the top screen, the bottom screen shows the Companion as you play, and opening
the R3/Start menu takes that screen over instead of covering the game.

### 4.2 Rendering the menu on display 4

- Add `Canvas secondMenuCanvas` plus a `Menu secondMenu` mirror, sized to the second display
  (`1240 x 1080`, from `ANativeWindow` geometry reported back through JNI).
- `Menu::Draw` and the settings pages are already size-relative
  (`k = min(canvas.w/1400, canvas.h/788) * UiScale()`), so they lay out correctly at any size.
- Previews read `canvas.sharp`, `canvas.dsTop`, `canvas.dsBottom`; those are copied from the
  main canvas into the second canvas when the menu opens (they only change on open/load).
- Redraw is cached exactly as the main menu is (`menuKeep`): only on input, page change, or
  twice a second for live content. No per-frame cost.
- Submit through the existing `SecondScreenPainter` path (`secondDisplay.Submit`), which
  already blits from a worker thread into the `ANativeWindow`.

### 4.3 Input from display 4

- `Menu::Tap` takes canvas pixels and uses the geometry it last drew, so taps on display 4 are
  mapped into the second canvas's own pixel space (no scaling to the main canvas).
- Java reports second-screen touches as a separate channel rather than reusing the DS-touch
  bits (which are 256x192-only): a new static `secondScreenMenuTouch()` returning
  `down | x << 1 | y << 13` in second-display pixels.
- Controller input is unchanged: one `nav`, so R3/Start, the d-pad and A/B drive the menu
  whichever screen shows it.

### 4.4 Java side (port of gba-duo's semantics, kept in SecondScreen.java)

- Fix the `tou;` compile error.
- Replace `target()` with gba-duo's ladder; keep `failedDisplay` back-off so a display that
  throws is not retried every frame.
- `FLAG_NOT_FOCUSABLE` + immersive flags already present; keep and extend to the menu window.
- Keep the `DisplayListener`; add `onDisplayChanged` re-sync (already present, keep).
- New: report the second display's real size to C++ so the menu canvas matches it exactly.

### 4.5 Settings migration (side-by-side install)

The official app is signed `CN=ssrecomp` (SHA-256 `E0:58:95:38:23:E7:C7:4F:F2:26:99:9F:91:46:CF:FF:F2:DB:F7:20:68:38:83:6B:6D:0F:68:F8:B6:61:81:CF`),
so no rebuild can update over it without root. Per the user's decision the fork installs
**side by side** as `dev.stonedmodder.fulldex.thor` (`SSR_ANDROID_PACKAGE`), and the official
app plus its data stay untouched.

Because a new package gets a new external files dir, the settings are migrated by copying the
official app's `files/` contents into the new package's dir over ADB, then setting
`saves_folder` to the same shared path. Saves themselves live outside the app dir
(`/storage/emulated/0/Cocoon-Data/Cocoon-games/nds/FullDex/saves`), so they are untouched.

## 5. Verification (no claim without device output)

1. Baseline: unmodified fork builds, installs side by side, launches. Logcat shows the
   renderer and controller lines.
2. Display discovery: log line naming display 4 and its size.
3. Menu on display 4: `screencap -p -d 4` shows the hub; `-d 0` shows the game.
4. Settings page on display 4: navigate to Settings, capture again.
5. Companion page on display 4: capture again.
6. Touch on display 4 selects a row: `input tap` at a display-4 coordinate, capture the result.
7. Controller: R3 opens the menu, capture.
8. No regression: modes 0-4 still behave, and a single-display device still draws the menu on
   the main screen.

## 6. Test material

- Build arg: `roms/soulsilver-us.nds` (game code `IPGE`) — the HGSS tables are generated from it.
- Gameplay test: `roms/platinum-us.nds` (`CPUE`) with the real save
  `platinum.sav` (512 KB) from the device, so the in-game menus and Companion have live data.
