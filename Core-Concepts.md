# Core Concepts

SwiftState uses predictable unidirectional data flow:

```text
View -> Action -> Middleware -> Reducer -> State -> View
                         |
                         -> Effect -> Action
```

## State

State is the single source of truth for a feature or app.

```swift
struct AppState: State {
    var counter = 0
    var isLoading = false
}
```

Keep state plain and serializable. Avoid storing services, views, tasks, or controllers inside state.

## Action

Actions describe something that happened.

```swift
enum AppAction: Action {
    case increment
    case loadProfile
    case profileLoaded(Profile)
}
```

Prefer action names that read like events or intents.

## Reducer

Reducers are the only place state changes.

```swift
let reducer: Reducer<AppState> = { state, action in
    guard let action = action as? AppAction else { return }
    switch action {
    case .increment:
        state.counter += 1
    default:
        break
    }
}
```

Reducers should be deterministic and easy to test.

## Store

The store owns current state and receives actions.

```swift
let store = Store(initialState: AppState(), reducer: reducer)
store.dispatch(AppAction.increment)
```

In SwiftUI, create the store once and inject it through `environmentObject`.

## Middleware

Middleware observes or intercepts actions before the reducer. Use it for logging, analytics, synchronization, and cross-cutting side effects.

## Effect

Effects run async work and dispatch follow-up actions. Use effects for API calls, persistence, timers, and other asynchronous operations.

## Time Travel

`TimeTravelStore` records state transitions so you can jump backward and forward while debugging.
