# Pattern Matching

Pattern matching provides sophisticated ways to handle success and failure scenarios with custom logic.

## Core Concepts

- **Outcome Handling**: Process both success and failure cases
- **Side Effect Integration**: Perform actions based on results
- **Cause Analysis**: Detailed error cause inspection

## Key Operations

### Basic Matching

```typescript
// Simple success/failure handling
const program = effect.pipe(
	Effect.match({
		onFailure: (error) => `Operation failed: ${error.message}`,
		onSuccess: (value) => `Operation succeeded: ${value}`,
	})
);
```

### Effectful Matching

```typescript
// Handlers that perform additional effects
const program = effect.pipe(
	Effect.matchEffect({
		onFailure: (error) => Console.log(`Error: ${error}`).pipe(Effect.as("Error handled")),
		onSuccess: (value) => Console.log(`Success: ${value}`).pipe(Effect.as("Success handled")),
	})
);
```

### Cause-Level Matching

```typescript
// Detailed error cause analysis
const program = effect.pipe(
	Effect.matchCause({
		onFailure: (cause) => {
			if (cause._tag === "Fail") {
				return `Business logic error: ${cause.error}`;
			} else if (cause._tag === "Die") {
				return `Unexpected error: ${cause.defect}`;
			} else {
				return "Operation interrupted";
			}
		},
		onSuccess: (value) => `Success: ${value}`,
	})
);

// Effectful cause matching
const program = effect.pipe(
	Effect.matchCauseEffect({
		onFailure: (cause) =>
			cause._tag === "Die"
				? Console.log("Critical error occurred").pipe(Effect.as("System alert sent"))
				: Console.log("Recoverable error").pipe(Effect.as("Error logged")),
		onSuccess: (value) => Console.log("Operation completed").pipe(Effect.as(value)),
	})
);
```

## Best Practices

- Use `match` for simple success/failure handling without side effects
- Use `matchEffect` when handlers need to perform additional effects
- Use `matchCause` for detailed error analysis and differentiated handling
- Prefer pattern matching over multiple catch blocks for clarity
