# Xcode Integration

This page shows the fastest way to add SwiftState to a SwiftUI app.

## Add The Package

1. Open your project in Xcode.
2. Select `File > Add Package Dependencies...`.
3. Paste:

```text
https://github.com/ChiefVenzox/SwiftState.git
```

4. Choose `Branch` and enter `main`.
5. Add the `SwiftState` product to your app target.

## Paste The Starter

The repository includes a starter file:

```text
Examples/SwiftStateStarter/SwiftStateStarter.swift
```

Paste it into a new SwiftUI app after adding the package. It demonstrates:

- `@StateObject` store setup
- `@EnvironmentObject` access
- sync reducer updates
- async effects
- `store.binding`
- `TimeTravelDebuggerView`

## App Entry Pattern

```swift
@main
struct MyApp: App {
    @StateObject private var store = TimeTravelStore(
        initialState: AppState(),
        effectReducer: appEffectReducer,
        middlewares: [createLoggerMiddleware()]
    )

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(store)
        }
    }
}
```

## Release Build Tip

Use `TimeTravelDebuggerView` only in debug builds:

```swift
#if DEBUG
TimeTravelDebuggerView(store: store)
#endif
```
