---
name: update-iphone-duo-apis
description: Refresh iPhone Duo API evidence after a new Apple SDK, documentation update, or release notes, by comparing SDK interfaces and updating the local operational references. Network access and repository write access required.
---

# Update iPhone Duo APIs

## Scope

Refresh API evidence without replacing the task-oriented structure of `iphone-duo-agent-skill/references/`. Apple documentation and released SDKs outrank transcripts for declarations and availability; the six checked-in Tech Talks remain the source for design rationale.

Read `references/scan-manifest.md` before browsing.

## Workflow

1. Read `../../../iphone-duo-agent-skill/references/api-status.md`: note the baseline and every open gap.
2. Record exact builds (`xcodebuild -version` per installed Xcode). Check Apple's releases page to see whether the newest installed Xcode is the shipping build. Ask before downloading or installing one.
3. Diff public interfaces between the previous and new SDK: `*.swiftinterface` and headers for SwiftUI, SwiftUICore, UIKit, AVKit, AVFoundation, plus `XCUIAutomation` headers under `Platforms/iPhoneOS.platform/Developer/Library/Frameworks`. Include changed availability and conformances, not only new names.
4. Read release notes for every intermediate Xcode and iOS version: new features, resolved issues, known issues. Raw page data is at `https://developer.apple.com/tutorials/data/documentation/<path>.json`.
5. For each relevant symbol, verify declaration, availability, and documented semantics on its Apple page. Do not use search snippets or third-party mirrors. Leave unresolved fields pending.
6. Compile the reference snippets and new symbols with the lowest supported Duo deployment target (27.1) and `#available` gates. Confirm the compiler actually built each file (`SwiftCompile` lines), and that an ungated probe fails with the expected versions.
7. Where a Duo simulator is available, run a UI test that drives `XCUIDevice.shared.hinge` and record what was observed.
8. Update the owning task reference; keep the inventory in `api-status.md`. Update router, coverage, or glossary files only if they changed materially.
9. Run `python3 scripts/validate.py` and review the diff for unsupported claims.

## Required status record

Per symbol family in `api-status.md`: status, canonical URL or SDK header, date, minimum iOS, Xcode build used to compile, and remaining unknowns. Split rows when evidence differs.

## Stop conditions

- No authoritative declaration: remain pending.
- Only beta toolchain available: name the exact build and do not present results as shipping verification.
- Compiles but behavior undocumented: record compile evidence, keep the behavior claim pending.
- Documentation contradicts SDK or transcript: record the discrepancy; do not reconcile by inference.
- A release-note known issue not listed as resolved: report it as "not listed as resolved", not as confirmed present.

## Validation

- `scripts/validate.py` passes
- Skill passes `skill-creator/scripts/quick_validate.py` when available
- Every new Duo claim is traceable
- Six-talk coverage remains intact
