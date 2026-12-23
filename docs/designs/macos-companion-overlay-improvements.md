# macOS Companion Overlay Improvements

*   **Author:** Daniel Chernenkov
*   **Status:** Proposed
*   **Date:** 2026-12-23

--------------------------------------------------------------------------------

## Overview

Freefall renders a floating macOS companion overlay—the Drop cursor, `LabelPill`, and `ConfirmPill`—to communicate agent state while tasks run. This design improves overlay clarity strictly inside the macOS Swift/SwiftUI client (`app/`) over the existing `protocol/` v1 WebSocket contract, adding three capabilities:

1.  Mode-distinct halo styling on the companion so `Dry-run`, `Background`, `Drive`, and `Guide` are visually distinguishable at a glance.
2.  A live pending-command preview beside the companion once a command arrives for execution.
3.  Richer client-side target context on `ConfirmPill` (active target or frontmost app and target coordinates when available) while keeping all existing confirmation safety guards intact.

## The Problem

When using Freefall hands-free (via `⌃Space` push-to-talk or Live mode) with the menu-bar popover closed, the companion overlay is the user's primary feedback channel. Three visibility gaps create hesitation and risk during fast runs:

1.  **Active mode is invisible on screen.** The Drop encodes `BuddyState` (active orange, waiting/paused amber, error red) but gives no visual indication of the active `InputMode`. Without opening the popover, the user cannot tell whether the next movement will click real UI (`Drive`), act without moving the pointer (`Background`), simulate without acting (`Dry-run`), or only point (`Guide`).
2.  **In-flight commands are opaque.** Once the brain approves a command and dispatches `computer.commands`, `LabelPill` displays only a coarse status word (`Working` or a truncated status detail). The user cannot see what specific action is about to land—such as clicking a coordinate, pressing a named button, scrolling, or typing text—before it happens.
3.  **Confirmation prompts omit client-known context.** `ConfirmPill` displays only the flat `summary` string from `confirm.request` and the countdown timer. Although the macOS client already knows which app is bound or frontmost and holds the target point from `computer.safety.started` when present, `ConfirmPill` does not display that context, forcing the user to infer where the action will land before choosing `Cancel` or `Now`.

## Goals

*   **At-a-glance mode clarity:** Make all four input modes (`Dry-run`, `Background`, `Drive`, `Guide`) visually distinct on the companion overlay without opening the menu-bar popover, without colliding with existing `BuddyState` colors, and while honoring macOS `Increase Contrast` and `Reduce Motion`.
*   **Visible in-flight action preview:** Display a concise, bounded pending-command preview beside the companion during command flight and execution using existing `computer.commands` payloads, while redacting or bounding typed text so sensitive strings are not flashed across the screen.
*   **Higher-context confirmation prompts:** Display client-known target context (target or frontmost app name, plus target coordinates when preceded by a point-targeted `computer.safety.started` event) inside `ConfirmPill` without widening the approval attack surface.
*   **Preserve confirmation safety invariants:** Keep `Esc` as cancel, keep `Return` unbound from approval, keep the 0.5 s `approveSettle` window, and keep injected-input rejection unchanged.
*   **Strict `app/` boundary and offline testability:** Confine every change to `app/` with zero edits to `protocol/freefall-protocol.v1.json`, `src/freefall/`, or `clients/`, and keep all new states verifiable offline with `fake:demo`, `DemoStage` / `freefall-client overlay-demo`, and `swift test`.

## Non-Goals

*   **Protocol or brain changes:** Modifying `protocol/freefall-protocol.v1.json`, `src/freefall/`, or `clients/protocol/` (such as sending command lines on `computer.safety.started` or sending decider `reason` and `risk` on `confirm.request`).
*   **Pre-gate command previews:** Displaying proposed command text while the safety gate is still deciding (between `computer.safety.started` and `computer.commands`), because v1 events do not carry the command line until approval.
*   **Approval shortcuts or bypasses:** Adding an "Always Allow in Dry-Run" control or binding `Return` to approve `ConfirmPill`.
*   **Other macOS surfaces:** Redesigning `PopoverView`, `SettingsView`, `OnboardingView`, or `DrawOverlay` beyond wiring the active `InputMode` into the overlay model.
*   **Cross-platform GUI overlays:** Building desktop overlays or confirmation dialogs for the headless Windows or Linux Rust clients in `clients/`.

## Open Questions

*   None. All Step 2 questions (mode halo geometry, `LabelPill` preview redaction, and single-line `ConfirmPill` layout) are resolved in `Technical Plan (Architecture)`.

