# Error Channel Operations

Operations that transform, inspect, and handle errors in the error channel without affecting the success path.

## Core Concepts

- **Error Channel**: Separate channel for handling failures
- **Error Transformation**: Modify error types without changing success/failure status
- **Error Inspection**: Observe errors without altering effect behavior

## Key Operations

### Map Operations

```typescript
// Transform error types
const program = effect.pipe(
	Effect.mapError((error: DatabaseError) => new ApplicationError(error.message))
);

// Transform both channels
const program = effect.pipe(
	Effect.mapBoth({
		onFailure: (error) => new CustomError(error),
		onSuccess: (value) => value.toString(),
	})
);
```

### Error Inspection Methods

```typescript
// Inspect failures without modification
const program = effect.pipe(Effect.tapError((error) => Console.log(`Error occurred: ${error}`)));

// Inspect errors by tag
const program = effect.pipe(
	Effect.tapErrorTag("ValidationError", (error) =>
		Console.log(`Validation failed: ${error.message}`)
	)
);

// Inspect complete error cause
const program = effect.pipe(Effect.tapErrorCause((cause) => Console.log("Full cause:", cause)));

// Inspect defects specifically
const program = effect.pipe(Effect.tapDefect((defect) => Console.log("Unexpected error:", defect)));
```

### Filtering Strategies

```typescript
// Fail with custom error
const program = effect.pipe(
	Effect.filterOrFail(
		(value) => value > 0,
		() => new ValidationError("Must be positive")
	)
);

// Terminate on predicate failure
const program = effect.pipe(
	Effect.filterOrDie(
		(value) => value > 0,
		() => new Error("Critical validation failed")
	)
);

// Execute alternative effect
const program = effect.pipe(
	Effect.filterOrElse(
		(value) => value > 0,
		() => Effect.succeed(1) // fallback value
	)
);
```

## Best Practices

- Use tap methods for side effects without altering behavior
- Choose appropriate filtering strategy based on error severity
- Leverage `mapError` for consistent error type transformations
- Use `tapErrorCause` for comprehensive error analysis
