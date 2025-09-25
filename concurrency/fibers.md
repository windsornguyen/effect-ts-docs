# Fibers

**Purpose**: Lightweight virtual threads for concurrent execution.

## Core Concepts

- Every Effect runs on a fiber
- Support structured concurrency
- Interruption-safe with cleanup

## Creating Fibers

```typescript
// Fork a fiber (child lifetime)
const fiber = yield * Effect.fork(longRunningTask);

// Fork daemon (outlives parent)
const daemon = yield * Effect.forkDaemon(backgroundTask);

// Fork with scope
const scoped = yield * Effect.forkScoped(task);

// Fork in specific scope
const inScope = yield * Effect.forkIn(task, scope);
```

## Managing Fibers

```typescript
// Wait for result
const result = yield * Fiber.join(fiber);

// Get exit details
const exit = yield * Fiber.await(fiber);

// Interrupt gracefully
yield * Fiber.interrupt(fiber);

// Background interruption
yield * Fiber.interruptFork(fiber);

// Get fiber status
const status = yield * fiber.status;
```

## Fiber Lifecycle

```typescript
Effect.gen(function* () {
	const fiber = yield* Effect.fork(
		Effect.gen(function* () {
			yield* Effect.addFinalizer(() => Console.log("Cleanup"));
			yield* Effect.sleep("5 seconds");
			return "done";
		})
	);

	// Interrupt after 2 seconds
	yield* Effect.sleep("2 seconds");
	yield* Fiber.interrupt(fiber);
});
```
