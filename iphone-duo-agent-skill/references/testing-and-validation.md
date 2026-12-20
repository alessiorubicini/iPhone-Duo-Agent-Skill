# Testing and Validation

Validation must cover continuous transitions, not only representative screenshots. Use Device Hub with the iPhone Duo simulator as described by Apple, and keep build/static evidence separate from observed runtime behavior. [TT-111461]

## Evidence levels

Report each level independently:

1. **Static review:** code paths, container ownership, state lifetime, constraints, API spellings, and unsupported assumptions inspected.
2. **Build/type-check:** target compiled against the selected SDK. This does not prove pose behavior.
3. **Runtime configuration:** a named display/orientation/multitasking state launched and inspected.
4. **Transition:** the app observed while opening, closing, rotating, folding, resizing, moving between displays, or changing accessory/camera availability.
5. **Accessibility:** assistive setting/technology tested in named configurations.
6. **Camera:** capture session, direction, mirroring, aspect ratio, rotation, and accessory behavior exercised on supported simulator/device capability.

Never summarize a build as “tested on iPhone Duo.” State exactly which levels were completed.

## Automated pose testing (Xcode 27.3+)

`XCUIDevice.shared.hinge` is `nil` on devices without a hinge. Set `XCUIHinge.angle` in **radians**; `0` closes and `.pi` fully opens. Setting it can move the app between displays. Works from XCTest or Swift Testing UI tests. ([Apple](https://developer.apple.com/documentation/xcuiautomation/xcuidevice/hinge), [RN-XC273])

```swift
import Testing
import XCUIAutomation

@Suite(.serialized) @MainActor struct PoseTests {
    @Test func draftSurvivesFolding() throws {
        let app = XCUIApplication()
        app.launch()
        let hinge = try #require(XCUIDevice.shared.hinge, "Needs iPhone Duo")
        let start = hinge.angle
        defer { hinge.angle = start }

        // Put the app in a known task state, then:
        for angle in [CGFloat.pi, .pi / 2, 0, .pi] {
            hinge.angle = angle
            // Wait for, then assert, task state and control reachability.
        }
    }
}
```

Rules:

- Serialize pose tests and restore the starting angle; the device is shared state.
- Do not assume the app reports the driver's value. In a 27.3 (27C47) simulator run, the driver read back exactly what it set, while the app saw about 87° for `.pi / 2` and 137° for `.pi * 0.75`, both partially open. Use tolerances.
- Assert app-visible outcomes. Apple's header notes that reading the angle does not tell you which layout the app uses.
- On physical devices, programmatically opening a closed hinge is unsupported and fails the test (`XCUIHinge.h`).
- `XCUIHinge` controls the angle only. Set rotation with `XCUIDevice.shared.orientation`, and confirm by observation which posture (book or tabletop) results.
- The `#require` above fails on devices without a hinge; run pose suites only on iPhone Duo destinations.
- Behavior on runtimes older than 27.3 is unverified; one attempt on a 27.2 simulator recorded test issues that were not diagnosed.

## Previews and RenderPreview MCP

Previews give layout evidence only, not transition or runtime evidence.

- Xcode 27.3 adds an iPhone Duo category to the canvas device picker and fixes preview rendering on Duo. [RN-XC273]
- The `RenderPreview` MCP tool can select child and multi-select variants such as Inner Display Partially Open, and records applied overrides in snapshot metadata. [RN-XC273] It lists render destinations and accepts a chosen one since Xcode 27.2. [RN-XC272]
- Call it once, read `supportedOverrides`, then pass only returned values in `previewVariantOverrides` and `preferredRenderDestination`. Do not guess variant names.
- An unmatched destination falls back to an automatic one and adds to `errors`; check it before claiming a Duo render.

## Known tooling limits

Listed as known issues in Xcode 27.2 and not listed as resolved in 27.3 notes: [RN-XC272, RN-XC273]

- **VoiceOver, Accessibility Inspector, and other accessibility tools cannot convey iPhone Duo screen content within Device Hub.** Do not report Duo accessibility as passed from Device Hub; use a physical device or mark it not run.
- Duo screenshots and recordings might be black for a few minutes after boot. Check artifacts before citing them.
- Modifier keys might stop working after switching between Duo displays; click the visible screen.

## Agent-accessible Device Hub validation

Inspect the capabilities available to the current agent before runtime validation. Do not require a particular tool name or assume a visible Device Hub control is agent-callable.

Capability classes:

1. **App interaction:** tap, swipe, type, and inspect UI or accessibility hierarchy.
2. **Device configuration:** orientation, appearance, text size, locale, keyboard, multitasking.
3. **Duo pose transition:** `XCUIHinge` from a UI test (verified), or a manual Device Hub action.

No hinge command was found in `simctl` or `devicectl` help in Xcode 27.3 beta 2 (not rechecked on 27C47); `devicectl` offers orientation control, which is not a fold. Do not treat resizing, rotation, or screen-geometry mutation as proof of a fold transition.

If a required pose or multitasking control is not agent-accessible:

- request the exact manual Device Hub action;
- continue observation after the user performs it;
- mark it **manually initiated**;
- otherwise leave the case **not run** and bound the risk.

When practical, leave the device at the most diagnostic final checkpoint.

## Minimum configuration matrix

Select rows relevant to the feature. “Not applicable” requires a reason.

| Configuration | Primary risks |
|---|---|
| Outer portrait | Wider/shorter compact-width composition; side controls; asymmetric insets |
| Outer landscape | Compact width and height; severe vertical-bar overflow; safe-area side changes |
| Inner landscape, flat | Regular-width information density; side controls; over-stretched compact layout |
| Inner portrait, flat | Regular-width layout with horizontal bars; hierarchy parity |
| Partially folded, book-like | Division region; readability through curve; displacement; contextual continuity |
| Partially folded, tabletop | Upper visibility/lower reachability; stable control targets |
| Split View, app on left | Vertical controls can occupy left outer edge; asymmetric margins/insets |
| Split View, app on right | Mirrored content constraints without assuming hardware bar mirroring |
| Pinned Picture in Picture | Continuous vertical resize; toolbar/tab compression |
| Keyboard visible | Reduced vertical bar capacity; search/input context; accessory-bar ownership |
| Camera/occlusion active | Active occlusion region; viewfinder/control visibility |
| Scene accessory available/unavailable | Toggle truthfulness; supplementary UI lifetime; main-scene continuity |
| Multiple app scenes | Independent navigation/focus; shared document/domain state correctness |

Apple instructs developers to use Device Hub controls to open, close, rotate, and fold the Duo simulator. For Split View, begin on the inner display and drag the app by the home indicator to each side. [TT-111461]

## Transition tests

Test state during the transition, not only before and after:

- Start an active task, then open and close the device.
- Rotate in each display context supported by the app.
- Move between flat and partially folded states while scrolling and while a contextual presentation is open.
- Enter/exit Split View on both sides.
- Present/dismiss keyboard and Picture in Picture while bars are near capacity.
- Activate/deactivate the relevant camera occlusion.
- Enable/disable a scene accessory, then cause system availability to change.
- For camera apps, change display relationship while preview/capture state is configured.

Watch for duplicate state, lost selection/draft, jumpy or separated contextual UI, inaccessible controls, transient overlap, stale overflow, wrong focus, and incorrect camera direction/mirroring.

## Layout assertions

- Foreground controls remain within safe or explicitly reserved-region-aware placement.
- Full-bleed background remains continuous without dragging interactive descendants outside safe placement.
- Opposite insets are measured independently.
- Continuous scrolling content does not jump between regions.
- Related displaced elements preserve proximity and relationship.
- Split arrangements keep both views unobscured; overlay arrangements preserve the intended foreground/background relationship.
- No pose reveals a feature unavailable elsewhere.
- Large regular-width layout adds useful structure instead of blank stretching.

## Navigation and bar assertions

- System containers own the bars.
- Horizontal and vertical forms retain action identity, order, title, and enabled state.
- Custom views fit the vertical fixed-width form or intentionally remain horizontal.
- Primary actions/status remain visible according to assigned priorities.
- Overflow contains the correct actions in stable semantic groups.
- Ellipsis represents overflow only.
- RTL content adaptation does not manually move the hardware-aligned vertical bar.
- Sheets and other presentations avoid the fold without losing dismissal/action controls.

## Accessibility matrix

At minimum, repeat critical compact and regular configurations with:

- Largest supported Dynamic Type/accessibility text sizes
- Reduced Transparency (especially vertical bars/custom items)
- VoiceOver traversal through reflowed content, presentations, and overflow
- Switch Control or Voice Control for displaced/tabletop controls when relevant
- Reduce Motion for hinge-driven effects
- Right-to-left localization for safe-area content and bar/item ordering

General accessibility settings are established platform validation, not new Duo behavior. The Duo-specific risk is the interaction between those settings and reflow, fold avoidance, vertical bars, and multi-display state.

## Camera matrix

For camera features, record the selected strategy and verify:

- Virtual Front Camera switches while preserving common-format operation, if selected
- Individual physical cameras reselect/reconfigure on direction changes
- Direction result is relative to each visible view
- Preview mirroring follows actual direction, including rear camera facing the person
- Preview gravity/aspect ratio avoids distortion and leaves controls usable
- Preview and capture remain upright across rotation and display movement
- Camera occlusion does not hide essential controls/content
- Camera capture accessory appears only under supported system conditions and its toggle disables when unavailable
- Failure/reconfiguration states are visible and recoverable using the app's existing error model

The simulator may not validate every physical camera capability. State any hardware-only gap explicitly.

## Reproducible validation artifacts

For every runtime claim, retain enough information for another developer or agent to reach and inspect the same state. Prefer deterministic local fixtures and non-sensitive data.

Record:

- source revision and build identity;
- Xcode, SDK, runtime, and run destination;
- fixture, launch arguments, account/data assumptions, and initial app state;
- exact matrix row, pose, orientation, multitasking position, and relevant accessibility settings;
- ordered actions from launch to the checkpoint;
- who initiated each device transition: agent, user, or test automation;
- assertion result and observed defect, if any;
- artifact paths and any capture limitation.

Use the evidence appropriate to the claim:

- screenshots for stable configuration checkpoints;
- video for opening, closing, folding, rotating, resizing, display movement, or other continuous behavior;
- UI/accessibility hierarchy snapshots for element identity, state, traversal, or focus claims;
- bounded logs for state, scene, camera, or reconfiguration behavior that pixels cannot establish.

Do not require every artifact type for every case. Do require an inspectable artifact for a claim marked **observed** when the environment provides capture capability. A screenshot proves only its captured frame; it does not prove the preceding transition or make an undocumented pose reproducible.

## API verification gate

- [ ] Compile against the shipping SDK, with a compile phase that actually ran
- [ ] Gate symbols newer than the deployment target
- [ ] Compare unfamiliar symbols with `api-status.md` and current Apple documentation
- [ ] Label anything **Documentation pending** as such
- [ ] Record Xcode build and beta/release state in `api-status.md`

## Reporting template

```text
Static review: passed/failed — scope
Build: passed/failed/not run — SDK, destination, command
Runtime capabilities: available/unavailable — interaction, configuration, Duo pose, capture
Runtime configurations: observed/not run — exact matrix rows and reproduction record
Transitions: observed/manually initiated/not run — exact transitions
Accessibility: observed/not run — settings and rows
Camera: observed/not run/not applicable — simulator/device limits
Artifacts: paths/unavailable — screenshots, video, hierarchy, logs
Final inspection state: retained/unavailable — exact checkpoint
Pose automation: XCUIHinge/manual/not run — Xcode build, runtime
API documentation: verified/pending — symbols and sources
Remaining risk: bounded list
```

## Related references

- Adaptive assertions: `adaptive-layouts.md`
- Fold/arrangement assertions: `reserved-regions-and-arrangements.md`
- Bar assertions: `navigation-bars-and-presentations.md`
- Scene/hinge/accessory assertions: `displays-scenes-and-hinge.md`
- Camera assertions: `camera-experiences.md`
