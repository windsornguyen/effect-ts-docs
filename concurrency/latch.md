# Latch

A Latch is a synchronization primitive that acts as a one-time gate for controlling fiber execution flow.

## Core Concept

- **Closed State**: Fibers wait until the latch opens
- **Open State**: Fibers proceed immediately
- **One-Time Use**: Unlike semaphores, latches typically represent one-time events

## Creating and Using Latches

```typescript
import { Effect, Console } from "effect";

const program = Effect.gen(function* () {
	// Create a latch (starts closed)
	const latch = yield* Effect.makeLatch();

	// Fork a fiber that waits for latch
	const fiber = yield* Console.log("Latch opened!").pipe(latch.whenOpen, Effect.fork);

	// Do some setup work
	yield* Console.log("Performing setup...");
	yield* Effect.sleep("2 seconds");

	// Open the latch
	yield* latch.open;
	yield* Console.log("Latch is now open");

	// Wait for fiber to complete
	yield* fiber.join;
});
```

## Common Patterns

```typescript
// Configuration loading pattern
const configProgram = Effect.gen(function* () {
	const configLatch = yield* Effect.makeLatch();

	// Load configuration in background
	const configFiber = yield* Effect.gen(function* () {
		const config = yield* loadConfiguration();
		yield* ConfigService.set(config);
		yield* configLatch.open;
	}).pipe(Effect.fork);

	// Multiple services wait for config
	const server = yield* startServer().pipe(configLatch.whenOpen, Effect.fork);

	const database = yield* connectDatabase().pipe(configLatch.whenOpen, Effect.fork);

	// Wait for all services
	yield* Fiber.joinAll([configFiber, server, database]);
});
```

## Latch Operations

```typescript
const latchExample = Effect.gen(function* () {
	const latch = yield* Effect.makeLatch();

	// Check if open
	const isOpen = yield* latch.isOpen;

	// Wait until open (blocks)
	yield* latch.await;

	// Close a latch (if supported)
	yield* latch.close;

	// Conditional execution
	yield* Effect.if(latch.isOpen, {
		onTrue: () => Console.log("Proceeding..."),
		onFalse: () => Console.log("Waiting..."),
	});
});
```
