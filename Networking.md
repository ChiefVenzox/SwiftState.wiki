# Networking (SwiftStateNetwork)

`SwiftStateNetwork` is an optional module for SwiftState that integrates typed HTTP networking into the unidirectional state architecture.

## Overview

Instead of scattering `URLSession` calls across your SwiftUI views, `SwiftStateNetwork` turns network requests into first-class citizens:
1. Dispatch a typed `NetworkRequestAction`.
2. `createNetworkMiddleware` intercepts the action, manages request lifecycle, timeouts, and retries.
3. Middleware dispatches lifecycle actions (`requestStarted`, `requestSucceeded`, `requestFailed`).
4. Reducers update state and UI reacts automatically.

## Requirements

Add `SwiftStateNetwork` product to your target dependencies in `Package.swift`:

```swift
.target(
    name: "YourApp",
    dependencies: ["SwiftState", "SwiftStateNetwork"]
)
```

## Basic HTTP Client Usage

`URLSessionHTTPClient` conforms to `HTTPClientProtocol`:

```swift
import SwiftStateNetwork

struct User: Codable, Equatable, Sendable {
    let id: Int
    let name: String
}

let client = URLSessionHTTPClient(baseURL: URL(string: "https://api.example.com")!)
let user: User = try await client.get("/users/1")
```

For POST requests:

```swift
struct CreateUserBody: Encodable {
    let name: String
}

let newUser: User = try await client.post("/users", body: CreateUserBody(name: "Alice"))
```

## Integrating with Store and Reducer

### 1. Define Network State in App State

```swift
import SwiftState
import SwiftStateNetwork

struct AppState: State {
    var user: User?
    var requests: [String: NetworkRequestState] = [:]
    var errorMessage: String?
}

enum AppAction: Action {
    case userLoaded(User)
    case userFailed(String)
}
```

### 2. Handle Network Actions in Reducer

```swift
let appReducer: Reducer<AppState> = { state, action in
    switch action {
    case let action as NetworkAction:
        switch action {
        case .requestStarted(let request):
            state.requests[request.id] = request
        case .requestSucceeded(let id, _, let duration):
            guard let current = state.requests[id] else { return }
            state.requests[id] = NetworkRequestState(
                id: current.id,
                method: current.method,
                path: current.path,
                status: .succeeded,
                startedAt: current.startedAt,
                finishedAt: current.startedAt.addingTimeInterval(duration),
                duration: duration
            )
        case .requestFailed(let id, let error, let duration):
            guard let current = state.requests[id] else { return }
            state.requests[id] = NetworkRequestState(
                id: current.id,
                method: current.method,
                path: current.path,
                status: .failed,
                startedAt: current.startedAt,
                finishedAt: current.startedAt.addingTimeInterval(duration),
                duration: duration,
                errorMessage: error
            )
        }

    case let action as AppAction:
        switch action {
        case .userLoaded(let user):
            state.user = user
            state.errorMessage = nil
        case .userFailed(let error):
            state.errorMessage = error
        }

    default:
        break
    }
}
```

### 3. Install Network Middleware in Store

```swift
let client = URLSessionHTTPClient(baseURL: URL(string: "https://api.example.com")!)

@StateObject private var store = Store(
    initialState: AppState(),
    reducer: appReducer,
    middlewares: [
        createNetworkMiddleware(client: client),
        createLoggerMiddleware()
    ]
)
```

### 4. Dispatch Requests from SwiftUI

```swift
Button("Load User") {
    store.dispatch(NetworkRequestAction<User>.get(
        id: "load-user",
        "/users/1",
        retryPolicy: .times(2),
        timeout: 10,
        onSuccess: { AppAction.userLoaded($0) },
        onFailure: { AppAction.userFailed($0) }
    ))
}
```

## Testing With MockHTTPClient

`MockHTTPClient` is built-in and requires no third-party libraries:

```swift
import XCTest
import SwiftState
import SwiftStateNetwork

final class UserNetworkTests: XCTestCase {
    func testFetchUser() async throws {
        let client = MockHTTPClient()
        try await client.enqueue(User(id: 1, name: "Test User"))

        let user: User = try await client.get("/users/1")
        XCTAssertEqual(user.name, "Test User")

        let requests = await client.requests
        XCTAssertEqual(requests.count, 1)
        XCTAssertEqual(requests[0].path, "/users/1")
        XCTAssertEqual(requests[0].method, .get)
    }
}
```
