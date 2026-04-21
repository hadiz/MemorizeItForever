# MemorizeItForever — Modernization Plan

Live App Store app (id1352050968). A Leitner spaced-repetition tool for memorizing words/phrases.

## Current stack (legacy)

- UIKit, Storyboards, iOS 9 minimum
- Core Data via vendored `BaseLocalDataAccess.framework`, store file `SingleViewCoreData.sqlite`, model `MemorizeItForever.xcdatamodeld`
- Swinject DI
- CocoaPods (Swinject, SwinjectStoryboard, Firebase/MLVisionTextModel)
- Two Xcode projects in one workspace: `MemorizeItForever` (app) + `MemorizeItForeverCore` (framework with business + data layers)
- Core business logic: `MemorizeItForeverCore/MemorizeItForeverCore/BusinessLayer/Word Management/WordFlowManager.swift`

## Target stack

- **iOS 26 minimum** — no backwards-compat shims, use every modern API
- **SwiftUI** with Apple's iOS 26 design language (Liquid Glass, WWDC 2025)
- **`@Observable`** for state, Swift Concurrency with strict checking
- **SwiftData** for persistence
- Modern DI (environment values / `@Observable` services) — drop Swinject
- Drop CocoaPods; use Swift Package Manager

## Non-negotiables

- **User data must survive the update.** App is live; losing a user's memorized phrases is unacceptable. Any SwiftData schema shipped in v1 must be compatible with the existing Core Data store on first launch, OR ship a tested one-shot migration path.
- **Ship in slices.** Work proceeds one step at a time, each on its own branch off `main`, each small enough to review and ship independently.

## Working principles for this modernization

- **One step per session, one branch per step.** Do not attempt multi-step work in a single session. At the start of a session, confirm which step we're on before writing code.
- Branch naming: `modernize/<short-slug>` off `main`. Merge to `main` via PR when the step is done.
- Keep the legacy code building and runnable until the rewrite reaches feature parity. Do not delete legacy code mid-rewrite.
- Before writing any SwiftData `@Model`, cross-reference the existing `.xcdatamodeld` entities (attribute names, types, optionality, relationships) and preserve them exactly for v1. Schema refactors come in a later step.
- No new features during modernization. Parity first, improvements second.

## Decisions made

- 2026-04-21: Minimum iOS bumped to 26.
- 2026-04-21: `main` branch created from `Development` and set as GitHub default. `Development` kept (not deleted).
- 2026-04-21: **Rewrite layout** — new Xcode project in a new subfolder at the repo root, same bundle ID for App Store continuity. Legacy workspace preserved read-only on the `Development` branch. `main` carries only the new project.
- 2026-04-21: **Data migration** — SwiftData opens the existing Core Data SQLite directly. v1 `@Model` types must mirror `.xcdatamodeld` entities exactly (names, types, optionality, relationships). Schema refactors ship as SwiftData-native migrations in a later version.

## Step plan

18 steps, grouped into four phases. One branch per step (`modernize/<slug>` off `main`), one session per step.

**Phase 0 — Foundation**
- Step 0: Repo hygiene — `main` default branch. ✅
- Step 1: Document the Core Data schema — read `MemorizeItForever.xcdatamodeld` and write a spec the SwiftData models must mirror. No code changes.
- Step 2: New Xcode project. iOS 26, SwiftUI app lifecycle, SPM-only, bundle ID matches current app. Empty app builds green on `main`.
- Step 3: SwiftData schema mirroring — define `@Model` types from the step 1 spec. One-shot read-only verification opens the existing user store and confirms entity counts.

**Phase 1 — Business logic port**
- Step 4: Port `WordFlowManager` (Leitner engine) to an `@Observable` service/actor with Swift Testing coverage.
- Step 5: Port `SetService` / `WordService` / `DepotPhraseService` into the new architecture.

**Phase 2 — UI rebuild (feature parity, one screen per step)**
- Step 6: App shell + root navigation. `NavigationSplitView` on iPad, `NavigationStack` on iPhone. SwiftData container wired. Liquid Glass theming baseline.
- Step 7: Sets list — CRUD, default-set selection.
- Step 8: Phrases list for a set — CRUD on `Word`.
- Step 9: Review flow — the daily memorization session. The heart of the app.
- Step 10: Depot — bulk phrase intake, text-only for v1.
- Step 11: Settings — new-word count, colors, judge-myself, capitalization.
- Step 12: Walkthrough / first-run — iOS 26 idioms.

**Phase 3 — Ship prep**
- Step 13: Accessibility pass — Dynamic Type, VoiceOver, Reduce Motion.
- Step 14: Localization port — en/de/fr to String Catalogs.
- Step 15: OCR decision — VisionKit (built-in iOS 16+) replaces Firebase MLKit.
- Step 16: App Store assets — icon refresh, screenshots, metadata.
- Step 17: TestFlight beta — small cohort to confirm data migration on real user stores. **Gate to ship.**
- Step 18: Final cutover — delete legacy folders, App Store submission.

## Skills to use on this project

These four personal skills live under `~/.claude/skills/` and are mandatory context for all Swift work on this repo. **Invoke each of them at the start of every session** (via the Skill tool) before writing or reviewing any code — do not wait for keyword matches to trigger them.

- `swiftui-pro` — SwiftUI views, data flow, navigation, accessibility, HIG, performance, hygiene.
- `swiftdata-pro` — SwiftData models, predicates, CloudKit constraints, indexing, class inheritance.
- `swift-concurrency-pro` — actors, structured/unstructured tasks, cancellation, bridging, Swift 6.2 behavior.
- `swift-testing-pro` — Swift Testing conventions, async tests, XCTest migration.

Each skill's `SKILL.md` points to deeper `references/*.md` files in the same folder — consult them when a review step calls them out.

## How to start a session on this project

1. Read this file and the files it points to.
2. Invoke the four skills above.
3. Confirm with the user which step we're on and which branch.
4. Create the branch off `main` before editing.
5. Keep the scope tight to that one step.