## Critical User Journeys (CUJs)

### CUJ 1: Confirming active mode before a hands-free command

*   **Given**: Freefall is running on macOS with "Show the buddy" enabled, the menu-bar popover is closed, and the user has switched between `Dry-run`, `Background`, `Drive`, and `Guide`.
*   **When**: The user looks at the Drop on screen (at rest or during a run) and switches modes.
*   **Then**: The Drop's mode halo updates immediately to reflect the active mode using a visual cue distinct from `BuddyState` warning/error colors, and remains legible with `Increase Contrast` or `Reduce Motion` enabled.

### CUJ 2: Seeing a pending command before it lands

*   **Given**: A session is active in `Dry-run`, `Background`, or `Drive` (including offline with `fake:demo`), and the brain dispatches a `computer.commands` batch containing an actionable line (for example, `click 640 360` or `press #2`).
*   **When**: The client dequeues the command and flies the Drop to the target (or executes the command).
*   **Then**: A bounded plain-text preview of the pending command appears beside the Drop until the command completes, fails, or is cancelled via Stop or `Esc` twice; any `type` payload is bounded/sanitized rather than flashed verbatim at full length.

### CUJ 3: Reviewing target context on `ConfirmPill`

*   **Given**: A risky action triggers `confirm.request` (optionally preceded by `computer.safety.started` with target coordinates) while a target or frontmost app is known to the client.
*   **When**: `ConfirmPill` appears below the Drop.
*   **Then**: The pill displays the confirmation `summary`, the countdown ring, and the available client-side target context (app name and coordinates when present, omitted cleanly when absent). Hovering pauses the countdown, `Esc` or `Cancel` denies, `Now` approves only after the 0.5 s settle period from non-injected user input, and `Return` never approves.

## Technical Plan (Architecture)

### System Data Flow

All changes stay inside the three existing Swift targets (`FreefallCore`, `FreefallClient`, and `FreefallApp`) and consume existing `protocol/freefall-protocol.v1.json` messages with zero wire modifications.

```mermaid
flowchart LR
    AS["AppState.mode"] -->|"sync at launch & didSet"| BM["BuddyModel"]
    WS["WebSocket v1 Events"] -->|"safety.started, commands, confirm.request, label.updated"| CS["ClientSession"]
    CS -->|"CommandPreview.format"| FC["FreefallCore (Pure Formatting)"]
    FC -->|"bounded & redacted string"| CS
    CS -->|"mode, showCommand, requestConfirm"| BM
    BM -->|"60 Hz pose & state"| OR["OverlayRootView"]
    OR --> BV["BuddyView + ModeHalo"]
    OR --> LP["LabelPill (command preview)"]
    OR --> CP["ConfirmPill (inline target context)"]
    LP -->|"PillFrameKey (clamped x)"| OC["OverlayController Hit-Testing"]
    CP -->|"PillFrameKey (clamped x)"| OC
```

### 1. Component Boundaries & Ownership

*   **`FreefallCore` (pure, windowless logic):** Owns a new pure formatter (`CommandPreview`) that turns a parsed `Command` (plus an optional resolved accessibility element title) into a single-line human-readable preview string capped at 36 characters via `CompanionNotice.fit(_:limit:)`, and formats compact confirmation target context strings (`"<App> · <X>, <Y>"`). Putting formatting in `FreefallCore` keeps every formatting, truncation, and redaction rule unit-testable without AppKit windows.
*   **`FreefallClient` (`ClientSession`, `BuddyModel`, `Theme`, `BuddyViews`, `Overlay`, `DemoStage`):**
    *   `BuddyModel` owns `@Published public var mode: InputMode = .dryRun`, active `commandPreview: (text: String, until: Double)?`, and `Confirm.targetContext: String?`.
    *   `ClientSession` feeds `BuddyModel` from existing incoming WebSocket events (`computer.safety.started`, `computer.safety.finished`, `computer.commands`, `confirm.request`, and `computer.label.updated`) and clears preview/safety caches on `halt(nack:)`.
    *   `BuddyView`, `LabelPill`, `ConfirmPill`, and `OverlayRootView` render the new visual states while keeping `OverlayController`'s `PillFrameKey` click-routing intact.
*   **`FreefallApp` (`main.swift`, `AppState.swift`):** Synchronizes `state.mode` into `state.overlay.model.mode` at launch (`applicationDidFinishLaunching`) and whenever `AppState.mode` changes.

