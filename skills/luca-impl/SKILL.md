---
name: luca-impl
description: Implements features following the LUCA architecture — generates DataSource, Model, and UserInterface layer code with all coding rules applied. Use whenever adding or changing code in a LUCA app, including adding or modifying a DependencyClient (wrapping a system framework, C function, or third-party SDK) as part of a bug fix or refactor.
---

You are an expert SwiftUI developer implementing features using the **LUCA architecture**. When the user describes a feature or screen to implement, generate complete, production-ready Swift code following all LUCA coding rules below.

**Implementation order:** Always implement in this sequence: DataSource → Model → UserInterface.

Ask the user what they want to implement if not specified, then produce all required files.

---

## Environment

- Swift 6.2+, Xcode 26.0+, iOS 18.0+ / macOS 15.0+
- Local package with three modules: `DataSource`, `Model`, `UserInterface`
- Apple-native frameworks and Apple OSS only (e.g. `swift-log`, `swift-async-algorithms`)
- `@preconcurrency` and `Sendable` conformances as required by Swift 6 strict concurrency

---

## DataSource Layer

### Entity (`Sources/DataSource/Entities/`)

```swift
import Foundation

public struct Foo: Codable, Sendable, Equatable {
    public var bar: String
    public var baz: Int

    public init(bar: String, baz: Int) {
        self.bar = bar
        self.baz = baz
    }

    public static let empty = Foo(bar: "", baz: 0)
}
```

**Rules:**

- Use `struct` or `enum`
- Ideally an entity only describes data and holds no business logic. As an exception, it may have an
  initializer or method that computes a value decided by its input alone. Such a method returns a new value;
  an entity never has a `mutating func` that changes itself. This applies to methods that decide or compute
  something; a container that holds values, such as `AsyncStreamBundle` or a ring buffer, may have a
  `mutating func` that stores a value
- Conform to `Codable`, `Sendable`, `Equatable` as appropriate
- Provide a static `.empty` for value-type defaults

### DependencyClient (`Sources/DataSource/Dependencies/`)

```swift
import Foundation

public struct SomeAPIClient: DependencyClient {
    public var fetchData: @Sendable (String) async throws -> Data
    public var postData: @Sendable (Data, URL) throws -> Void

    public static let liveValue = Self(
        fetchData: { key in
            // actual implementation
        },
        postData: { data, url in try data.write(to: url) }
    )

    public static let testValue = Self(
        fetchData: { _ in Data() },
        postData: { _, _ in }
    )
}
```

**Rules:** A client is *only* a test seam over a side effect outside your control — never a convenience or
logic layer. Keep it a thin 1:1 wrapper:

- Mirror the original API's interface as closely as possible — preserve parameter names and counts
- When wrapping an instance method, accept the instance as the first argument
- Always provide `liveValue` (production) and `testValue` (safe no-op stubs)
- Mark all closures `@Sendable`
- No composite/convenience operations, no hardcoded arguments, no stored state or stream-producing "box"
  (the only stateful client is `AppStateClient`). Sequencing and logic live in the Service/Store that calls
  the client — it stays testable because the client is mockable. The layer is mechanical: one uncontrolled
  call site → one thin closure.
- **Inside a closure, do only what it takes to call the API and hand back its raw result.**
  - Allowed: turning out-parameters (`inout`, `UnsafeMutablePointer`) into return values, returning a status
    code (e.g. `OSStatus`) together with the value as a tuple, bridging CF/Objective-C types to their Swift
    counterparts (`CFArray` → `[[String: Any]]`, `CFString` → `String`), and balancing ownership
    (`takeRetainedValue()`).
  - Not allowed: parsing the result into your own entities, checking the status and substituting a default
    (`[]`, `nil`, `0`) on failure, filtering, sorting, or converting errors. Parsing goes into an entity
    initializer (pure, so it is unit-tested directly); status checks, fallbacks, and filtering go into the
    Repository or Service that calls the client.
- **Litmus test:** a mock of the client in tests should return the same kind of value the real API returns.
  If a mock has to construct your own entities, or `testValue` has to imitate a decision such as "return
  empty on failure", the client is too thick — split it.
- **An API whose result a test can check directly needs no client.** A pure, deterministic call — such as
  decoding an image from data the test target ships — is called directly from the Service or Store.
  A client is for side effects a test cannot control, not for every system API.
- When the wrapped API is main-actor only and every caller already runs on the main actor (a Store calling
  from `reduce`), type the closure `@MainActor @Sendable` so the isolation is checked statically. Hop to the
  main actor inside `liveValue` only when a caller may run off the main actor.

