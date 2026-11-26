# Foundation Models

`SwiftStateFoundationModels` integrates Apple's native **Foundation Models** framework (powering Apple Intelligence on-device and Private Cloud Compute models) directly into SwiftState's unidirectional state flow.

```swift
import SwiftState
import SwiftStateFoundationModels
```

---

## Overview

The `SwiftStateFoundationModels` module provides:

- **`SystemLanguageModelClient`**: A production client wrapping Apple's `SystemLanguageModel` and `LanguageModelSession`.
- **`MockLanguageModelClient`**: A test double actor for unit testing your state transitions and UI without relying on physical hardware or cloud connections.
- **`createLanguageModelMiddleware`**: Middleware that intercepts language model actions, manages lifecycle states, and dispatches success/failure actions.
- **`LanguageModelPromptAction`**: Dispatches single prompts with optional system instructions and options (e.g., temperature).
- **`LanguageModelStreamAction`**: Streams partial generation chunks into your state in real-time.
- **`languageModelReducer`**: A helper reducer managing a dictionary of request states (`[String: LanguageModelRequestState]`).

---

## Architecture Flow

```mermaid
flowchart LR
    V[SwiftUI View] -- "dispatch(prompt / stream action)" --> M[LanguageModelMiddleware]
    M -- "dispatch(.generationStarted)" --> R[Reducer]
    M -- "call model" --> C[LanguageModelClient]
    C -- "incremental chunks" --> M
    M -- "dispatch(.chunkReceived)" --> R
    C -- "final response & usage" --> M
    M -- "dispatch(.generationSucceeded)" --> R
    R -- "update state" --> S[(AppState)]
    S -- "re-render" --> V
```

---

## Setup and Integration

### 1. Define State and Actions

Add request tracking and AI output properties to your state:

```swift
import SwiftUI
import SwiftState
import SwiftStateFoundationModels

struct AppState: State {
    var aiRequests: [String: LanguageModelRequestState] = [:]
    var summary: String?
    var streamedResponse: String = ""
    var errorMessage: String?
}

enum AppAction: Action {
    case summaryReceived(String)
    case streamChunk(String)
    case streamFinished(String)
    case aiFailed(String)
}
```

### 2. Configure Reducer

Process AI lifecycle events with `languageModelReducer`:

```swift
let appReducer: Reducer<AppState> = { state, action in
    // Automatically handles generationStarted, chunkReceived, generationSucceeded, generationFailed
    languageModelReducer(state: &state.aiRequests, action: action)
    
    if let action = action as? AppAction {
        switch action {
        case .summaryReceived(let text):
            state.summary = text
            state.errorMessage = nil
            
        case .streamChunk(let chunk):
            state.streamedResponse.append(chunk)
            
        case .streamFinished(let fullText):
            state.streamedResponse = fullText
            
        case .aiFailed(let error):
            state.errorMessage = error
        }
    }
}
```

### 3. Initialize Store with Middleware

In production on Apple devices, initialize with `SystemLanguageModelClient()`:

```swift
let client = SystemLanguageModelClient()

@StateObject private var store = Store(
    initialState: AppState(),
    reducer: appReducer,
    middlewares: [
        createLanguageModelMiddleware(client: client),
        createLoggerMiddleware()
    ]
)
```

---

## Dispatching Prompts

Use `LanguageModelPromptAction` to send a prompt to the model:

```swift
Button("Generate Summary") {
    store.dispatch(LanguageModelPromptAction(
        id: "summary-1",
        prompt: "Summarize this document in 3 short bullet points.",
        instructions: "You are a concise executive assistant.",
        options: LanguageModelGenerationOptions(temperature: 0.7),
        onSuccess: { response in
            AppAction.summaryReceived(response.text)
        },
        onFailure: { error in
            AppAction.aiFailed(error)
        }
    ))
}
```

The middleware automatically dispatches:
1. `LanguageModelAction.generationStarted(initialState)`
2. `LanguageModelAction.generationSucceeded(id:response:duration:usage:)` or `generationFailed(id:error:duration:)`
3. Your follow-up action (`AppAction.summaryReceived` or `AppAction.aiFailed`).

---

## Streaming Token Generation

For real-time generative UI feedback, dispatch `LanguageModelStreamAction`:

```swift
Button("Stream Story") {
    store.dispatch(LanguageModelStreamAction(
        id: "story-stream",
        prompt: "Tell a short story about an astronaut.",
        instructions: "Keep the tone inspiring.",
        onChunk: { chunk in
            AppAction.streamChunk(chunk)
        },
        onSuccess: { fullStory in
            AppAction.streamFinished(fullStory)
        },
        onFailure: { error in
            AppAction.aiFailed(error)
        }
    ))
}
```

Each token emitted by the model dispatches `LanguageModelAction.chunkReceived(id:chunk:)` and triggers your `onChunk` handler.

---

## Unit Testing with `MockLanguageModelClient`

`MockLanguageModelClient` provides full test control on macOS and Linux CI without requiring Apple Intelligence hardware or internet access.

```swift
import XCTest
import SwiftState
import SwiftStateFoundationModels

final class AIServiceTests: XCTestCase {
    func testSummaryGeneration() async throws {
        let mockClient = MockLanguageModelClient()
        await mockClient.enqueueResponse(
            "1. First bullet\n2. Second bullet\n3. Third bullet",
            usage: LanguageModelTokenUsage(inputTokens: 15, outputTokens: 25, totalTokens: 40)
        )
        
        let store = Store<AppState>(
            initialState: AppState(),
            reducer: appReducer,
            middlewares: [createLanguageModelMiddleware(client: mockClient)]
        )
        
        store.dispatch(LanguageModelPromptAction(
            id: "test-req",
            prompt: "Summarize test",
            onSuccess: { AppAction.summaryReceived($0.text) }
        ))
        
        // Assert prompt recorded
        let prompts = await mockClient.recordedPrompts
        XCTAssertEqual(prompts, ["Summarize test"])
    }
    
    func testStreamingSimulation() async throws {
        let mockClient = MockLanguageModelClient()
        await mockClient.enqueueStreamChunks(["Once ", "upon ", "a ", "star."])
        
        var chunks: [String] = []
        for try await chunk in mockClient.stream(to: "Story") {
            chunks.append(chunk)
        }
        
        XCTAssertEqual(chunks.joined(), "Once upon a star.")
    }
}
```
