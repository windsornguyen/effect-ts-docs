# Cause

**Purpose**: Comprehensive error representation with context and stack traces.

## When to Use

- Detailed error logging
- Concurrent error handling
- Error analysis and debugging
- Complex error scenarios

## Cause Types

```typescript
// Expected failure
Cause.fail("validation error");

// Unexpected defect
Cause.die("system crash");

// Interruption
Cause.interrupt(fiberId);

// Sequential errors
Cause.sequential(cause1, cause2);

// Parallel errors
Cause.parallel(cause1, cause2);
```

## Inspection

```typescript
// Extract failures
const failures = Cause.failures(cause);

// Extract defects
const defects = Cause.defects(cause);

// Check if interrupted
const isInterrupted = Cause.isInterrupted(cause);

// Pretty print
console.log(Cause.pretty(cause));
```

## Pattern for Error Analysis

```typescript
const analyzeCause = (cause: Cause<Error>) => {
	// Check cause type
	if (Cause.isFailure(cause)) {
		console.log("Expected:", cause.error);
	} else if (Cause.isDie(cause)) {
		console.log("Defect:", cause.defect);
	} else if (Cause.isInterrupted(cause)) {
		console.log("Interrupted:", cause.fiberId);
	}

	// Get all errors
	const allErrors = [...Cause.failures(cause), ...Cause.defects(cause)];
};
```

## Integration Example

```typescript
// Option -> Either -> Effect
const processData = (id: string) =>
	findById(id).pipe(
		// Returns Option
		Option.match({
			onSome: (data) => Either.right(data),
			onNone: () => Either.left("Not found"),
		}),
		Either.match({
			onLeft: (err) => Effect.fail(err),
			onRight: (data) => Effect.succeed(data),
		})
	);
```
