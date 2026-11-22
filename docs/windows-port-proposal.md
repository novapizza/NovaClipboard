# Proposal: NovaClipboard for Windows

**Status:** Waiting for owner approval
**Date:** 2026-11-22
**Goal:** Ship NovaClipboard on Windows 10 and 11 as a full replacement for the built-in clipboard history (Win+V).

## Summary

- Pull the platform-independent logic out of the macOS app into a **`NovaCore` Swift package** (Foundation only, no AppKit or SwiftData). This change is macOS-only and doesn't change behaviour.
- Build the Windows app **natively in C# on .NET 10 (LTS) with WinUI 3**, published with **Native AOT**.
- Don't share code across languages. The Windows engine is a hand port of `NovaCore`, and both are kept in line by **shared JSON test cases** that each platform's test suite runs.
- Close the macOS gaps listed in [Finding GAP](#finding-gap) first, so the Windows port doesn't copy them.

## Decisions needed from the owner

1. Approve the approach: native C#/.NET 10 + WinUI 3, with the engine shared through test cases rather than code (see [Alternatives considered](#alternatives-considered)).
2. Distribution: signed installer under Program Files (allows pasting into admin windows, see [Windows-specific work](#windows-specific-work)) or MSIX / Microsoft Store (easier to install, can't paste into admin windows).
3. Windows 10 support level: "works, best effort" (recommended) or fully supported.
4. Whether cross-device sync is on the roadmap. If yes, a shared Rust core is worth reconsidering before the work starts.

## Codebase findings

The macOS app is about 7.3k lines of Swift. About **1–1.5k lines are portable logic**; the rest is macOS integration (AppKit, SwiftUI, Carbon hotkeys, the Accessibility API, FSEvents, Sparkle). A shared engine saves roughly 15–20% of the Windows effort. Its bigger value is one set of product rules with tests on both platforms.

### What becomes the engine (`NovaCore`)

| Engine piece | Current location | Notes |
|---|---|---|
| Plain clipboard item type, its constructors and preview text | `Models/ClipboardItem.swift` | Today a SwiftData `@Model`; SwiftData stays as a macOS storage layer. |
| Classifier: file → text → image → link priority, URL check, private-copy exclusion | `Services/ClipboardMonitor.swift` | Input is a list of "format → bytes"; exclusion formats are listed per platform. |
| History rules: dedup window, evict past limit, pinned exemption, retention | `Services/HistoryStore.swift`, `AppDelegate.runRetentionSweep` | Written against a `HistoryRepository` protocol; each platform keeps its own storage. |
| Paste transforms: rule model, transformer, presets | `Models/PasteTransform.swift`, `Services/PasteTransformer.swift` | Already nearly pure. |
| Multi-paste plan and HTML builder | `combinedPasteboardItems` in `Features/History/ClipboardItem+Drag.swift` | Returns an abstract plan (`text` / `files` / `richText`); each platform writes it to its clipboard. |
| Settings layout (option enums, limits) | `Models/AppSettings.swift` | Data only; saving stays per platform. |
| Checksum, image storage policy (128 KB threshold, file naming), search and filtering | `Utilities/Checksum.swift`, `Utilities/ImageStore.swift` | Trivial to move. |

### Couplings to fix first (they improve the macOS app too)

1. `HistoryStore` calls the UI's `ImageThumbnailCache.shared` directly. Replace with an "items removed" callback.
2. Apps are identified by macOS bundle ID everywhere (`sourceBundleID`, blocklist, `PasteTransform.appBundleIDs`). Introduce an `AppIdentity` type so a blocklist or rule still means something on Windows (exe path or app ID).
3. Display text lives inside the models (`String(localized:)` in `PasteTransform`; `"Image · … KB"` isn't localized). Move labels to the UI layer.
4. `os.Logger` is used directly. The engine takes a small logging protocol, keeping the rule of never logging clipboard contents.
5. `KeyCombo` (Carbon key codes) and `fixedPanelOrigin: CGPoint` sit in shared settings. Move them to a per-platform section.

### Proposed layout

```
NovaCore/                  Swift package, Foundation only
  Model/      ClipEntry, ItemType, AppIdentity, settings layout
  Capture/    ClipClassifier, ExclusionPolicy, URL check
  History/    HistoryPolicy + HistoryRepository protocol, RetentionPolicy
  Paste/      PasteTransformer, PastePlan (+ HTML builder)
  Fixtures/   *.json   shared test cases, also run by the Windows tests
NovaClipboard/             macOS: pasteboard reader/writer, SwiftData storage, PasteEngine, UI
NovaClipboard.Windows/     C#: Win32 clipboard listener, SQLite storage, SendInput, WinUI panel
```

## Windows technology choices

### .NET 10 + WinUI 3

- .NET 10 is the current LTS release (supported until November 2028). Skip .NET 11, a short-term release, and move to .NET 12 in 2027.
- Starting project settings:

  ```xml
  <TargetFramework>net10.0-windows10.0.19041.0</TargetFramework>
  <TargetPlatformMinVersion>10.0.17763.0</TargetPlatformMinVersion> <!-- Win10 1809 -->
  <UseWinUI>true</UseWinUI>
  <SelfContained>true</SelfContained>
  <WindowsAppSDKSelfContained>true</WindowsAppSDKSelfContained>
  <PublishAot>true</PublishAot>
  ```

- Self-contained, so users don't need to install the .NET runtime or Windows App SDK first.

### Windows 10

Windows 10 mainstream support ended in October 2025 and consumer security updates ended in October 2026; enterprise and LTSC editions continue. Recommendation: build and test on Windows 11 first; keep Windows 10 working (1809 minimum); put Windows 11-only features (e.g. Mica) behind runtime checks, with fallbacks. Confirm the exact editions against Microsoft's .NET 10 supported OS list before announcing support.

### Native AOT

AOT works for this project if adopted from the first commit. Every area has an AOT-safe option:

| Area | AOT-safe choice | Avoid |
|---|---|---|
| WinUI 3 UI | `{x:Bind}`, CommunityToolkit.Mvvm source generators | `{Binding}` with no type information |
| Win32 calls (clipboard, keyboard hook, `SendInput`, caret) | CsWin32-generated signatures | hand-written `DllImport` needing runtime marshalling |
| UI Automation (caret fallback) | CsWin32 or `[GeneratedComInterface]` COM interfaces | classic `UIAutomationClient` wrapper DLL |
| WinRT APIs (imaging, `DataPackage`) | CsWinRT 2.x, `partial` classes | ignoring CsWinRT AOT warnings |
| Settings / test-case JSON | `System.Text.Json` with a source-generated context | reflection-based serialization |
| Storage | `Microsoft.Data.Sqlite` with hand-written SQL, or Dapper.AOT | EF Core (AOT support experimental) |
| Images (TIFF/DIB → PNG) | `Windows.Graphics.Imaging` | `System.Drawing` |
| Updates | Velopack or WinSparkle | — |

Paste transforms carry over well. User patterns run in the regex interpreter under AOT, which is fine for pasted text. .NET's built-in regex match timeout replaces the hand-written deadline on macOS. .NET regex syntax is close to the ICU syntax macOS uses, and shared test cases will confirm that existing rules behave the same.

Guardrails:
- `IsAotCompatible` on the engine project; trim and AOT warnings treated as errors.
- CI publishes and tests the AOT build on every PR, since normal debugging doesn't use AOT.
- Keep a ReadyToRun build profile as a fallback.

AOT mainly lowers background memory use and keeps the keyboard hook reliable. For panel speed, the bigger win is creating the panel window once at startup and keeping it hidden, then showing it on Win+V.

## Windows-specific work

| Concern | Windows approach |
|---|---|
| Take over Win+V | Explorer owns Win+V, so `RegisterHotKey` can't get it. Use a low-level keyboard hook (`WH_KEYBOARD_LL`) on its own thread with a minimal callback, because Windows silently drops slow hooks. Offer to turn off the built-in history (`HKCU\Software\Microsoft\Clipboard\EnableClipboardHistory = 0`). |
| Detect copies | `AddClipboardFormatListener` / `WM_CLIPBOARDUPDATE`, with no polling. Retry `OpenClipboard`, which fails while another app holds the clipboard. |
| Private copies | Respect `ExcludeClipboardContentFromMonitorProcessing`, `CanIncludeInClipboardHistory` (= 0) and `Clipboard Viewer Ignore`; the Windows equivalents of the macOS concealed types. |
| Formats | Text `CF_UNICODETEXT`, files `CF_HDROP`, images `PNG` / `CF_DIBV5`, rich text `HTML Format` (needs a byte-offset header; the HTML itself comes from the shared builder). |
| Paste | `SendInput` Ctrl+V needs no permission prompt. Windows blocks input into elevated (admin) windows unless the app has `uiAccess=true`, which needs a signed build installed under Program Files and conflicts with MSIX. This drives decision 2. |
| Caret position | `GetGUIThreadInfo`, falling back to UI Automation `TextPattern`. |
| Screenshots | Win+Shift+S already puts the image on the clipboard; no screenshot folder watcher needed. |
| Updates | Velopack or WinSparkle instead of Sparkle. |
| Localization | Script that converts `Localizable.xcstrings` to `.resw`, so en/vi strings have one source. |

## Alternatives considered

- **Rust core shared through UniFFI.** One implementation for both apps. Rejected for now: it adds a Rust toolchain to the macOS build, Rust's standard regex lacks lookaround and backreferences (users' rules could break), and moving storage into it means another migration on top of the existing SwiftData one. Worth revisiting if sync or Linux becomes a goal.
- **Swift on Windows.** Foundation works, but there's no SwiftUI or SwiftData, and the WinUI bindings are immature.

## Plan after approval

1. Extract `NovaCore` and move its existing tests (macOS only, no behaviour change).
2. Fix the five couplings above.
3. Write shared JSON test cases from current macOS behaviour.
4. Prototype the riskiest Windows parts first: the Win+V hook, pasting into admin windows, and caret position.
5. Build the Windows UI and storage on top of a C# port of the engine, with the shared test cases running in CI.

## Finding GAP

A review of the current macOS app (v0.6.0), done alongside this proposal. These gaps matter for macOS today and should be closed before the Windows port, because the port copies the same rules.

### Verdict

Solid engineering, still a beta product. Data safety, privacy and performance are handled well. The gaps are a missing core feature (search), no automated tests on pull requests, no plan for future database changes, and a few edge cases in the paste path.

### What is already solid

- **Data safety:** the move off the shared `default.store` checks the tables, runs a `quick_check`, matches item counts and copies every external blob before deleting anything. Save errors are logged and rolled back. A second running instance quits.
- **Privacy:** respects the "don't record this" clipboard types from password managers, ships a pre-filled blocklist, and never logs clipboard contents.
- **Performance:** image conversion, hashing and disk writes run off the main thread. Image size is capped, the panel loads at most 200 rows, and user regexes are capped by length and time.
- **Edge cases:** spreadsheet text wins over its rendered picture; screenshots are detected by EXIF data, not the localized filename; the quick-paste default avoids ⌘⇧3/4/5.
- **Operations:** signed and notarized releases, Sparkle updates, Export Diagnostics, separate Debug app data, en/vi localization.

### Gaps, most serious first

| # | Gap | Impact | Where |
|---|---|---|---|
| 1 | **No search in the history panel** | The first thing users try once history grows; every competitor, including Windows Win+V, has it. | `Features/History/HistoryPanelView.swift` |
| 2 | **No database migration plan** | No versioned schema; if the store fails to open, the app shows an alert and quits, every launch, with no "reset history" option. A future model change SwiftData can't migrate automatically would brick existing installs. | `App/AppDelegate.swift` (`setupModelContainer`) |
| 3 | **"Max items" slider deletes history while dragging** | Each slider step evicts immediately; sliding to 1 by accident permanently deletes all unpinned items, with no confirmation. The cap is also low (100). | `Features/Settings/SettingsView.swift` |
| 4 | **Paste path clears the clipboard before checking anything** | The clipboard is cleared before the item is validated (missing image file → empty clipboard) and before the Accessibility check (with "restore" on, the original is lost). The 500 ms restore and the screenshot mirror don't check `changeCount`, so a copy made in that window is overwritten. | `Services/PasteEngine.swift`, `AppDelegate.ingestScreenshot` |
| 5 | **No CI on pull requests** | `release.yml` is the only workflow and runs no tests; the 51 tests only run locally. | `.github/workflows/` |
| 6 | **Rich text not captured** | Only plain text is saved; copying from Word, Pages or a web page loses formatting. Windows' built-in history keeps it. | `Services/ClipboardMonitor.swift` |
| 7 | Smaller items | A hotkey that fails to register is only logged, not shown to the user. The retention sweep saves after every single deletion. CLAUDE.md says the quick-paste default is ⌘⇧; the code uses ⌘⌥. | `Services/HotKeyManager.swift`, `AppDelegate.runRetentionSweep`, `CLAUDE.md` |

### Test coverage

Pure logic is well tested (store, transforms, checksum, monitor priority, migration). There are no tests for the paste order of operations, the panel's keyboard and multi-select logic, or the settings bindings, which is where gaps 3 and 4 sit. The `NovaCore` extraction above makes most of this testable.

### Recommended fixes

1. Reorder the paste path: validate, check permission, then clear; check `changeCount` before restoring.
2. Add a GitHub Actions workflow that builds and runs tests on every PR.
3. Add a versioned schema and migration plan now, while there is one version; replace the quit-only alert with "Reset history" and "Quit".
4. Apply "Max items" only when the slider is released, confirm before deleting more than a few items, and raise the cap to about 500–1000.
5. Add search to the panel (filter as you type over preview and content).
6. Capture rich text (RTF/HTML) alongside plain text.

Fixes 1–4 are about a day of work and remove most of the reliability risk. Fixes 5–6 are what make the app competitive, and both are required to replace Win+V on Windows.
