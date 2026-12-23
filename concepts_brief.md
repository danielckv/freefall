# Freefall UI Improvements

* **Author:** Daniel Chernenkov
* **Date:** 2026-12-22

> [!IMPORTANT]
> **LOCAL AGENT PREFLIGHT: CODE SCAN REQUIRED BEFORE ANY OTHER STEP**
> This file was written in a web chat with no repository access. Before you
> draft, review, plan, or edit anything, you MUST:
> 1. For every row below, find and read the associated code: definitions, call
>    sites, tests, config and build files. Use symbol/AST search and grep, not
>    filename guessing. Follow the call graph one level up and one level down.
> 2. Understand it before judging the claim: current behaviour, public
>    interface, invariants, ownership/lifetimes, concurrency and error paths,
>    and who depends on it.
> 3. Fill the Verdict column: `CONFIRMED`, `CONTRADICTED`, or `NOT FOUND`, each
>    with `path:line` evidence and one sentence on what the code actually does.
> 4. If any row is `CONTRADICTED` or `NOT FOUND`, stop and report to the author
>    before continuing. Do not silently adapt the plan to the code.
> 5. Only when every row has a verdict, continue with the next EGM step.

| # | Unverified claim | Scan scope (paths, symbols, patterns) | Must understand | Verdict (`path:line`) |
| :-- | :-- | :-- | :-- | :-- |
| U1 | `app/` contains a native Swift/SwiftUI macOS menu-bar app (onboarding, settings, answer cards, on-screen companion overlay, `⌃Space` push-to-talk) | `app/**`, SwiftUI `App`/`MenuBarExtra`/`Window`/`NSWindow` definitions | Exact view hierarchy, state management, overlay window lifecycle, and build setup | `CONFIRMED` (`app/Package.swift:39-74`, `app/Sources/FreefallApp/main.swift:21-122,420-464`, `app/Sources/FreefallClient/UI/Overlay.swift:9-26,221-248`, `app/Sources/FreefallCore/Shortcuts.swift:59-64,166-169`): Native Swift/SwiftUI macOS 14+ menu-bar app (AppKit `NSApplicationDelegate` + `NSStatusItem` + `NSPopover`/`NSPanel`, not SwiftUI `MenuBarExtra`) with onboarding, settings, popover/answer cards, floating overlay panels, and Carbon `⌃Space` push-to-talk (falling back to `⌃⇧Space` if macOS holds `⌃Space`). |
| U2 | `src/freefall/` is the local Python 3.11+ brain daemon that emits `readiness.json` and streams planner/decision/safety-gate events | `src/freefall/**`, `rg "readiness.json"`, event emission call sites | Schema of `readiness.json`, streaming event format, and how errors/denials reach the client | `CONTRADICTED` (`pyproject.toml:11`, `app/Sources/FreefallCore/InputReadiness.swift:177-192`, `app/Sources/FreefallApp/AppState.swift:700-722`, `src/freefall/app_status.py:6-10,39-50`, `src/freefall/server/dispatch.py:180-202,531-543`): `src/freefall/` is a Python `>=3.11` brain streaming WebSocket planner/safety/confirm events, but it does not emit `readiness.json`; the macOS Swift app writes `readiness.json` and `src/freefall/app_status.py` only reads it for `freefall doctor`. |
| U3 | `protocol/` defines the shared IPC/wire contract between the Python brain and native clients | `protocol/**`, client/server serialization imports | Whether current message types already carry safety-gate reasons, active mode, and pending command text | `CONFIRMED` (`protocol/freefall-protocol.v1.json:1-119,389-459`, `protocol/README.md:3-43`): Defines the v1 WebSocket JSON Schema (`additionalProperties: false`) validated across Python, Swift, and Rust (`make test-protocol`); `SafetyEvent` carries `outcome`/`reason`/`target` and `WireCommand` carries `line`/`mode`, while `ConfirmRequest` carries only a flat `summary` string and `LabelUpdated` carries coarse state labels. |
| U4 | `clients/` contains Windows (unsigned MSI) and Linux (x86_64 AppImage) preview UI clients with consent-before-first-frame dialogs | `clients/**` | Tech stack, shared vs. duplicated UI logic, and whether UI changes must stay in sync across platforms | `CONTRADICTED` (`clients/Cargo.toml:7-9`, `clients/core/src/runner.rs:1-12,71-73`, `clients/core/src/consent.rs:59-120`, `clients/windows/src/lib.rs:62-81`, `clients/README.md:34-37,112-122`): `clients/` contains headless Rust CLI binaries (`freefall-windows`, `freefall-linux`, plus `clients/brain/` crates), not GUI preview clients; consent is a terminal stderr/stdin prompt (`Gate::terminal`), Drive mode is refused, drawing is unimplemented, and every `confirm.request` is denied. |
| U5 | `BENCHMARKS.md` contains public benchmark and safety-check metadata suitable for display in a model selector | `BENCHMARKS.md`, model selection code in `app/` and `src/freefall/` | Actual file format, fields available, and how default model selection reads or hardcodes it | `CONTRADICTED` (`BENCHMARKS.md:1-25`, `Makefile:305`, `src/freefall/model_picks.json:1-127`, `src/freefall/first_model.py:70-153`, `app/Sources/FreefallCore/ModelPicks.swift:8-164`, `app/Sources/FreefallApp/SettingsView.swift:187`, `app/Sources/FreefallApp/AppState+FirstModel.swift:93-114`): `BENCHMARKS.md` is a rendered Markdown report rather than code-consumed metadata; structured data lives in `src/freefall/model_picks.json` (only 3 models across 2 of 6 providers measured so far), which both Python and the macOS app already read and display (`ModelPicksNote`). |

