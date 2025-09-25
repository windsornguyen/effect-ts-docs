# SubscriptionRef

**Purpose**: SynchronizedRef that broadcasts changes to subscribers.

## Core API

```typescript
import { SubscriptionRef, Stream } from "effect";

// Create
const stateRef = yield * SubscriptionRef.make(0);

// Access changes stream
const changes: Stream.Stream<number> = stateRef.changes;

// Subscribe to changes
const subscription = Stream.run(
	stateRef.changes,
	Sink.forEach((value) => Console.log(`State changed to: ${value}`))
);

// Update triggers notifications
yield * SubscriptionRef.set(stateRef, 42);
```

## Reactive Pattern

```typescript
// Shared application state
interface AppState {
	user: User | null;
	theme: "light" | "dark";
	notifications: Notification[];
}

const appState =
	yield *
	SubscriptionRef.make<AppState>({
		user: null,
		theme: "light",
		notifications: [],
	});

// Different parts subscribe to changes
const userUpdates = Stream.pipe(
	appState.changes,
	Stream.map((state) => state.user),
	Stream.filter((user) => user !== null)
);

const themeUpdates = Stream.pipe(
	appState.changes,
	Stream.map((state) => state.theme),
	Stream.changes // Only emit when theme actually changes
);
```

## Multi-Client Example

```typescript
// Server maintaining shared state
const serverState = yield * SubscriptionRef.make({ count: 0 });

// Client handler
const handleClient = (clientId: string) =>
	Effect.gen(function* () {
		// Subscribe to state changes
		const subscription = yield* Effect.fork(
			Stream.run(
				serverState.changes,
				Sink.forEach((state) => sendToClient(clientId, state))
			)
		);

		// Handle client commands
		yield* receiveCommands(clientId, (cmd) =>
			SubscriptionRef.update(serverState, (state) => processCommand(state, cmd))
		);

		// Cleanup on disconnect
		yield* Fiber.interrupt(subscription);
	});
```

## Comparison

| Feature              | Ref          | SynchronizedRef | SubscriptionRef |
| -------------------- | ------------ | --------------- | --------------- |
| Basic Updates        | ✅           | ✅              | ✅              |
| Effectful Updates    | ❌           | ✅              | ✅              |
| Change Notifications | ❌           | ❌              | ✅              |
| Use Case             | Simple state | Complex updates | Reactive state  |

## Best Practices

1. Use **Ref** for simple concurrent state
2. Use **SynchronizedRef** when updates need effects
3. Use **SubscriptionRef** for reactive/observable state
4. Wrap in services for dependency injection
5. Prefer immutable update patterns
