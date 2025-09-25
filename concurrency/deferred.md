# Deferred

**Purpose**: One-time completion primitive for asynchronous coordination.

## Core Concepts

- Can only be completed once
- Type-safe Promise alternative
- Useful for synchronization

## Basic Usage

```typescript
// Create deferred
const deferred = yield * Deferred.make<string, Error>();

// Complete with success
yield * Deferred.succeed(deferred, "result");

// Complete with failure
yield * Deferred.fail(deferred, new Error("failed"));

// Complete with Exit
yield * Deferred.done(deferred, Exit.succeed("value"));

// Await completion
const result = yield * Deferred.await(deferred);
```

## Coordination Pattern

```typescript
const coordinated = Effect.gen(function* () {
	const start = yield* Deferred.make<void>();
	const results = yield* Deferred.make<string[]>();

	// Worker fibers wait for signal
	const workers = yield* Effect.all(
		[1, 2, 3].map((id) =>
			Effect.fork(
				Effect.gen(function* () {
					yield* Deferred.await(start);
					const result = yield* doWork(id);
					return result;
				})
			)
		)
	);

	// Signal start
	yield* Deferred.succeed(start, void 0);

	// Collect results
	const workerResults = yield* Effect.all(workers.map(Fiber.join));

	yield* Deferred.succeed(results, workerResults);
	return yield* Deferred.await(results);
});
```

## Best Practices

- Use Deferred for one-time coordination
- Prefer Queue for multiple values
- Consider higher-level primitives first
- Handle completion atomically
