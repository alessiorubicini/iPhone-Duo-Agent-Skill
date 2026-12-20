# iPhone Duo API Status

Consult this ledger before producing Duo-specific code. It records evidence, not a reconstructed SDK.

## Status meanings

- **Shown** / **Named** — how a Tech Talk presented the spelling.
- **Documentation pending** — do not infer anything beyond the shown/stated evidence.
- **Verified API documentation** — confirmed against the linked Apple page.
- **Verified SDK interface** — read from SDK headers/interfaces; behavior is not implied.

## Verification baseline (2026-12-20)

- Shipping releases: Xcode 27.3 (27C47) and iOS 27.3 (24C69). [RN-XC273]
- **Verified on the shipping Xcode 27.3 (27C47):** the probe compiled, ungated calls to newer symbols failed with the listed versions, and a hinge UI test passed on the iOS 27.3 (24C64) iPhone Duo simulator.
- The interface comparison was made between Xcode 27.2 (27B48) and 27.3 beta 2 (27C5035i); every declaration it found as added is also present in 27C47.
- Probe target: Swift 6 mode, iOS 27.1 deployment, `#available` gates for newer symbols. No iOS 27.1 SDK was compared directly; 27.1 introduction versions come from availability annotations.
- Rows dated 2026-09-21 were first checked against beta documentation. "Compiled" below means the reference spelling type-checked in the probe.

## Newer than the 27.1 baseline

Gate these when the deployment target is lower. Versions are iOS.