### 2. Mode-Distinct Halo Ring (`ModeHalo` on `BuddyView`)

*   **Geometry clearing the cursor hotspot:** `DropShape` draws a `9 pt`-radius circular body centered at `(16, 16)` inside a `28×28 pt` frame, with tangent lines meeting at the sharp `(3, 3)` hotspot (tangent angles `-74.3°` to `+164.3°`). `ModeHalo` draws a concentric `11.5 pt`-radius open arc centered at `(16, 16)` spanning `-74°` to `+164°` (`238.6°`). This leaves a `2.5 pt` gap outside the Drop's white border, stays within `[4.95, 27.5]` of the coordinate box, and never crosses or dulls the `(3, 3)` pointer tip.
*   **Orthogonal visual channels (stroke pattern + palette token):** `DropShape` fill and `BuddyGlyph` continue to encode `BuddyState` exclusively (`canopy` active/idle, `hold` amber waiting/paused, `cutaway` red error, `landed` done burst). `ModeHalo` encodes `InputMode` on the outer arc using both stroke pattern and color so modes stay distinguishable under color-vision deficiency and during amber/red states:
    *   `Dry-run` (`.dryRun`): Dashed stroke (`dash: [4, 3]`, `1.6 pt` width), `Theme.Palette.sky`.
    *   `Background` (`.background`): Dotted stroke (`dash: [1.5, 3]`, round cap, `1.8 pt` width), `Theme.Palette.landed`.
    *   `Drive` (`.drive`): Solid stroke (`2.2 pt` width), `Theme.Palette.canopyDeep`.
    *   `Guide` (`.guide`): Long-dash segmented stroke (`dash: [8, 6]`, `1.6 pt` width), `Theme.Palette.ink2`.
*   **Per-command mode override:** When `WireCommand.mode` is present on an incoming command (for example, when the scripted Demo provider forces `.dryRun`), `ClientSession` updates `overlay.model.mode` for that session/command and restores `config.mode` on session reset.
*   **Accessibility:** When `Theme.Accessibility.increaseContrast` is active, halo stroke width increases by `+0.8 pt` and opacity rises from `0.85` to `1.0`. The halo uses no continuous animation, adding zero 60 Hz frame work and requiring no `Reduce Motion` fallback. `LabelPill`'s accessibility label becomes `"Freefall, <mode title>, <text>"`.

### 3. In-Flight Pending Command Preview (`CommandPreview` & `LabelPill`)

*   **Placement inside `LabelPill`:** Horizontal space to the left and right of the Drop is already occupied by `SpeechBubble` (`Overlay.swift`). Rendering the command preview directly inside `LabelPill` (replacing generic `"Working"` text while a command runs) avoids layout collisions and reuses the existing Stop button and capsule surface.
*   **Formatting and mandatory `type` redaction:** `CommandPreview.format(_ command: Command, elementTitle: String?) -> String?` produces concise plain-English text (max 36 chars) for actionable commands (`Click (640, 360)`, `Right-click (640, 360)`, `Double-click (640, 360)`, `Drag (100, 100) → (300, 200)`, `Scroll down`, `Press cmd+f`, `Press Search`, `Open Safari`, `Wait 1.0 s`, `Inspect (200, 150)`, `Copy region (320×180)`).
    *   **Redaction rule:** `.type(let text)` formats strictly as `"Type (\(text.count) chars)"` and `.typeElement(let n, let text)` formats as `"Type in \(elementTitle ?? "#\(n)") (\(text.count) chars)"`. Literal typed characters are never rendered on the overlay, preventing secret exposure on screen or in `letModelSeeFreefall` screen captures.
    *   **Non-previewed lines:** Speech, completion, and ink/guide lines (`say`, `done`, `note`, `task`, `point`, `draw`, `clear`) return `nil` because they already render as speech bubbles, task completions, or screen ink.
*   **Minimum readability hold without wire latency:** In `Dry-run` and `Background` modes, `Executor` completes in `< 5 ms` on the background worker queue while the Drop's flight (`0.55–1.2 s`) is still gliding. Clearing the preview inside `ClientSession.finish` would flash text for less than one 60 Hz frame. Instead:
    *   `ClientSession.pump()` (and `runElement`, where `entry.snapshot.title` supplies `elementTitle`) calls `overlay.model.showCommand(preview)` before dispatching execution, adding **0 ms** delay to command execution or `computer.command.results` acknowledgments.
    *   `BuddyModel.showCommand(_ text: String, minHold: Double = 0.9)` stores `commandPreview = (text, until: max(now + minHold, flightEnd))`.
    *   While `now < preview.until` and `state` is `.working` or `.thinking`, `BuddyModel` exposes `preview.text` to `LabelPill`. A newer command immediately overwrites `commandPreview`; `cancelPreview()`, `halt(nack:)`, `.waiting`, `.paused`, or `.error` clears `commandPreview` immediately; `advance(pointer:now:)` clears it once `now >= preview.until`.

