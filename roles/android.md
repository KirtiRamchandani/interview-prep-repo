# Android Engineering Interview Guide

[← Roles](./README.md) · [← README](../README.md)

> Kotlin, Jetpack Compose, Android architecture, lifecycle, and platform APIs.

---

## Core topics

| Area | Weight | Key concepts |
|------|--------|--------------|
| Kotlin | 25% | Coroutines, flows, null safety, extensions |
| Android fundamentals | 25% | Activity lifecycle, fragments, intents |
| Architecture | 20% | MVVM, Clean Architecture, DI |
| UI | 15% | Compose, RecyclerView, custom views |
| System design lite | 10% | Offline-first, sync, push notifications |
| DSA | 5% | [Master List](../coding/MASTER-LIST.md) Easy–Medium |

---

## Kotlin (30 questions)

| # | Question |
|---|----------|
| 1 | `val` vs `var` vs `const` |
| 2 | Null safety: `?`, `!!`, `?.`, `?:` |
| 3 | Data classes vs regular classes |
| 4 | Sealed classes vs enums |
| 5 | Extension functions — use cases |
| 6 | Inline functions and reified generics |
| 7 | Coroutines vs threads |
| 8 | suspend functions — how they work |
| 9 | CoroutineScope, Job, SupervisorJob |
| 10 | Dispatchers: Main, IO, Default |
| 11 | Flow vs LiveData vs StateFlow |
| 12 | SharedFlow vs StateFlow |
| 13 | Channel types: rendezvous, buffered |
| 14 | Structured concurrency |
| 15 | Exception handling in coroutines |
| 16 | Lazy vs lateinit |
| 17 | Delegates: lazy, observable, vetoable |
| 18 | Object vs companion object |
| 19 | Higher-order functions in Kotlin |
| 20 | Lambda with receiver |
| 21 | Generics: in, out, star projection |
| 22 | Inline classes (value classes) |
| 23 | Tailrec functions |
| 24 | Scope functions: let, run, with, apply, also |
| 25 | Collection operations: map, flatMap, filter |
| 26 | Sequence vs Iterable |
| 27 | Kotlin interop with Java |
| 28 | @JvmStatic, @JvmOverloads |
| 29 | Property delegates in practice |
| 30 | Testing coroutines with runTest |

---

## Android fundamentals (35 questions)

| # | Question |
|---|----------|
| 1 | Activity lifecycle — all callbacks |
| 2 | Fragment lifecycle and back stack |
| 3 | Configuration changes handling |
| 4 | Intent types: explicit vs implicit |
| 5 | Intent filters and deep linking |
| 6 | Services: started vs bound |
| 7 | Foreground service requirements |
| 8 | BroadcastReceiver types |
| 9 | ContentProvider use cases |
| 10 | Application class — when to use |
| 11 | Context: application vs activity |
| 12 | Memory leaks in Android — common causes |
| 13 | Handler and Looper mechanism |
| 14 | ANR — causes and prevention |
| 15 | Process death and state restoration |
| 16 | SavedStateHandle |
| 17 | ViewModel scope and survival |
| 18 | LiveData vs StateFlow in ViewModel |
| 19 | Navigation Component |
| 20 | Single Activity architecture |
| 21 | Permissions: runtime vs install-time |
| 22 | Background execution limits |
| 23 | WorkManager vs JobScheduler |
| 24 | Room database: entities, DAOs, migrations |
| 25 | Retrofit + OkHttp setup |
| 26 | Image loading: Coil vs Glide |
| 27 | ProGuard/R8 obfuscation |
| 28 | APK vs AAB |
| 29 | Gradle build variants |
| 30 | Dependency injection: Hilt/Dagger |
| 31 | Testing: unit vs instrumented |
| 32 | Espresso basics |
| 33 | Push notifications: FCM flow |
| 34 | App startup optimization |
| 35 | Battery optimization strategies |

---

## Jetpack Compose (25 questions)

| # | Question |
|---|----------|
| 1 | Composable function rules |
| 2 | Recomposition — what triggers it |
| 3 | remember vs rememberSaveable |
| 4 | State hoisting |
| 5 | Side effects: LaunchedEffect, DisposableEffect |
| 6 | derivedStateOf use cases |
| 7 | LazyColumn vs Column performance |
| 8 | Modifier order matters |
| 9 | Custom Layout composables |
| 10 | Animation APIs |
| 11 | Navigation in Compose |
| 12 | ViewModel integration |
| 13 | Theme and Material 3 |
| 14 | Preview annotations |
| 15 | Compose vs XML — migration |
| 16 | StateFlow collection in Compose |
| 17 | Keyboard handling |
| 18 | Accessibility in Compose |
| 19 | Testing Compose UI |
| 20 | Performance: avoid unnecessary recomposition |
| 21 | Stable vs unstable parameters |
| 22 | Slot API pattern |
| 23 | CompositionLocal |
| 24 | Back handling |
| 25 | Interop with Views |

---

## Architecture & Design (20 questions)

| # | Question |
|---|----------|
| 1 | MVVM on Android |
| 2 | Clean Architecture layers |
| 3 | Repository pattern |
| 4 | Use cases / interactors |
| 5 | Unidirectional data flow |
| 6 | MVI vs MVVM |
| 7 | Dependency injection modules |
| 8 | Offline-first architecture |
| 9 | Sync strategies |
| 10 | Error handling architecture |
| 11 | Modularization strategies |
| 12 | Feature modules |
| 13 | Shared module design |
| 14 | API response caching |
| 15 | Pagination with Paging 3 |
| 16 | Event handling (one-time events) |
| 17 | Domain vs data layer separation |
| 18 | Testing ViewModels |
| 19 | Fake repositories for testing |
| 20 | CI/CD for Android apps |

---

## Coding (Android-relevant)

| # | Problem | Notes |
|---|---------|-------|
| 1 | Implement LRU Cache | Common machine coding |
| 2 | Design hit counter | Rate limiting |
| 3 | Serialize/deserialize tree | JSON parsing |
| 4 | Two Sum | Basic DSA warm-up |
| 5 | Valid Parentheses | Stack |
| 6 | Merge intervals | Scheduling UI |
| 7 | LRU + TTL cache | Android cache pattern |
| 8 | Thread-safe singleton | Kotlin object vs synchronized |
| 9 | Producer-consumer | Coroutines channels |
| 10 | Binary search | Sorted collections |

---

## Best resources

| Resource | Link |
|----------|------|
| Android Developers | [developer.android.com](https://developer.android.com/) |
| Kotlin docs | [kotlinlang.org](https://kotlinlang.org/) |
| Android Interview Qs | [GitHub search: android interview](https://github.com/search?q=android+interview+questions) |
| Coding prep | [Master List](../coding/MASTER-LIST.md) |