## Overview

`walidboulanouar/freefall` (v0.3.0, 17 Dec 2026) is a voice and screen agent with a native macOS Swift/SwiftUI app (`app/` `[⚠️ UNVERIFIED: U1]`), a local Python brain (`src/freefall/` `[⚠️ UNVERIFIED: U2]`), a shared protocol (`protocol/` `[⚠️ UNVERIFIED: U3]`), and Windows/Linux preview clients (`clients/` `[⚠️ UNVERIFIED: U4]`). The author wants to improve the UI to fit personal needs; this brief captures the five UI surfaces and candidate improvements identified from the README review before the local agent reconciles against the actual codebase.

## Analysis

> Source: exported from a web chat with no repository access. Goldfish review:
> **not run** (single-context Elephant self-critique only). Run `/egm:egm-review`
> on the design before implementation.

* **Contrarian / YAGNI:** Keep UI changes decoupled from brain logic by modifying `app/` `[⚠️ UNVERIFIED: U1]` and/or `clients/` `[⚠️ UNVERIFIED: U4]` strictly over `protocol/` `[⚠️ UNVERIFIED: U3]`. Only extend `protocol/` if the UI genuinely lacks required fields (such as safety-gate denial reasons or live pending command text).
* **UX & Developer Ergonomics:** Five UI surfaces were identified from the README as friction points:
  1. *Onboarding & permission funnel* — `readiness.json` `[⚠️ UNVERIFIED: U2]` errors surface reactively on the answer card; Screen Recording requires Quit & Reopen. Candidate: persistent live checklist/status pill with deep links to exact System Settings panes and distinct states for missing permission vs. stopped brain.
  2. *On-screen companion overlay & Draw on Screen* — During fast streaming execution, intent vs. action needs clarity. Candidate: color-coded halo/cursor states per mode (`Dry-run`, `Background`, `Drive`, `Guide`), live pending command preview beside the cursor, and a floating Stop/Pause pill alongside `Esc` twice.
  3. *Menu-bar popover & answer cards* — Plain answer cards hide the two-tier loop (Planner + Decision model + Safety gate). Candidate: collapsible trace/timeline (`Listening -> Deciding -> Planning -> Safety Check -> Executing`).
  4. *Mode switcher & model config* — Candidate: segmented mode switcher directly in the popover and benchmark/safety badges in the model selector backed by `BENCHMARKS.md` `[⚠️ UNVERIFIED: U5]`.
  5. *Safety gate & consent prompts* — Candidate: show exact target coordinates/app and proposed command with keyboard-accessible `Approve` / `Deny` / `Always Allow in Dry-Run`.
* **Long-Term Tech Debt & Maintenance:** Using the scripted `Demo` provider (`fake:demo`) lets the author iterate on UI states, overlays, and answer cards locally without API cost or screen data leaving the machine.

**Unverified assumptions about the codebase:** listed in the Local Agent Preflight table at the top (`U1`–`U5`); cite them here by ID only.

**Accepted risks:**

* None explicitly accepted in chat.

## Goals vs. Non-Goals

* **In-Scope Goals:**
  * Review and improve the Freefall UI across the chosen surface(s) after verifying `app/` `[⚠️ UNVERIFIED: U1]` and `protocol/` `[⚠️ UNVERIFIED: U3]`.
  * Preserve separation between UI clients and the Python brain (`src/freefall/` `[⚠️ UNVERIFIED: U2]`).
* **Out-of-Scope Non-Goals:**
  * Rewriting the Python planner/decision/executor loop (`src/freefall/` `[⚠️ UNVERIFIED: U2]`) beyond any minimal `protocol/` `[⚠️ UNVERIFIED: U3]` payload additions required by the UI.

## Alternatives Weighed

* None rejected in chat yet; the author has not narrowed down which of the five UI improvements to build or skip.

## Key Decisions & Staging for Next Steps

1. **Decided:** Keep UI changes inside `app/` / `clients/` communicating strictly over `protocol/`, extending `protocol/` first if richer state is needed — because it avoids coupling UI code to Python brain internals.
2. **Decided:** Use the offline scripted `Demo` provider (`fake:demo`) during local UI iteration — because it avoids API charges and screen capture egress.
3. **Open (author must decide in /egm-draft):** Which target client is in scope? — options:
   (a) macOS SwiftUI `app/` only (`make app && open app/build/Freefall.app`; smallest blast radius, leaves preview clients untouched)
   (b) Windows/Linux `clients/` only (addresses preview consent/UI gaps; does not improve macOS daily driver)
   (c) Both `app/` and `clients/` (keeps cross-platform UX consistent; requires coordinated `protocol/` changes and double UI implementation)
4. **Open (author must decide in /egm-draft):** Which of the 5 UI surfaces to prioritize first? — options:
   (a) Onboarding / `readiness.json` live status pill
   (b) On-screen companion overlay + floating Stop/Pause pill + mode halos
   (c) Menu-bar popover segmented mode switcher + collapsible answer-card trace
5. **Open (author must decide in /egm-draft):** Does the chosen UI change require extending `protocol/` `[⚠️ UNVERIFIED: U3]`? — options:
   (a) UI-only refactor using existing events (lowest risk, fastest to ship)
   (b) Additive `protocol/` fields for trace state, safety-gate reason, and pending command (enables richer UX; requires brain + client sync and backward compatibility check)