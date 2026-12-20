# API Reference Maintenance Roadmap

The task-oriented structure is stable. New SDK releases add evidence to it, not a new taxonomy.

## Current state

- Baseline: iOS/Xcode 27.3; Duo APIs start at iOS 27.1.
- `iphone-duo-agent-skill/references/api-status.md` is the single inventory, including availability and compile evidence.
- Task references hold decision rules; `source-map.md` holds talk and release-note identity.

## Open verification

- Recheck `simctl`/`devicectl` hinge commands on new Xcode releases.
- Exercise `RenderPreview` Duo variants and `XCUIHinge` on a 27.1/27.2 runtime, and on hardware.
- Camera behavior, Virtual Front Camera discovery, and rotation integration.
- Interaction of `.local` toolbar containers with vertical bars.
- Duo accessibility on hardware.

## Publication workflow

Run `.agents/skills/update-iphone-duo-apis/SKILL.md` for each new SDK or release-note set. Published documentation and released SDKs outrank transcripts for declarations; keep a short discrepancy note when they differ.
