# Time Travel Debugger

`TimeTravelStore` records state transitions and lets you inspect, undo, redo, and jump through history.

## Create A TimeTravelStore

```swift
@StateObject private var store = TimeTravelStore(
    initialState: AppState(),
    effectReducer: appEffectReducer,
    middlewares: [createLoggerMiddleware()]
)
```

## Add The Debugger Overlay

```swift
ZStack {
    ContentView()

    #if DEBUG
    TimeTravelDebuggerView(store: store)
    #endif
}
```

Keep the debugger behind `#if DEBUG` so it never appears in release builds.

## History API

```swift
store.history
store.actionHistory
store.historyEntries
store.currentHistoryIndex
```

SwiftState records only real state changes. If a reducer ignores an action and state stays equal, the timeline is not cluttered.

## Controls

```swift
store.undo()
store.redo()
store.jump(to: 0)
store.clearHistory()
```

## History Limit

```swift
let store = TimeTravelStore(
    initialState: AppState(),
    reducer: appReducer,
    maxHistoryLimit: 100
)
```

Use a smaller limit for memory-sensitive debug sessions.