### 4. Single-Line Contextual `ConfirmPill` & Screen-Edge Clamping

*   **Client-side target correlation:**
    *   **Coordinates:** When `computer.safety.started` arrives with `s.target`, `ClientSession` stores `safetyTargets[s.cmd_id] = (Int(t.x.rounded()), Int(t.y.rounded()))` (bounded to 16 entries; removed on `computer.safety.finished`, `halt`, and session reset). Note that `s.target` is in frame pixels; `ClientSession` converts it via `Self.previewPoint` to global display points `(Int(pt.x.rounded()), Int(pt.y.rounded()))` so the coordinates shown on `ConfirmPill` match the screen points where the Drop parked. Keyboard-only commands omit `s.target`, yielding `nil` coordinates.
    *   **Target application:** `ClientSession` resolves the target app using the existing Private-mode isolation rule: in Private mode (`config.isPrivate`), strictly `config.targetApp` (never reading or displaying an unbound frontmost app); in whole-screen mode, `Self.reportedFrontmost(...)` (the active frontmost app already reported in `client.state`).
    *   `CommandPreview.confirmContext(app: String?, point: CGPoint?) -> String?` formats `"<App> · <X>, <Y>"`, `"<App>"`, `"<X>, <Y>"`, or `nil` (truncating app names at 18 characters).
