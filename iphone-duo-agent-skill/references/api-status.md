# iOS 27.1 API Status

Consult this ledger before producing Duo-specific code. Entries marked **Documentation pending** have not been verified against the iOS 27.1 API reference. Entries marked **Verified API documentation** have been confirmed.

This file records evidence, not a reconstructed SDK. Ellipses in snippets intentionally preserve unknown implementation detail.

## Status meanings

- **Shown** — Apple displayed the spelling in a code snippet.
- **Named** — Apple stated the API name or concept without enough syntax to reconstruct a declaration.
- **Documentation pending** — do not infer anything beyond the shown/stated evidence.
- **Verified API documentation** — reserved for future updates with a canonical Apple documentation URL and verification date.

## Layout and reserved regions

| Symbol/family | Talk evidence | Evidence limit | Status & Verification |
|---|---|---|---|
| `ReservedRegion`, `UIView.ReservedRegion` | Named as SwiftUI/UIKit APIs for custom UI outside the safe area. [TT-111461] | No declarations shown. | **Verified API documentation**<br>[SwiftUI](https://developer.apple.com/documentation/swiftui/reservedregion)<br>[UIKit](https://developer.apple.com/documentation/uikit/uiview/reservedregion)<br>Date: 2026-09-21 |
| `GeometryProxy.reservedRegions(kind:options:layoutDirectionBehavior:)` | Shown with `.division` and `.occlusion`. [TT-111463] | Return type and full signature not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/geometryproxy)<br>Date: 2026-09-21 |
| `UIView.reservedRegions(kind:options:)` | Shown with `.division`. [TT-111463] | Full signature and coordinate semantics not documented here. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/uikit/uiview/reservedregions(kind:options:))<br>Date: 2026-09-21 |
| Reserved-region `frame`, active/inactive state | `frame` mapping shown; behavior described. [TT-111463] | Exact types and observation semantics not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/reservedregion)<br>Date: 2026-09-21 |
| `ArrangementView` | SwiftUI primary/secondary builder usage shown. [TT-111463] | Generic declaration and availability not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/arrangementview)<br>Date: 2026-09-21 |
| `arrangementViewStyle`, `.split`, `.split.axes(.horizontal)`, `.overlay` | Shown. [TT-111463] | Full style types and axis fallback contract not documented here. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/arrangementviewstyle)<br>Date: 2026-09-21 |
| `UIArrangementViewController` | Construction, `setViewController(_:for:)`, `updateArrangement(_:)`, and `state(for:)` shown. [TT-111463] | Full UIKit declarations/lifecycle not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/uikit/uiarrangementviewcontroller)<br>Date: 2026-09-21 |
| `UISplitArrangement` / `.split.axes(.horizontal)` | Type named and call spelling shown. [TT-111463] | Type relationships and overloads not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/uikit/uisplitarrangement)<br>Date: 2026-09-21 |

## Navigation, bars, and presentations

| Symbol/family | Talk evidence | Evidence limit | Status & Verification |
|---|---|---|---|
| `defaultTabBarPlacement(.sidebar)` | SwiftUI use shown. [TT-111461] | Availability and surrounding type details not shown. | **Documentation pending** |
| `tabBarController.sidebar.preferredPlacement = .sidebar` | UIKit use shown. [TT-111461] | Property declarations not shown. | **Documentation pending** |
| `topBarPinnedTrailing`, `pinnedTrailingGroup`, `leadingItemGroups` | SwiftUI/UIKit use shown. [TT-111462] | Full placement/group declarations not shown. | **Verified API documentation**<br>[SwiftUI](https://developer.apple.com/documentation/swiftui/toolbaritemplacement/topbarpinnedtrailing)<br>[UIKit](https://developer.apple.com/documentation/uikit/uinavigationitem/pinnedtrailinggroup)<br>Date: 2026-09-21 |
| `axisBehavior`, `.horizontalOnly`, `.verticalPreferred` | SwiftUI/UIKit toolbar-item use shown. [TT-111462] | Complete behavior enum/defaults not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/toolbarcontent/axisbehavior(_:))<br>Date: 2026-09-21 |
| `toolbarVerticalEdge`, `traitCollection.verticalBarEdge` | SwiftUI environment/UIKit trait use shown. [TT-111462] | Value types and cases not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/environmentvalues/toolbarverticaledge)<br>Date: 2026-09-21 |
| `toolbarVerticalCompressionBehavior(.prefersToolbarItems)` | SwiftUI use shown. [TT-111462] | Full behavior set not shown. | **Documentation pending** |
| `navigationItem.verticalBarCompressionBehavior = .prefersBarItems` | UIKit use shown. [TT-111462] | Full behavior set not shown. | **Documentation pending** |
| `ToolbarOverflowMenu` | SwiftUI builder use shown. [TT-111462] | Declaration and containment rules not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/toolbaroverflowmenu)<br>Date: 2026-09-21 |
| `navigationItem.additionalOverflowItems` | UIKit assignment with `UIDeferredMenuElement` shown. [TT-111462] | Complete property contract not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/uikit/uinavigationitem/additionaloverflowitems)<br>Date: 2026-09-21 |
| `visibilityPriority` | SwiftUI/UIKit `.high` use shown. [TT-111462] | Priority type and custom values not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/toolbarcontent/visibilitypriority(_:))<br>Date: 2026-09-21 |
| `toolbarVerticalBehavior(.disabled)` | SwiftUI use shown. [TT-111462] | Full behavior type not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/view/toolbarverticalbehavior(_:))<br>Date: 2026-09-21 |
| `preferredVerticalBarBehavior` / `UIVerticalBarBehavior` | UIKit override shown returning `.disabled`. [TT-111462] | Availability and other cases not shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/uikit/uiviewcontroller/preferredverticalbarbehavior)<br>Date: 2026-09-21 |

## Displays, scenes, and hinge

| Symbol/family | Talk evidence | Evidence limit | Status & Verification |
|---|---|---|---|
| `onHingeChange` | SwiftUI modifier shown with previous/current context. [TT-111464] | Context and hinge types are unnamed in the talk. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/swiftui/view/onhingechange(perform:))<br>Date: 2026-09-21 |
| `UIHingeInteraction` | Named as UIKit counterpart. [TT-111464] | No declaration or usage shown. | **Verified API documentation**<br>[Apple Docs](https://developer.apple.com/documentation/uikit/uihingeinteraction)<br>Date: 2026-09-21 |
| `UIWindowSceneActivationAction` | Named as an action that automatically hides when new windows are unavailable. [TT-111464] | Construction and error-handling declarations not shown. | **Documentation pending** |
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

When code must include an entry from this ledger that is still **Documentation pending**, annotate the result in prose as transcript-derived and unverified against the iOS 27.1 API reference. Do not fabricate a compile-ready wrapper to hide missing declarations. For **Verified API documentation**, you may use them directly without the caveat.