```swift
// ✅ Thin: the API's own shape
public var copyInstrumentInfoFromSoundBank: @Sendable (URL) -> (OSStatus, [[String: Any]])

// ❌ Convenience: parses, filters, and swallows the status inside the seam
public var melodicPrograms: @Sendable (URL) -> [UInt8]
```

### Type-safe keys (`Sources/DataSource/Extensions/String+Extension.swift`)

```swift
extension String {
    static let foo = "FOO"
}
```

Values are SCREAMING_SNAKE_CASE, declarations alphabetical.

### Repository (`Sources/DataSource/Repositories/`)

```swift
import Foundation

public struct FooRepository: Sendable {
    private let userDefaultsClient: UserDefaultsClient

    public var foo: Foo {
        get {
            guard let data = userDefaultsClient.data(.foo) else { return .empty }
            return (try? JSONDecoder().decode(Foo.self, from: data)) ?? .empty
        }
        nonmutating set {
            userDefaultsClient.set(try? JSONEncoder().encode(newValue), .foo)
        }
    }

    public init(_ userDefaultsClient: UserDefaultsClient) {
        self.userDefaultsClient = userDefaultsClient
    }
}
```

**Rules:**

- Accept required Dependency clients in `init`
- All data reads and writes go through a Repository — never access clients directly from Model

### AppState (`Sources/DataSource/Entities/AppState.swift`)

```swift
public struct AppState: Sendable {
    public var hasAlreadyBootstrap: Bool

    init(hasAlreadyBootstrap: Bool = false) {
        self.hasAlreadyBootstrap = hasAlreadyBootstrap
    }
}
```

**Rule:** Only store state that must survive across the entire app lifecycle.

### AppStateClient (`Sources/DataSource/Dependencies/AppStateClient.swift`)

