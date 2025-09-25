# Exit

Exit represents the result of running an Effect workflow, providing rich error information beyond simple success/failure.

## Core Concepts

- **Success**: Contains a successful value of type `A`
- **Failure**: Contains a detailed `Cause` of type `E`
- **Rich Error Context**: Captures interruptions, defects, and composite errors
- **Pattern Matching**: Type-safe result handling

## Creating Exit Values

```typescript
import { Exit, Cause } from "effect";

// Successful exit
const success = Exit.succeed(42);
const successString = Exit.succeed("Hello, World!");

// Failed exit with simple error
const failure = Exit.fail("Something went wrong");

// Failed exit with detailed cause
const failureWithCause = Exit.failCause(Cause.fail("Database connection failed"));

// Exit from interruption
const interrupted = Exit.interrupt(FiberId.make(1, 0));

// Exit from defect (unexpected error)
const defect = Exit.die(new Error("Unexpected runtime error"));
```

## Pattern Matching

```typescript
const handleExit = <A, E>(exit: Exit.Exit<A, E>) =>
	Exit.match(exit, {
		onFailure: (cause) => {
			console.error(`Failed: ${Cause.pretty(cause)}`);
			return "Error occurred";
		},
		onSuccess: (value) => {
			console.log(`Succeeded with: ${value}`);
			return value;
		},
	});

// Alternative pattern matching
const processExit = <A, E>(exit: Exit.Exit<A, E>) => {
	if (Exit.isSuccess(exit)) {
		return `Success: ${exit.value}`;
	} else {
		return `Failure: ${Cause.pretty(exit.cause)}`;
	}
};
```

## Exit Operations

```typescript
// Transform success values
const mappedExit = Exit.map(Exit.succeed(10), (n) => n * 2); // Exit.succeed(20)

// Transform failure causes
const mappedFailure = Exit.mapError(Exit.fail("error"), (msg) => `Transformed: ${msg}`);

// Flat mapping
const flatMapped = Exit.flatMap(Exit.succeed(5), (n) =>
	n > 0 ? Exit.succeed(n * 2) : Exit.fail("Non-positive")
);

// Combining exits
const exit1 = Exit.succeed(10);
const exit2 = Exit.succeed(20);
const combined = Exit.zipWith(exit1, exit2, (a, b) => a + b); // Exit.succeed(30)
```

## Working with Effect Results

```typescript
// Convert Effect to Exit
const effectToExit = <A, E, R>(effect: Effect.Effect<A, E, R>) => Effect.exit(effect);

// Example usage
const program = Effect.gen(function* () {
	const result = yield* Effect.tryPromise({
		try: () => fetch("/api/data").then((r) => r.json()),
		catch: (error) => new Error(`Fetch failed: ${error}`),
	});

	return result;
});

const handleResult = Effect.gen(function* () {
	const exit = yield* Effect.exit(program);

	return Exit.match(exit, {
		onFailure: (cause) => {
			// Log detailed error information
			yield * Effect.logError(`Request failed: ${Cause.pretty(cause)}`);
			return { success: false, error: Cause.pretty(cause) };
		},
		onSuccess: (data) => {
			yield * Effect.logInfo("Request succeeded");
			return { success: true, data };
		},
	});
});
```