| Symbol | iOS | Use and limits | Status |
|---|---|---|---|
| [`UIView.LayoutRegion.bar(onEdge:)`](https://developer.apple.com/documentation/uikit/uiview/layoutregion/bar(onedge:)-4937k) ([directional](https://developer.apple.com/documentation/uikit/uiview/layoutregion/bar(onedge:)-52kes)) | 27.2 | Default system bar extent, one edge per region. On 27.1 use `bar(onEdge:extent:)`. | Verified API documentation; compiled |
| [`toolbarTitleAlignment(_:)`](https://developer.apple.com/documentation/swiftui/view/toolbartitlealignment(_:)), [`ToolbarTitleAlignment`](https://developer.apple.com/documentation/swiftui/toolbartitlealignment) | 27.2 | `.automatic`, `.leading`, `.center`; override only when the automatic result is wrong. | Verified API documentation; compiled |
| [`toolbarContainerBehavior(_:)`](https://developer.apple.com/documentation/swiftui/view/toolbarcontainerbehavior(_:)) | 27.3 | `.local` keeps a container's toolbar in that container. | Verified API documentation; compiled |
| [`UINavigationController.barContainerBehavior`](https://developer.apple.com/documentation/uikit/uinavigationcontroller/barcontainerbehavior) / `UIBarContainerBehavior` | 27.3 | `.automatic` (default) or `.local`. | Verified API documentation; compiled |
| [`scrollGestureAxisLock(_:)`](https://developer.apple.com/documentation/swiftui/view/scrollgestureaxislock(_:)) | 27.3 | `.automatic`, `.directional`, `.disabled`; affects two-axis scroll views. Unavailable on tvOS. | Verified API documentation; compiled |
| [`XCUIDevice.hinge`](https://developer.apple.com/documentation/xcuiautomation/xcuidevice/hinge), [`XCUIHinge.angle`](https://developer.apple.com/documentation/xcuiautomation/xcuihinge) | Xcode 27.3 | UI-test hinge control; radians. No OS availability annotation in the header. | Verified API documentation; run on the 27.3 simulator |

Related, older: [`ToolbarContent.hidden(_:)`](https://developer.apple.com/documentation/swiftui/toolbarcontent/hidden(_:)) for conditional item visibility is iOS 26.4 (tvOS/watchOS 27.2); compiled.

## Layout and reserved regions

| Symbol/family | Talk evidence | Evidence limit | Status & Verification |
|---|---|---|---|
| `ReservedRegion`, `UIView.ReservedRegion` | Named as SwiftUI/UIKit APIs for custom UI outside the safe area. [TT-111461] | No declarations shown. | **Verified API documentation**<br>[SwiftUI](https://developer.apple.com/documentation/swiftui/reservedregion)<br>[UIKit](https://developer.apple.com/documentation/uikit/uiview/reservedregion)<br>Date: 2026-09-21 |
| `GeometryProxy.reservedRegions(kind:options:layoutDirectionBehavior:)` | Shown with `.division` and `.occlusion`. [TT-111463] | Return type and full signature not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/geometryproxy)<br>Date: 2026-09-21 |
| `UIView.reservedRegions(kind:options:)` | Shown with `.division`. [TT-111463] | Full signature and coordinate semantics not documented here. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/uikit/uiview/reservedregions(kind:options:))<br>Date: 2026-09-21 |
| Reserved-region `frame`, active/inactive state | `frame` mapping shown; behavior described. [TT-111463] | Exact types and observation semantics not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/reservedregion)<br>Date: 2026-09-21 |
| `ArrangementView` | SwiftUI primary/secondary builder usage shown. [TT-111463] | iOS 27.1. Compiled. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/arrangementview)<br>Date: 2026-09-21 |
| `arrangementViewStyle`, `.split`, `.split.axes(.horizontal)`, `.overlay` | Shown. [TT-111463] | Full style types and axis fallback contract not documented here. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/arrangementviewstyle)<br>Date: 2026-09-21 |
| `UIArrangementViewController` | Construction, `setViewController(_:for:)`, `updateArrangement(_:)`, and `state(for:)` shown. [TT-111463] | Full UIKit declarations/lifecycle not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/uikit/uiarrangementviewcontroller)<br>Date: 2026-09-21 |
| `UISplitArrangement` / `.split.axes(.horizontal)` | Type named and call spelling shown. [TT-111463] | Type relationships and overloads not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/uikit/uisplitarrangement)<br>Date: 2026-09-21 |

| `overlayArrangementZIndex` | Environment value shown. [TT-111463] | `Int` use compiled. | **Verified SDK interface**<br>Date: 2026-12-20 |
| [`ArrangementViewStyleConfiguration`](https://developer.apple.com/documentation/swiftui/arrangementviewstyleconfiguration) (`primary`, `secondary`) | Not in talks. | iOS 27.1. In 27.3, `Primary`/`Secondary` are `nonisolated` and no longer declare `Sendable` conformances (27.2: `@MainActor`, `Sendable`). Consume them inside `makeBody`; do not send them across isolation domains. Custom style compiled. | **Verified API documentation**<br>Date: 2026-12-20 |

## Navigation, bars, and presentations

| Symbol/family | Talk evidence | Evidence limit | Status & Verification |
|---|---|---|---|
| [`defaultTabBarPlacement(.sidebar)`](https://developer.apple.com/documentation/swiftui/view/defaulttabbarplacement(_:)) | SwiftUI use shown. [TT-111461] | iOS 27.0. For a `sidebarAdaptable` `TabView` where only one representation can show; documented as having no effect on iPadOS. Compiled. | **Verified API documentation**<br>Date: 2026-12-20 |
| [`sidebar.preferredPlacement`](https://developer.apple.com/documentation/uikit/uitabbarcontroller/sidebar-swift.class/preferredplacement) | UIKit use shown. [TT-111461] | iOS 27.0. Default `.automatic` resolves to the tab bar on iOS. Compiled. | **Verified API documentation**<br>Date: 2026-12-20 |
| `topBarPinnedTrailing`, `pinnedTrailingGroup`, `leadingItemGroups` | SwiftUI/UIKit use shown. [TT-111462] | Full placement/group declarations not shown. | **Verified API documentation**<br>[SwiftUI](https://developer.apple.com/documentation/swiftui/toolbaritemplacement/topbarpinnedtrailing)<br>[UIKit](https://developer.apple.com/documentation/uikit/uinavigationitem/pinnedtrailinggroup)<br>Date: 2026-09-21 |
| `axisBehavior`, `.horizontalOnly`, `.verticalPreferred` | SwiftUI/UIKit toolbar-item use shown. [TT-111462] | Complete behavior enum/defaults not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/toolbarcontent/axisbehavior(_:))<br>Date: 2026-09-21 |
| `toolbarVerticalEdge`, `traitCollection.verticalBarEdge` | SwiftUI environment/UIKit trait use shown. [TT-111462] | Value types and cases not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/environmentvalues/toolbarverticaledge)<br>Date: 2026-09-21 |
| [`toolbarVerticalCompressionBehavior(_:)`](https://developer.apple.com/documentation/swiftui/view/toolbarverticalcompressionbehavior(_:)) | SwiftUI use shown. [TT-111462] | iOS 27.1. `.automatic` (prefers the tab bar), `.prefersTabBar`, `.prefersToolbarItems`. Compiled. | **Verified API documentation**<br>Date: 2026-12-20 |
| [`verticalBarCompressionBehavior`](https://developer.apple.com/documentation/uikit/uinavigationitem/verticalbarcompressionbehavior) | UIKit use shown. [TT-111462] | iOS 27.1. Default `.automatic`. Compiled. | **Verified API documentation**<br>Date: 2026-12-20 |
| `ToolbarOverflowMenu` | SwiftUI builder use shown. [TT-111462] | Declaration and containment rules not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/toolbaroverflowmenu)<br>Date: 2026-09-21 |
| `navigationItem.additionalOverflowItems` | UIKit assignment with `UIDeferredMenuElement` shown. [TT-111462] | Complete property contract not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/uikit/uinavigationitem/additionaloverflowitems)<br>Date: 2026-09-21 |
| `visibilityPriority` | SwiftUI/UIKit `.high` use shown. [TT-111462] | Priority type and custom values not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/toolbarcontent/visibilitypriority(_:))<br>Date: 2026-09-21 |
| `toolbarVerticalBehavior(.disabled)` | SwiftUI use shown. [TT-111462] | Full behavior type not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/view/toolbarverticalbehavior(_:))<br>Date: 2026-09-21 |
| `preferredVerticalBarBehavior` / `UIVerticalBarBehavior` | UIKit override shown returning `.disabled`. [TT-111462] | Availability and other cases not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/uikit/uiviewcontroller/preferredverticalbarbehavior)<br>Date: 2026-09-21 |

