# iOS Engineering Interview Guide

[← Roles](./README.md) · [← README](../README.md)

> Swift, UIKit, SwiftUI, iOS architecture, memory management, and platform APIs.

---

## Core topics

| Area | Weight | Key concepts |
|------|--------|--------------|
| Swift | 25% | Optionals, protocols, ARC, concurrency |
| UIKit / SwiftUI | 25% | View lifecycle, layout, navigation |
| Architecture | 20% | MVVM, VIPER, Coordinator |
| iOS platform | 15% | App lifecycle, background modes, push |
| System design lite | 10% | Offline sync, caching |
| DSA | 5% | [Master List](../coding/MASTER-LIST.md) Easy–Medium |

---

## Swift (35 questions)

| # | Question |
|---|----------|
| 1 | Optionals: `?`, `!`, optional binding, chaining |
| 2 | `guard` vs `if let` |
| 3 | Value types vs reference types |
| 4 | Struct vs class — when to use each |
| 5 | ARC: strong, weak, unowned references |
| 6 | Retain cycles — detection and fix |
| 7 | Closures: escaping vs non-escaping |
| 8 | Capture lists in closures |
| 9 | Protocol-oriented programming |
| 10 | Protocol extensions |
| 11 | Associated types |
| 12 | Generics and type constraints |
| 13 | Error handling: throws, try, Result |
| 14 | Property observers: willSet, didSet |
| 15 | Lazy properties |
| 16 | Access control levels |
| 17 | Enums with associated values |
| 18 | Pattern matching with switch |
| 19 | Higher-order functions: map, filter, reduce |
| 20 | Sequence and Collection protocols |
| 21 | Copy-on-write in Swift |
| 22 | @escaping and @autoclosure |
| 23 | async/await in Swift |
| 24 | Actor model and isolation |
| 25 | Task, TaskGroup, async let |
| 26 | MainActor and UI updates |
| 27 | Sendable protocol |
| 28 | Property wrappers (@State, @Published) |
| 29 | Key paths |
| 30 | Type erasure (AnyPublisher, AnyView) |
| 31 | Memory layout: stack vs heap |
| 32 | Autoreleasepool |
| 33 | @objc and dynamic |
| 34 | Combine: Publisher, Subscriber |
| 35 | Swift concurrency vs GCD |

---

## UIKit (25 questions)

| # | Question |
|---|----------|
| 1 | App lifecycle states |
| 2 | View controller lifecycle |
| 3 | View lifecycle (loadView, layoutSubviews) |
| 4 | Auto Layout constraints |
| 5 | Stack views |
| 6 | UITableView vs UICollectionView |
| 7 | Cell reuse mechanism |
| 8 | Diffable data source |
| 9 | Navigation controller stack |
| 10 | Tab bar vs navigation patterns |
| 11 | Modal presentation styles |
| 12 | Delegation pattern in UIKit |
| 13 | Target-action pattern |
| 14 | Responder chain |
| 15 | Touch handling and gesture recognizers |
| 16 | Custom UIView drawing |
| 17 | Core Animation basics |
| 18 | UIViewController containment |
| 19 | Size classes and adaptivity |
| 20 | Safe area layout guide |
| 21 | Keyboard handling |
| 22 | Scroll view content inset |
| 23 | Storyboard vs programmatic UI |
| 24 | XIB vs storyboard |
| 25 | Accessibility: VoiceOver |

---

## SwiftUI (20 questions)

| # | Question |
|---|----------|
| 1 | View protocol and body |
| 2 | @State vs @Binding vs @ObservedObject |
| 3 | @StateObject vs @ObservedObject |
| 4 | @EnvironmentObject |
| 5 | @Environment values |
| 6 | ViewBuilder |
| 7 | List vs LazyVStack |
| 8 | NavigationStack vs NavigationView |
| 9 | Sheet and fullScreenCover |
| 10 | onAppear vs task modifier |
| 11 | Animation APIs |
| 12 | Custom Layout protocol |
| 13 | PreferenceKey |
| 14 | GeometryReader use cases |
| 15 | SwiftUI + UIKit interop |
| 16 | Preview providers |
| 17 | State management patterns |
| 18 | Combine integration |
| 19 | Testing SwiftUI views |
| 20 | Performance best practices |

---

## iOS Platform (25 questions)

| # | Question |
|---|----------|
| 1 | App sandbox |
| 2 | Background modes |
| 3 | Push notifications: APNs flow |
| 4 | URLSession and networking |
| 5 | Codable protocol |
| 6 | Core Data vs Realm vs SwiftData |
| 7 | UserDefaults vs Keychain |
| 8 | FileManager and document directory |
| 9 | Grand Central Dispatch (GCD) |
| 10 | Operation queues |
| 11 | RunLoop |
| 12 | NotificationCenter |
| 13 | KVO and KVC |
| 14 | Method swizzling (when/why) |
| 15 | App Transport Security |
| 16 | Universal links vs deep links |
| 17 | In-app purchases flow |
| 18 | TestFlight and App Store review |
| 19 | Instruments: Leaks, Time Profiler |
| 20 | Crash reporting integration |
| 21 | Bitcode (historical context) |
| 22 | App thinning |
| 23 | Privacy manifests |
| 24 | Widget extensions |
| 25 | App Clips |

---

## Architecture (15 questions)

| # | Question |
|---|----------|
| 1 | MVVM on iOS |
| 2 | VIPER architecture |
| 3 | Coordinator pattern |
| 4 | Repository pattern |
| 5 | Dependency injection |
| 6 | Unidirectional data flow |
| 7 | Clean Architecture layers |
| 8 | Modular app structure |
| 9 | Protocol-based dependencies |
| 10 | Testing with mocks |
| 11 | Snapshot testing |
| 12 | Offline-first design |
| 13 | Sync engine design |
| 14 | Error handling strategy |
| 15 | Analytics architecture |

---

## Coding problems

| # | Problem | Pattern |
|---|---------|---------|
| 1 | LRU Cache | Design |
| 2 | Two Sum | Hash Map |
| 3 | Valid Parentheses | Stack |
| 4 | Reverse Linked List | Linked List |
| 5 | Merge Two Sorted Lists | Linked List |
| 6 | Binary Tree Level Order | BFS |
| 7 | Serialize Binary Tree | Tree |
| 8 | Design hit counter | Design |
| 9 | Implement queue using stacks | Stack |
| 10 | Find median from stream | Heap |

→ Full list: [Master List](../coding/MASTER-LIST.md)

---

## Best resources

| Resource | Link |
|----------|------|
| Swift docs | [docs.swift.org](https://docs.swift.org/) |
| Apple Developer | [developer.apple.com](https://developer.apple.com/) |
| Hacking with Swift | [hackingwithswift.com](https://www.hackingwithswift.com/) |
| iOS Interview Questions | [raywenderlich.com](https://www.kodeco.com/) |
