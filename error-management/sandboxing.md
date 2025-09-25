# Sandboxing

Sandboxing exposes detailed error causes for comprehensive error inspection and recovery.

## Core Concepts

- **Error Cause Exposure**: Transform effects to reveal full error information
- **Granular Error Handling**: Handle different error types distinctly
- **Error Recovery**: Implement sophisticated recovery strategies

## Key Operations

### Basic Sandboxing

```typescript
// Transform Effect<A, E, R> to Effect<A, Cause<E>, R>
const sandboxed = Effect.sandbox(task);

const program = sandboxed.pipe(
	Effect.catchTags({
		Die: (cause) => Console.log(`Defect: ${cause.defect}`),
		Interrupt: (cause) => Console.log(`Interrupted: ${cause.fiberId}`),
		Fail: (cause) => Console.log(`Error: ${cause.error}`),
	})
);

// Restore original error handling
const restored = Effect.unsandbox(sandboxedEffect);
```

## Error Types Handled

- **Die**: Unexpected runtime errors (defects)
- **Interrupt**: Fiber interruption events
- **Fail**: Recoverable, expected errors

## Practical Example

```typescript
const robustOperation = Effect.sandbox(riskyOperation).pipe(
	Effect.catchTags({
		Die: (cause) =>
			// Log critical error and provide fallback
			Console.log(`Critical error: ${cause.defect}`).pipe(
				Effect.zipRight(Effect.succeed(fallbackValue))
			),
		Interrupt: (cause) =>
			// Handle interruption gracefully
			Console.log(`Operation interrupted: ${cause.fiberId}`).pipe(
				Effect.zipRight(Effect.fail(new InterruptionError()))
			),
		Fail: (cause) =>
			// Handle business logic errors
			Effect.succeed(handleBusinessError(cause.error)),
	})
);
```

## Best Practices

- Use sandboxing when comprehensive error context is needed
- Implement specific handlers for each error type
- Use `unsandbox` to restore normal error handling after inspection
- Consider sandboxing for critical operations requiring detailed error analysis