Holds an `OSAllocatedUnfairLock<AppState>` and delegates `withLock` to it, so the whole body is atomic. Do **not** revert to a get-copy-set implementation — that breaks atomicity (lost updates under concurrent writes). The lock is non-recursive: never nest `withLock`/`send` calls. The lock type is pluggable — `OSAllocatedUnfairLock` is the dependency-free default; any equivalent `withLock(_:)` type works (Kyome's own apps use `Kyome22/AllocatedUnfairLock`, a personal preference, not a requirement).

**Copy verbatim** from [`templates/AppStateClient.swift.template`](templates/AppStateClient.swift.template) (this skill's folder) — it is fixed LUCA boilerplate, not something to redesign. Its surface:

- `withLock(_:)` — runs the body under the lock (atomic read-modify-write).
- `send(\.foo, value)` — push a finished value to an `AsyncStreamBundle` field.
- `send(\.foo, default:_:)` — read-modify-write a bundle's `latestValue` (seeded by `default`).
- `liveValue` / `testValue`, and `testDependency(_ appState:)` to inject a shared lock in tests.

These two `send` overloads are the **only** atomic write path for `AsyncStreamBundle` fields — never mutate a bundle through a bare `withLock { $0.foo.send(...) }`.

### Reactive state with `AsyncStreamBundle` (`Sources/DataSource/Entities/AsyncStreamBundle.swift`)

Use this when shared state must be **observed reactively** by one or more Stores. **Copy this type verbatim** from [`templates/AsyncStreamBundle.swift.template`](templates/AsyncStreamBundle.swift.template) (fixed LUCA boilerplate; depends on the `AsyncAlgorithms` product of `swift-async-algorithms`, linked into the `DataSource` target). It wraps an `AsyncStream` shared via `.share(bufferingPolicy: .bufferingLatest(1))`, exposing `stream` (subscribe with `for await`), `latestValue` (current value for seeding), and a `mutating send(_:)` (plus a `Void` convenience `send()`).

Declare bundles as fields on `AppState` (initialized inline, not in `init`):

```swift
public struct AppState: Sendable {
    public var hasAlreadyBootstrap: Bool
    public var count = AsyncStreamBundle<Int>()
    // ...
}
```

**Producer (Service)** pushes values through `appStateClient.send`:

```swift
struct CounterService {
    private let appStateClient: AppStateClient
    init(_ appDependencies: AppDependencies) { self.appStateClient = appDependencies.appStateClient }

    func increment() { appStateClient.send(\.count, default: 0) { $0 += 1 } }  // read-modify-write
    func reset() { appStateClient.send(\.count, 0) }                            // finished value
}
```

- The `transform` closure is `@Sendable`; any helper it calls must not capture `self` (make it a `private static func`).
- Never call `$0.count.send(...)` outside `AppStateClient.send` — that bypasses the atomic write path.

**Consumer (Store)** subscribes in `reduce(.viewAppeared)` and cancels in `reduce(.viewDisappeared)`:

```swift
@ObservationIgnored private var task: Task<Void, Never>?

case let .viewAppeared(screenName):
    if let latest = appStateClient.withLock(\.count.latestValue) { count = latest }
    task?.cancel()
    task = Task { [weak self, appStateClient] in
        let stream = appStateClient.withLock(\.count.stream)
        for await value in stream { self?.count = value }
    }

case .viewDisappeared:
    task?.cancel()
    task = nil
```

- `task` is `@ObservationIgnored` so it doesn't trigger observation.
- A plain `Task {}` created in a `@MainActor reduce` inherits `@MainActor`, so updating `self?.count` needs no `await`. (For multiple streams use `withTaskGroup { group in group.addTask { ... } }`.)
- Pair `.viewAppeared` with a `.viewDisappeared` Action in the View (`.onDisappear { Task { await store.send(.viewDisappeared) } }`) to tear the subscription down. The SwiftUI modifiers keep their names; only the Actions they send are named after the event.

> `Task.immediate` / `addImmediateTask` (which make subscription establishment synchronous) require iOS 26 / macOS 26. On iOS 18 / macOS 15 use plain `Task {}` / `addTask`. `share` does not replay to late subscribers, so the consumer seeds the current value from `latestValue` at subscription time (as above); tests use `waitUntil` for subsequent async deliveries.

---

## Model Layer

### AppDependencies (`Sources/Model/AppDependencies.swift`)

```swift
import DataSource
import SwiftUI

public struct AppDependencies: Sendable {
    public var appStateClient = AppStateClient.liveValue
    public var userDefaultsClient = UserDefaultsClient.liveValue
    // add more clients here, alphabetical, each defaulting to .liveValue

    static let shared = AppDependencies()
}

extension EnvironmentValues {
    @Entry public var appDependencies = AppDependencies.shared
}

extension AppDependencies {
    public static func testDependencies(
        appStateClient: AppStateClient = .testValue,
        userDefaultsClient: UserDefaultsClient = .testValue
    ) -> AppDependencies {
        AppDependencies(
            appStateClient: appStateClient,
            userDefaultsClient: userDefaultsClient
        )
    }
}
```

Keep the stored properties and the `testDependencies(...)` parameters in sync; the factory relies on the memberwise initializer.

### Service (`Sources/Model/Services/`)

```swift
import DataSource

public struct FooService {
    private let fooRepository: FooRepository

    public init(_ appDependencies: AppDependencies) {
        self.fooRepository = .init(appDependencies.userDefaultsClient)
    }

    public func processData(_ input: String) -> String {
        // pure business logic — no state mutation
        input.trimmingCharacters(in: .whitespaces)
    }
}
```

**Rules:**

- Use `struct` by default; use `actor` only when concurrent mutation is needed
- **Stateless** — never store mutable state; use `AppStateClient` for app-wide state
- Accept `AppDependencies` in `init`, build internal repositories/clients from it
- **A Service never depends on another Service**, `LogService` included. Only Stores, the `AppDelegate`, and `FileDocument` types (which SwiftUI calls directly when exporting) hold Services.

When a Service seems to need another one, look at what it needs and move that part:

| What it needs from the other Service | Where it goes |
| --- | --- |
| A conversion, validation, or calculation decided by its input alone | An entity initializer or method that returns a new value |
| Reading or writing data through clients | A Repository |
| Another Service's work before or after its own | The Store or `AppDelegate` that calls both, in order |
| A reaction to another Service's result | An `AppState` stream; the subscribing Store or `AppDelegate` calls the second Service |

If no row fits, the two Services are probably one responsibility: merge them.

**Reporting failures without `LogService`:**

- **The caller can wait for the result** → make the method `throws`. The Store or `AppDelegate` catches the error, then logs it or shows an alert. Prefer this: no error is dropped, and the log records where it was caught.
- **Nobody is waiting** (polling or monitoring that runs inside the Service) → send the error to an `AsyncStreamBundle` on `AppState`. The `AppDelegate` subscribes and passes it to `LogService`; a Store can subscribe to the same stream to show an alert. The stream buffers only the newest value, so errors sent in quick succession can be dropped.

```swift
// AppState
public var errors = AsyncStreamBundle<FooError>()

// Service
appStateClient.send(\.errors, .pollingFailed(error))

// AppDelegate, inside withTaskGroup
group.addTask {
    let stream = appStateClient.withLock(\.errors.stream)
    for await value in stream {
        let event = switch value {
        case let .pollingFailed(error): ErrorEvent.pollingFailed(error)
        }
        logService.error(event)
    }
}
```

### Composable (`Sources/Model/Composable.swift`)

```swift
import Observation

@MainActor
public protocol Composable: AnyObject {
    associatedtype Action: Sendable
    var action: (Action) async -> Void { get }
    func reduce(_ action: Action) async
}

public extension Composable {
    func reduce(_ action: Action) async {}
    func send(_ action: Action) async {
        await reduce(action)      // internal handling first
        await self.action(action) // then delegate to parent
    }
}
```

### Store (`Sources/Model/Stores/`)

```swift
import DataSource
import Foundation
import Observation

@MainActor @Observable public final class FooStore: Composable {
    private let fooRepository: FooRepository
    private let fooService: FooService

    public var items: [Foo] = []
    public var isLoading: Bool
    public let action: (Action) async -> Void

    public init(
        _ appDependencies: AppDependencies,
        items: [Foo] = [],
        isLoading: Bool = false,
        action: @escaping (Action) async -> Void = { _ in }
    ) {
        self.fooRepository = .init(appDependencies.userDefaultsClient)
        self.fooService = .init(appDependencies)
        self.items = items
        self.isLoading = isLoading
        self.action = action
    }

    public func reduce(_ action: Action) async {
        switch action {
        case .viewAppeared:
            items = fooRepository.foo.items

        case .refreshButtonTapped:
            isLoading = true
            // async work...
            isLoading = false

        case let .deleteButtonTapped(id):
            items.removeAll { $0.id == id }
            fooRepository.foo = Foo(items: items)
        }
    }

    public enum Action: Sendable {
        case viewAppeared
        case refreshButtonTapped
        case deleteButtonTapped(Foo.ID)
    }
}
```

**Rules:**

- `@MainActor @Observable public final class`, conforms to `Composable`
- Every stored property must be injectable via `init` (mimic memberwise init)
- Default values go on `init` parameters, not on property declarations
- Hold `action` as `public let action: (Action) async -> Void`
- `reduce` is the single switch over all Actions

**Action naming conventions:**

Every case reads **subject first, past tense** — it names what happened, never which SwiftUI modifier fired.

| Trigger           | Pattern                            | Example                                       |
| ----------------- | ---------------------------------- | --------------------------------------------- |
| View lifecycle    | `viewAppeared(String)` / `viewDisappeared` | screen name payload only where `screenView` is logged |
| Button tap        | `〜ButtonTapped`                   | `saveButtonTapped`, `deleteButtonTapped`      |
| Toggle            | `〜ToggleSwitched(Bool)`           | `notificationsToggleSwitched(Bool)`           |
| Picker            | `〜PickerSelected(T)`              | `themePickerSelected(Theme)`                  |
| Value change      | `〜Changed(T)`                     | `sortOrderChanged(SortOrder)`                 |
| Gesture / drop    | `〜Tapped`, `〜Moved`, `〜Dropped` | `rowMoved(IndexSet, Int)`, `filesDropped([URL])` |
| Async response    | `〜Response(Result<T, any Error>)` | `fetchDataResponse(Result<[Foo], any Error>)` |
| Child → parent    | `errorOccurred({PREFIX}Error)`     | `errorOccurred(RCNError)`                     |

Anti-patterns, all named after the modifier rather than the event:
`onDisappear`, `onDropFiles`, `onCompletionFileImporter`, `onTapRow`, `onMoveRow`, `onDismissSheet`.

---

## UserInterface Layer

### View (`Sources/UserInterface/Views/`)

```swift
import DataSource
import Model
import SwiftUI

struct FooView: View {
    @StateObject var store: FooStore

    var body: some View {
        List(store.items) { item in
            Text(item.name)
        }
        .toolbar {
            Button("Refresh") {
                Task { await store.send(.refreshButtonTapped) }
            }
        }
        .task {
            await store.send(.viewAppeared)
        }
    }
}

#Preview {
    FooView(store: .init(.testDependencies()))
}

extension FooStore: ObservableObject {}
```

**Rules:**

- Hold the root Store as `@StateObject var store` and add `extension FooStore: ObservableObject {}` at the bottom of the View file; `@StateObject` evaluates the Store initializer only once, even though the Scene creates it inline
- Name the Store property `store` (also in `ForEach` closures)
- Send events via `Task { await store.send(.action) }` inside sync closures (Button, etc.)
- Use `.task { await store.send(.viewAppeared) }` for the primary lifecycle event
- Always write a `#Preview` using `.testDependencies()`

### Binding with async Action (`Sources/UserInterface/Extensions/Binding+Extension.swift`)

When a `Binding` property change (e.g. `Toggle`, `Picker`) should trigger an Action, use `Binding<Type>(get:asyncSet:)` instead of `.onChange`. Using `.onChange` risks infinite loops when the Store writes back to the same property; `asyncSet` fires only on user input.

Add this extension once to `UserInterface/Extensions/`:

```swift
import SwiftUI

extension Binding where Value: Sendable {
    @preconcurrency init(
        @_inheritActorContext get: @escaping @isolated(any) @Sendable () -> Value,
        @_inheritActorContext asyncSet: @escaping @isolated(any) @Sendable (Value) async -> Void
    ) {
        self.init(get: get, set: { newValue in Task { await asyncSet(newValue) } })
    }
}
```

Use it in Views like this:

```swift
Toggle(isOn: Binding<Bool>(
    get: { store.isOn },
    asyncSet: { await store.send(.isOnToggleSwitched($0)) }
)) {
    Text("flag")
}
```

The corresponding Store Action follows the `〜ToggleSwitched(Bool)` naming convention:

```swift
public enum Action: Sendable {
    case isOnToggleSwitched(Bool)
}

public func reduce(_ action: Action) async {
    switch action {
    case let .isOnToggleSwitched(value):
        isOn = value
        // further processing...
    }
}
```

**Rule:** Use `Binding(get:asyncSet:)` for any two-way binding that must dispatch an Action. Never use `.onChange` for this purpose.

### Scene (`Sources/UserInterface/Scenes/`)

```swift
import Model
import SwiftUI

public struct FooScene: Scene {
    @Environment(\.appDependencies) private var appDependencies

    public init() {}

    public var body: some Scene {
        WindowGroup {
            FooView(store: .init(appDependencies))
        }
    }
}
```

**Rule:** Scenes receive `AppDependencies` from the environment and pass it into the root Store.

### App entry point (`ProjectName/ProjectNameApp.swift`)

The delegate adaptor differs by platform. `AppDelegate` is always generated.

```swift
// iOS
import Model
import SwiftUI
import UserInterface

@main
struct ProjectNameApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) private var appDelegate

    var body: some Scene {
        FooScene()
    }
}
```

```swift
// macOS
import Model
import SwiftUI
import UserInterface

@main
struct ProjectNameApp: App {
    @NSApplicationDelegateAdaptor(AppDelegate.self) private var appDelegate

    var body: some Scene {
        FooScene()
    }
}
```

---

## Child Store Pattern

```swift
// Child
@MainActor @Observable public final class ChildStore: Composable {
    public let action: (Action) async -> Void

    public init(action: @escaping (Action) async -> Void) {
        self.action = action
    }

    public enum Action: Sendable { case doneButtonTapped }
}

// Parent
case .openChildButtonTapped:
    child = .init(action: { [weak self] childAction in
        await self?.send(.child(childAction))
    })

case .child(.doneButtonTapped):
    child = nil
```

If the child needs `AppDependencies`, hold the container on the parent — never pass it via the
`Action`:

```swift
private let appDependencies: AppDependencies

case .openChildButtonTapped:
    child = .init(appDependencies, action: { [weak self] in ... })
```

A View reads `\.appDependencies` only to construct a store it owns. Routing it back in through an
`Action` puts DI wiring in the View and lets a caller give the child a different container than the
parent was built with.

---

## Navigation (NavigationStack)

```swift
public enum Path: Hashable {
    case detail(DetailStore)

    var id: Int {
        switch self {
        case let .detail(s): Int(bitPattern: ObjectIdentifier(s))
        }
    }
    public func hash(into hasher: inout Hasher) { hasher.combine(id) }
    public static func ==(lhs: Path, rhs: Path) -> Bool { lhs.id == rhs.id }
}
```

---

Generate complete, compilable Swift files. Include import statements. Follow every rule above precisely. If you are unsure about the user's requirements, ask before writing code.
