# Reducer Composition

As apps grow, split reducer logic into small reducers and compose them.

## Combine Reducers

```swift
let appReducer = combineReducers(
    counterReducer,
    settingsReducer,
    profileReducer
)
```

Reducers run in order.

## Pullback

Use `pullback` to lift a local reducer into parent state.

```swift
struct AppState: State {
    var profile: ProfileState
    var settings: SettingsState
}
```

```swift
let appReducer = combineReducers(
    pullback(profileReducer, state: \.profile),
    pullback(settingsReducer, state: \.settings)
)
```

## Effect Reducers

Effect reducers compose the same way:

```swift
let appEffectReducer = combineEffectReducers(
    pullback(profileEffectReducer, state: \.profile),
    pullback(settingsEffectReducer, state: \.settings)
)
```

## Suggested Feature Structure

```text
Features/
  Profile/
    ProfileState.swift
    ProfileAction.swift
    ProfileReducer.swift
    ProfileView.swift
  Settings/
    SettingsState.swift
    SettingsAction.swift
    SettingsReducer.swift
    SettingsView.swift
App/
  AppState.swift
  AppReducer.swift
  MyApp.swift
```

This keeps each feature focused and makes reducers easy to test.
