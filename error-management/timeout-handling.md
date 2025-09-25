# Timeout Handling

Time limit enforcement prevents operations from hanging indefinitely and ensures responsive applications.

## Core Concepts

- **Time Limits**: Enforce maximum execution duration
- **Graceful Degradation**: Handle timeouts without crashing
- **Resource Management**: Prevent resource exhaustion from hanging operations

## Key Operations

### Basic Timeout

```typescript
// Fails with TimeoutException if exceeded
const timedTask = task.pipe(Effect.timeout("5 seconds"));

// With custom error handling
const robustTimedTask = timedTask.pipe(
	Effect.catchTag("TimeoutException", () => Effect.succeed("Operation timed out, using default"))
);
```

### Graceful Timeout

```typescript
// Returns Option instead of failing
const gracefulTimeout = task.pipe(Effect.timeoutOption("3 seconds")).pipe(
	Effect.map(
		Option.match({
			onNone: () => "Operation timed out",
			onSome: (result) => `Completed: ${result}`,
		})
	)
);
```

## Timeout Behavior

- **Interruptible Effects**: Can be terminated immediately when timeout occurs
- **Uninterruptible Effects**: Complete execution before timeout assessment

## Common Patterns

```typescript
// Network request with timeout
const apiCall = Effect.fromPromise(() => fetch(url)).pipe(
	Effect.timeout("10 seconds"),
	Effect.catchTag("TimeoutException", () => Effect.fail(new NetworkTimeoutError()))
);

// Batch operation with per-item timeout
const batchProcess = Effect.forEach(
	items,
	(item) => processItem(item).pipe(Effect.timeout("1 second")),
	{ concurrency: "unbounded" }
);

// Graceful timeout with fallback
const dataFetch = remoteDataFetch.pipe(
	Effect.timeoutOption("5 seconds"),
	Effect.flatMap(
		Option.match({
			onNone: () => cachedDataFetch,
			onSome: (data) => Effect.succeed(data),
		})
	)
);
```

## Best Practices

- Choose appropriate timeout duration based on operation characteristics
- Use `timeoutOption` for graceful timeout handling
- Consider operation interruptibility when setting timeouts
- Implement fallback strategies for timeout scenarios
- Use shorter timeouts for user-facing operations
