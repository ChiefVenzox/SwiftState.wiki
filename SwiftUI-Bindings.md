# SwiftUI Bindings

SwiftState includes a helper for SwiftUI controls that need a `Binding`.

## TextField

```swift
TextField(
    "Note",
    text: store.binding(\.note, action: AppAction.setNote)
)
```

This reads `store.state.note` and dispatches `AppAction.setNote(newValue)` when the user edits the field.

## Toggle

```swift
Toggle(
    "Notifications",
    isOn: store.binding(\.notificationsEnabled, action: AppAction.setNotificationsEnabled)
)
```

## Custom Getter

Use the closure overload when the value needs custom mapping.

```swift
store.binding(
    get: { $0.profile.displayName },
    action: AppAction.setDisplayName
)
```

## Why Use Store Bindings?

Without the helper, a `TextField` usually needs manual binding boilerplate:

```swift
Binding(
    get: { store.state.note },
    set: { store.dispatch(AppAction.setNote($0)) }
)
```

The helper keeps SwiftUI views smaller and keeps all writes flowing through actions.