*   **Single-line `34 pt` capsule layout:** `ConfirmPill` remains a single `34 pt`-tall horizontal capsule:
    `[22 pt Countdown Ring] [summary (lineLimit 1, maxWidth 210)] [optional separator dot + targetContext in mono ink2] [in Ns] | [Cancel] [Now]`.
    Total capsule width stays bounded (`<= 460 pt`, inside `OverlayRootView`'s `600×60 pt` pill container). When `targetContext` is `nil`, the separator and context view omit cleanly and `ConfirmPill` renders identically to today.
*   **Horizontal screen-edge clamping & hit-testing:** When the Drop parks on a target near a left or right monitor edge, centering a `400+ pt` capsule on `center.x` would clip half the pill off-screen. `OverlayRootView` measures the pill's intrinsic width via `PillFrameKey` and clamps the pill's horizontal center to `[pillWidth / 2 + 8, size.width - pillWidth / 2 - 8]` on the active screen. Because `PillFrameKey` reads the clamped frame in the `"overlay"` coordinate space, `OverlayController.step()` updates `model.pillRect`, `OwnWindows.setTakingClicks`, and `OverlayPanel.ignoresMouseEvents` to the exact visible capsule bounds.
*   **Unchanged confirmation safety invariants:** `Cancel` keeps `.keyboardShortcut(.cancelAction)` (`Esc`), `Now` binds **no** `Return` keyboard shortcut, `BuddyModel.approveSettle` (`0.5 s`) still rejects early approvals, `BuddyModel.liveInjectedReason()` and `OverlayPanel.dropsInjected` still drop Freefall-tagged input, and hovering over the pill still pauses the countdown.

## Alternatives Considered

### Alternative A: Additive `protocol/` v1 Fields Across Brain, Swift App, and Rust Codecs

*   **Pros:** Allows showing pending command text during `computer.safety.started` (while the safety gate is still deciding) and displaying the safety decider's `reason` and `risk` score inside `ConfirmPill` prior to approval.
*   **Cons:** Requires coordinated schema updates in `protocol/freefall-protocol.v1.json` (`additionalProperties: false`), emission changes in `src/freefall/server/dispatch.py`, Swift codec updates, Rust codec updates in `clients/protocol/`, and cross-language `make test-protocol` verification.
*   **Reason for Rejection:** Rejected by author: keep changes strictly confined to the macOS UI (`app/`) over existing `protocol/` v1 events with zero brain or cross-language protocol changes.

### Alternative B: Joint Desktop Overlay Work Across `app/` and `clients/`

*   **Pros:** Maintains feature parity across macOS, Windows, and Linux clients.
*   **Cons:** `clients/` (`freefall-windows` and `freefall-linux`) are headless Rust CLI binaries without GUI overlays, drawing layers, or confirmation UI (`confirm.request` is denied automatically, and Drive mode is disabled). Adding desktop overlays there would require building a new cross-platform GUI subsystem from scratch.
*   **Reason for Rejection:** Rejected by author: scope strictly to the existing macOS Swift/SwiftUI `app/` client.

### Alternative C: Text Mode Micro-Badge or Hybrid Mode Prefix in Pills

*   **Pros:** Self-explanatory text (`DRY`, `BG`, `DRIVE`, `GUIDE`) requires no pattern memorization and removes reliance on stroke shapes.
*   **Cons:** Persistent text near the pointer adds visual noise during normal desktop work, and prepending a mode word inside `LabelPill` or `ConfirmPill` consumes ~45–65 pt of horizontal pill width alongside command previews and confirmation summaries.
*   **Reason for Rejection:** Rejected by author: encode `InputMode` solely via the concentric stroke-patterned `ModeHalo` around the Drop body.

### Alternative D: Two-Line Stacked `ConfirmPill` (`50 pt` Height With Target Context)

*   **Pros:** Separates `ConfirmRequest.summary` onto Row 1 and `<App> · <X>, <Y>` onto Row 2 so long summaries and target context never compete for horizontal width on one line.
*   **Cons:** Increases confirmation pill height by `16 pt` (`34 pt` to `50 pt`), expands `OverlayRootView`'s pill container height from `60 pt` to `72 pt`, and adds vertical bottom-edge screen clamping logic.
*   **Reason for Rejection:** Rejected by author: preserve the compact `34 pt` single-line capsule and keep horizontal width bounded (`<= 460 pt`) with inline context.

--------------------------------------------------------------------------------

## Non-Functional Requirements

*   **Security & Privacy:**
    *   Literal `type` and `type #N` payloads MUST NEVER appear on `LabelPill` (formatted strictly as character counts, e.g., `Type (14 chars)`), preventing accidental screen or `letModelSeeFreefall` screenshot exposure of typed text.
    *   In Private mode (`captureMode == .app`), `ConfirmPill` target app resolution MUST read only `config.targetApp` and MUST NEVER display another frontmost app's name.
    *   Confirmation anti-spoofing guards (`0.5 s` `approveSettle`, `OverlayPanel.dropsInjected`, `BuddyModel.liveInjectedReason()`, and unbound `Return` key) MUST remain unmodified.
*   **Performance & Latency:**
    *   `ClientSession.pump()` and `runElement` MUST update `BuddyModel` before dispatching execution without delaying `Executor` or `computer.command.results` wire acknowledgments (`0 ms` added execution latency).
    *   `ModeHalo` MUST use static SwiftUI shapes/strokes without continuous per-frame animations so 60 Hz overlay stepping (`OverlayController.step()`) adds negligible CPU work.
*   **Accessibility:**
    *   `ModeHalo` MUST distinguish modes by both stroke pattern and color, widen strokes and raise opacity when `Theme.Accessibility.increaseContrast` is enabled, and update `LabelPill` VoiceOver labels to include the active mode name.
*   **Compatibility & Rollback:**
    *   Because no `protocol/` schema or `UserDefaults` schema keys change, the UI changes work with any v1 brain and can be reverted cleanly inside `app/` alone.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### Target Files to Create/Modify

#### 1. `app/Sources/FreefallCore/CommandPreview.swift` (Create)

*   **Type / Scope:** Pure Foundation module (`FreefallCore`), windowless and unit-testable.
*   **Proposed Changes:**
    *   Move `public extension InputMode { var title: String }` here so both `FreefallClient` (`BuddyViews.swift`) and `FreefallApp` (`Components.swift`) share one canonical display title mapping (`"Dry-run"`, `"Background"`, `"Drive"`, `"Guide"`).
    *   Define `public enum CommandPreview`:
        *   `public static let maxCommandChars = 36` and `public static let maxAppNameChars = 18`.
        *   `public static func format(_ command: Command, elementTitle: String? = nil) -> String?`: maps actionable commands to plain-English strings capped with `CompanionNotice.fit(_:limit: maxCommandChars)`:
            *   `.click(x, y, button, count)` / `.double(x, y)` / `.move(x, y)` / `.drag(x1, y1, x2, y2)` / `.scroll(x, y, dx, dy)` → e.g. `"Click (640, 360)"`, `"Right-click (640, 360)"`, `"Double-click (640, 360)"`, `"Drag (100, 100) → (300, 200)"`, `"Scroll down"`.
            *   `.press(keys)` / `.hold(key)` / `.release(key)` / `.holdMouse(button)` / `.releaseMouse` → e.g. `"Press cmd+f"`, `"Hold shift"`, `"Release mouse"`.
            *   `.pressElement(n)` / `.focusElement(n)` → uses `elementTitle` when non-empty else `"#\(n)"` (e.g. `"Press Search"`).
            *   `.type(text)` → strictly `"Type (\(text.count) chars)"`; `.typeElement(n, text)` → `"Type in \(label) (\(text.count) chars)"`. Literal typed characters are never emitted.
            *   `.open(target)` / `.wait(ms)` / `.inspect(x, y, w, h)` / `.copyRegion(x, y, w, h)` → concise action label.
            *   `.say`, `.done`, `.note`, `.taskAdd`, `.taskActivate`, `.taskDone`, `.pointAt`, `.pointElement`, `.draw`, `.clearInk` → `nil`.
        *   `public static func confirmContext(app: String?, point: CGPoint?) -> String?`: trims and caps `app` to `maxAppNameChars` via `CompanionNotice.fit`, formats `point` as `"<Int(x)>, <Int(y)>"`, and returns `"<app> · <coords>"`, `"<app>"`, `"<coords>"`, or `nil` when both inputs are empty/nil.

#### 2. `app/Sources/FreefallApp/Components.swift` (Modify)

*   **Type / Scope:** SwiftUI shared UI helpers (`FreefallApp`).
*   **Proposed Changes:**
    *   Remove the duplicate `var title: String` computed property from `extension InputMode` (around lines 67–75) while keeping `var note: String`, so `Components.swift` uses `InputMode.title` from `FreefallCore` with zero duplicated logic.

#### 3. `app/Sources/FreefallClient/UI/Theme.swift` (Modify)

*   **Type / Scope:** Design tokens (`FreefallClient`).
*   **Proposed Changes:**
    *   Add `Theme.Halo` enum providing deterministic stroke styling per `InputMode`:
        *   `static func style(for mode: InputMode, highContrast: Bool = Theme.Accessibility.increaseContrast) -> (color: Color, lineWidth: CGFloat, dash: [CGFloat], lineCap: CGLineCap)`:
            *   `.dryRun`: `Palette.sky`, width `1.6`, dash `[4, 3]`, `.butt`
            *   `.background`: `Palette.landed`, width `1.8`, dash `[1.5, 3]`, `.round`
            *   `.drive`: `Palette.canopyDeep`, width `2.2`, dash `[]`, `.round`
            *   `.guide`: `Palette.ink2`, width `1.6`, dash `[8, 6]`, `.round`
        *   When `highContrast` is `true`, add `+0.8` to `lineWidth`; `opacity` helper returns `highContrast ? 1.0 : 0.85`.

#### 4. `app/Sources/FreefallClient/UI/BuddyModel.swift` (Modify)

*   **Type / Scope:** Observable overlay state (`FreefallClient`).
*   **Proposed Changes:**
    *   Add `@Published public var mode: InputMode = .dryRun`.
    *   Add `@Published public private(set) var commandPreview: String?` plus internal deadline `commandPreviewUntil: Double = 0` and `public var displayLabelText: String { (state == .working || state == .thinking) ? (commandPreview ?? labelText) : labelText }`.
    *   Extend `Confirm` struct with `public var targetContext: String? = nil` and update `requestConfirm(id:summary:countdown:targetContext: String? = nil)` to store it and include it in VoiceOver announcement only when non-empty (`"\(summary), \(ctx)"`).
    *   Add `public func showCommand(_ text: String, minHold: Double = 0.9)`: sets `commandPreview = text` and `commandPreviewUntil = max(Self.now + minHold, flight.map { $0.startTime + $0.duration } ?? 0)`.
    *   Add `public func clearCommandPreview()`: sets `commandPreview = nil` and `commandPreviewUntil = 0`.
    *   Update `set(state:text:)`, `cancelPreview(pointer:)`, and `advance(pointer:now:)` so `commandPreview` clears immediately on `.idle`/`.waiting`/`.paused`/`.error`/`.done` or `cancelPreview`, and clears once `t >= commandPreviewUntil`.

#### 5. `app/Sources/FreefallClient/UI/BuddyViews.swift` (Modify)

*   **Type / Scope:** SwiftUI overlay views (`FreefallClient`).
*   **Proposed Changes:**
    *   Add `ModeHalo: View` drawing a concentric open arc centered at `(16, 16)` with radius `11.5 pt` from angle `-74°` to `+164°` (clearing the `(3, 3)` Drop tip by construction) using `Theme.Halo.style(for: mode)`.
    *   Add `public var mode: InputMode? = nil` to `BuddyView` (preserving existing callers such as `OnboardingArt.swift` and `DrawShots.swift` where `mode` defaults to `nil`) and render `ModeHalo(mode: mode)` beneath `DropShape` when non-nil.
    *   Add `public var mode: InputMode = .dryRun` to `LabelPill` and update its accessibility label to `"Freefall, \(mode.title), \(text)"`.
    *   Add `public var targetContext: String? = nil` to `ConfirmPill`. Render `[summary]` with `.lineLimit(1)` and `.frame(maxWidth: 210, alignment: .leading)`; when `targetContext` is non-empty, render a `·` separator and `Text(ctx).font(Theme.Typography.mono).foregroundStyle(Theme.Palette.ink2).lineLimit(1).truncationMode(.middle).frame(maxWidth: 160)`. Keep total pill width bounded (`<= 460 pt`) and height fixed at `34 pt`.
    *   **Invariant check (`ConfirmPillTests.nowHasNoReturnShortcut`):** Keep `Cancel` with `.keyboardShortcut(.cancelAction)`, keep `Now` without `.defaultAction` or Return shortcut, and keep `ConfirmPill` above `struct PillTextButton` without adding `@State` (only `@ViewState` if local state were ever needed).

#### 6. `app/Sources/FreefallClient/UI/Overlay.swift` (Modify)

*   **Type / Scope:** Overlay window & coordinate layout (`FreefallClient`).
*   **Proposed Changes:**
    *   Add a pure static helper `static func clampedPillCenterX(_ desired: CGFloat, width: CGFloat, containerWidth: CGFloat, margin: CGFloat = 8) -> CGFloat` returning `desired` when `width <= 0`, else clamping to `[width / 2 + margin, max(width / 2 + margin, containerWidth - width / 2 - margin)]`.
    *   In `OverlayRootView`:
        *   Pass `mode: model.mode` to `BuddyView`.
        *   Use `@ViewState private var pillWidth: CGFloat = 0` (never `@State`, per `ci-swift-lint`), update `pillWidth` from `PillFrameKey`, and position `PillContent` using `Self.clampedPillCenterX(center.x, width: pillWidth, containerWidth: size.width)`.
        *   In `PillContent`: pass `mode: model.mode` and `model.displayLabelText` to `LabelPill`, and pass `targetContext: c.targetContext` to `ConfirmPill`.

#### 7. `app/Sources/FreefallClient/ClientSession.swift` (Modify)

*   **Type / Scope:** Session state & WebSocket event router (`FreefallClient`).
*   **Proposed Changes:**
    *   Add `private var safetyTargets: [String: CGPoint] = [:]` and `private var safetyTargetOrder: [String] = []` (capped at 16 entries).
    *   In `created(_ c: SessionCreated)` and `halt(nack:)`: reset `safetyTargets` / `safetyTargetOrder`, set `overlay?.model.mode = config.mode`, and call `overlay?.model.clearCommandPreview()`.
    *   In `handle(_ env: Envelope)`:
        *   `EventType.safetyStarted`: if `Self.previewPoint(s, mapping: ...)` returns `pt`, record `safetyTargets[s.cmd_id] = pt` (evicting oldest key beyond 16).
        *   `EventType.safetyFinished`: remove `s.cmd_id` from `safetyTargets`.
        *   `EventType.commands`: if the first fresh command carries `cmd.mode`, update `overlay?.model.mode`.
    *   In `pump()` and `runElement(...)`: compute `CommandPreview.format(command, elementTitle: elementTitle)` (using `entry.snapshot.title` in `runElement`), update `overlay?.model.mode` from `cmd.mode` if present, and call `overlay?.model.showCommand(preview)` immediately before dispatching `work.async`.
    *   In `confirm(_ r: ConfirmRequest)`: look up `pt = r.cmd_id.flatMap { safetyTargets[$0] }`, resolve `appName = Self.confirmAppName(isPrivate: config.isPrivate, targetApp: config.targetApp, frontmostName: Apps.frontmost?.localizedName)` (strictly `config.targetApp` in Private mode, else frontmost app name), compute `ctx = CommandPreview.confirmContext(app: appName, point: pt)`, and pass `targetContext: ctx` to `o.model.requestConfirm(...)`.

#### 8. `app/Sources/FreefallApp/AppState.swift` & `app/Sources/FreefallApp/main.swift` (Modify)

*   **Type / Scope:** Menu-bar app state sync (`FreefallApp`).
*   **Proposed Changes:**
    *   In `AppState.swift`: add `func syncOverlayMode() { overlay.model.mode = effectiveMode }` and call it in `didSet` of `mode`, `provider`, `driveConsent`, and `forcedMode`.
    *   In `main.swift` (`applicationDidFinishLaunching`, alongside `visible` and `followPointer`): call `state.syncOverlayMode()` so the launch mode halo matches `effectiveMode` immediately.

#### 9. `app/Sources/freefall-client/OverlayDemo.swift` & `app/Sources/FreefallClient/UI/DemoStage.swift` (Modify)

*   **Type / Scope:** Offline demo & visual test harness (`freefall-client`, `FreefallClient`).
*   **Proposed Changes:**
    *   In `OverlayDemo.swift`: add optional `--mode dry-run|background|drive|guide` (default `.dryRun`) applying `m.mode`, call `m.showCommand("Click (316, 152)")` in the `working` / `all` stages, and pass `targetContext: "FixtureApp · 316, 152"` to `m.requestConfirm(...)` in the `waiting` / `all` stages.
    *   In `DemoStage.swift` (`BuddySheetView`): pass sample modes across the strip cards so `freefall-client overlay-demo --sheet` visually displays all four `ModeHalo` patterns alongside `BuddyState` states.

#### 10. `app/Tests/FreefallCoreTests/CommandPreviewTests.swift` (Create)

*   **Type / Scope:** Unit tests (`FreefallCoreTests`).
*   **Proposed Changes:**
    *   Verify `CommandPreview.format` across representative commands (`click`, right-click, `double`, `drag`, `scroll`, `press`, `pressElement` with and without title, `open`, `wait`, `inspect`, `copyRegion`).
    *   Verify `type` and `typeElement` redaction: literal typed secrets never appear in the formatted string; only character counts appear.
    *   Verify `say`, `done`, `point`, and `draw` commands return `nil`, long strings truncate cleanly via `CompanionNotice.fit` (`<= 36` chars), and `confirmContext` handles app + point, app-only, point-only, and nil/empty combinations.

#### 11. `app/Tests/FreefallClientTests/ConfirmPillTests.swift` & `app/Tests/FreefallClientTests/FlightDispatchTests.swift` (Modify)

*   **Type / Scope:** Client integration & safety invariant tests (`FreefallClientTests`).
*   **Proposed Changes:**
    *   In `ConfirmPillTests.swift`: keep `nowHasNoReturnShortcut()` passing unchanged, and add tests verifying `Confirm.targetContext` propagation, `OverlayRootView.clampedPillCenterX` clamping at left/right screen edges, and `ClientSession.confirmAppName` Private-mode isolation (never leaking frontmost app names when `isPrivate == true`).
    *   In `FlightDispatchTests.swift`: add tests verifying `BuddyModel.showCommand` holds `displayLabelText` for at least `minHold` when `Executor` finishes early, clears on `halt` / `.paused` / `.waiting` / deadline expiry, and `ClientSession` correlates `safetyTargets` by `cmd_id` into `Confirm.targetContext` then clears on `safetyFinished`.

### Verification Plan

*   **Static Analysis & Lint:**
    *   `make ci-swift-lint` (verifies zero `@State` / `@SwiftUI.State` macro usage across `app/Sources` and `app/Tests`).
*   **Compilation/Build:**
    *   `swift build --package-path app` (builds `FreefallCore`, `FreefallClient`, `FreefallApp`, and `freefall-client`).
*   **Unit & Client Tests (Touched Components):**
    *   `app/scripts/test.sh --filter "CommandPreviewTests|ConfirmPillTests|FlightDispatchTests"` (targeted fast verification of new formatting, redaction, clamping, confirmation safety, and dispatch behavior).
    *   `app/scripts/test.sh` (full Swift test suite across `FreefallCoreTests`, `FreefallClientTests`, and `FreefallAppTests`).
*   **Offline Visual Smoke Check (`fake:demo` / `OverlayDemo`):**
    *   `swift run --package-path app freefall-client overlay-demo --sheet --seconds 2` and `--state all --mode drive --seconds 4` (verifies all four `ModeHalo` patterns, `LabelPill` command preview, and contextual `ConfirmPill` offline with zero API keys or screen egress).

--------------------------------------------------------------------------------

*Drafted with EGM*