## Displays, scenes, and hinge

| Symbol/family | Talk evidence | Evidence limit | Status & Verification |
|---|---|---|---|
| `onHingeChange` | SwiftUI modifier shown with previous/current context. [TT-111464] | `DeviceHingeContext.hinge`, [`DeviceHinge`](https://developer.apple.com/documentation/swiftui/devicehinge) `angle`/`status`; iOS 27.1. Compiled and observed on the simulator. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/view/onhingechange(perform:))<br>Date: 2026-09-21 |
| `UIHingeInteraction` | Named as UIKit counterpart. [TT-111464] | iOS 27.1. Handler receives an [`Update`](https://developer.apple.com/documentation/uikit/uihingeinteraction/update) with optional [`UIHinge`](https://developer.apple.com/documentation/uikit/uihinge). Compiled. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/uikit/uihingeinteraction)<br>Date: 2026-09-21 |
| [`UIWindowScene.ActivationAction`](https://developer.apple.com/documentation/uikit/uiwindowscene/activationaction) | Named as hiding itself when new windows are unavailable. [TT-111464] | iOS 15.0 `UIAction` subclass. Construction compiled; hiding behavior on Duo not exercised. | **Verified API documentation**<br>Date: 2026-12-20 |
| `sceneAccessory` | SwiftUI modifier shown. [TT-111464] | General accessory protocol/type system not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/view/sceneaccessory(content:))<br>Date: 2026-09-21 |
| `CameraCaptureAccessory` | Shown with content, `isEnabled:` binding, and `onAvailabilityChange`. [TT-111464] | Full declaration, callback type, and availability contract not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/cameracaptureaccessory)<br>Date: 2026-09-21 |

## Camera

| Symbol/family | Talk evidence | Evidence limit | Status & Verification |
|---|---|---|---|
| `.builtInOuterUltraWideCamera`, `.builtInInnerUltraWideCamera` | Names shown in direction-coordinator setup and described for physical-camera access. [TT-111465] | Discovery combinations and availability declarations not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/avfoundation/avcapturedevice/devicetype)<br>Date: 2026-09-21 |
| `AVCaptureDeviceDirectionCoordinator` | Initializer use shown with `view`, device types, and change handler; Apple states it is in AVKit. [TT-111465] | Full declaration, map types, lifecycle, and error contract not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/avkit/avcapturedevicedirectioncoordinator)<br>Date: 2026-09-21 |
| `AVCaptureDeviceDescriptor` | Named as main-actor-safe and sendable, suitable for transfer to a camera actor. [TT-111465] | Declaration and device-construction API not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/avkit/avcapturedevicedescriptor)<br>Date: 2026-09-21 |
| `AVCaptureDevice.dynamicAspectRatio` | Property shape shown as `AVCaptureDevice.AspectRatio?`. [TT-111465] | Selection/mutation API and supported values not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/avfoundation/avcapturedevice/dynamicaspectratio)<br>Date: 2026-09-21 |
| `AVCapturePhotoOutput.isCameraSensorOrientationCompensationEnabled` | Boolean property shape shown. [TT-111465] | Availability and interaction with specific rotation APIs not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/avfoundation/avcapturephotooutput/iscamerasensororientationcompensationenabled)<br>Date: 2026-09-21 |

## Existing APIs with stated Duo behavior

These names are not necessarily new in iOS 27.1, but their Duo behavior is part of the talks. Verify current Apple documentation before changing code around them.

| API | Duo-specific talk evidence |
|---|---|
| SwiftUI size-class environment / UIKit trait collection | Outer/inner size-class combinations and use as layout inputs. [TT-111461] |
| `window?.windowScene?.screen` | Recommended over `UIScreen.main` when screen access is unavoidable. [TT-111461] |
| `ConcentricRectangle`, `UICornerConfiguration` | iOS 26 concentricity APIs stated to support Duo screen shapes. [TT-111461] |
| `NavigationSplitView`, `UISplitViewController`, `TabView`, `UITabBarController` | Stated to adapt across Duo poses/configurations. [TT-111461] |
| Toolbar cancellation placement and UIKit back-item grouping | Ordering guidance shown. [TT-111462] |
| Badge APIs | iOS 26 APIs recommended for symbol-compatible count representation. [TT-111462] |
| `AVCaptureVideoPreviewLayer.videoGravity` | Recommended for preview composition. [TT-111465] |
| Camera rotation coordinator | Recommended for cross-display upright preview/capture; exact type not named in transcript. [TT-111465] |

## Safe code-use rule

Verified rows may be used directly within their listed availability. Verification covers declarations, not undocumented defaults, delivery timing, or fold-specific behavior. For anything **Documentation pending**, label it transcript-derived and do not fabricate a compile-ready wrapper.

Still unverified: Virtual Front Camera discovery constant, camera rotation coordinator integration, `AVCaptureDeviceDescriptor` construction, `dynamicAspectRatio` selection, and all camera hardware behavior.
