# The Effect Type

The Effect type is the cornerstone of the Effect ecosystem, representing an immutable, lazy description of a workflow that can succeed, fail, or require dependencies.

## Type Signature

```typescript
Effect<Success, Error, Requirements>;
```

### Type Parameters

- **Success** (`A`): Type of the successful result
- **Error** (`E`): Type of expected errors
- **Requirements** (`R`): Services/context needed for execution

### Key Characteristics

- **Immutable data structure**: Effects don't mutate existing state
- **Lazy evaluation**: Effects are descriptions, not executions
- **Executed by the Effect Runtime System**: The runtime handles execution

## Creating Effects

### Synchronous Effects

```typescript
// Always succeeds
const success = Effect.succeed(42);
// Type: Effect<number, never, never>

// Always fails (recoverable)
const failure = Effect.fail("error");
// Type: Effect<never, string, never>

// Side-effectful, no errors
const sideEffect = Effect.sync(() => {
	console.log("hello");
	return "done";
});
// Type: Effect<string, never, never>

// May throw exceptions
const risky = Effect.try(() => JSON.parse(str));
// Type: Effect<unknown, unknown, never>

// Try with custom error mapping
const safeRisky = Effect.try({
	try: () => JSON.parse(str),
	catch: (e) => new ParseError(e),
});
// Type: Effect<unknown, ParseError, never>
```

### Asynchronous Effects

```typescript
// Promise that always resolves
const asyncSuccess = Effect.promise(() => Promise.resolve("hello"));
// Type: Effect<string, never, never>

// Promise that may reject
const asyncRisky = Effect.tryPromise(() => fetch("/api"));
// Type: Effect<Response, unknown, never>

// With custom error mapping
const asyncSafe = Effect.tryPromise({
	try: () => fetch("/api"),
	catch: (e) => new NetworkError(e),
});
// Type: Effect<Response, NetworkError, never>

// Callback-based APIs
const fromCallback = Effect.async<string>((resume) => {
	setTimeout(() => {
		resume(Effect.succeed("done"));
	}, 1000);
});
// Type: Effect<string, never, never>
```

## Type Utilities

Extract information from Effect types:

```typescript
// Extract type parameters
type Success = Effect.Success<typeof program>    // Extract success type
type Error = Effect.Error<typeof program>        // Extract error type
type Context = Effect.Context<typeof program>    // Extract requirements type

// Example usage
const fetchUser = (id: string): Effect.Effect<User, NotFoundError | NetworkError, Database> =>
  // implementation

type UserType = Effect.Success<ReturnType<typeof fetchUser>>  // User
type UserErrors = Effect.Error<ReturnType<typeof fetchUser>>  // NotFoundError | NetworkError
type UserDeps = Effect.Context<ReturnType<typeof fetchUser>>  // Database
```

## Understanding Laziness

Effects are descriptions, not executions:

```typescript
// This creates a description, doesn't execute immediately
const description = Effect.sync(() => {
	console.log("This won't print yet");
	return 42;
});

// Execution happens when you run the effect
const result = Effect.runSync(description);
// Now "This won't print yet" appears in console
```

## Error Channel vs Success Channel

Effects have two separate channels:

```typescript
const program = Effect.gen(function* () {
	// Success channel - normal flow
	const value = yield* Effect.succeed(10);

	// Error channel - failure flow
	if (value < 20) {
		yield* Effect.fail("Too small");
	}

	return value * 2;
});
// Type: Effect<number, string, never>
```

## Requirements/Context

Effects can declare dependencies they need:

```typescript
// Service declaration
class Random extends Context.Tag("Random")<Random, { readonly next: Effect.Effect<number> }>() {}

// Effect that requires Random service
const program = Effect.gen(function* () {
	const random = yield* Random;
	const value = yield* random.next;
	return value > 0.5 ? "heads" : "tails";
});
// Type: Effect<string, never, Random>

// Provide the service to run the effect
const runnable = program.pipe(
	Effect.provideService(Random, {
		next: Effect.sync(Math.random),
	})
);
// Type: Effect<string, never, never>
```

## Transforming Effects

### Map Operations

```typescript
const doubled = Effect.map(Effect.succeed(21), (n) => n * 2);
// Type: Effect<number, never, never>

const errorMapped = Effect.mapError(Effect.fail("error"), (msg) => new Error(msg));
// Type: Effect<never, Error, never>
```

### FlatMap (Chain) Operations

```typescript
const chained = Effect.flatMap(Effect.succeed(5), (n) =>
	n > 0 ? Effect.succeed(n * 2) : Effect.fail("negative")
);
// Type: Effect<number, string, never>
```

## Running Effects

Effects must be executed by the runtime:

```typescript
// Synchronous execution (must be sync + error-free)
const result = Effect.runSync(Effect.succeed(42));

// Returns Exit<A, E> with success/failure information
const exit = Effect.runSyncExit(effect);

// Convert to Promise
const promise = Effect.runPromise(effect);

// Promise with Exit information
const promiseExit = Effect.runPromiseExit(effect);

// Background execution (returns Fiber)
const fiber = Effect.runFork(effect);
```

## Effect Composition

Effects compose naturally:

```typescript
const pipeline = Effect.gen(function* () {
	const input = yield* getInput();
	const validated = yield* validate(input);
	const processed = yield* process(validated);
	const result = yield* save(processed);
	return result;
});
```

## Type Inference

TypeScript infers Effect types automatically:

```typescript
const program = Effect.gen(function* () {
	const a = yield* Effect.succeed(1); // a: number
	const b = yield* Effect.fail("error"); // never reached, but b would be never
	return a + 10;
});
// Type: Effect<number, string, never>
```

## Best Practices

### 1. Use Meaningful Error Types

```typescript
// ❌ Generic errors
const bad = Effect.fail("something went wrong");

// ✅ Specific error types
class ValidationError extends Data.TaggedError("ValidationError")<{
	field: string;
	value: unknown;
}> {}

const good = Effect.fail(new ValidationError({ field: "email", value: input }));
```

### 2. Leverage Type Narrowing

```typescript
const safeOperation = Effect.gen(function* () {
	const value = yield* getOptionalValue();

	if (Option.isNone(value)) {
		yield* Effect.fail(new NotFoundError());
	}

	// TypeScript knows value is Some here
	return processValue(value.value);
});
```

### 3. Keep Effects Focused

```typescript
// ❌ Too many responsibilities
const bigEffect = Effect.gen(function* () {
	const user = yield* fetchUser();
	const orders = yield* fetchOrders();
	const processed = yield* processOrders(orders);
	const saved = yield* saveResults(processed);
	yield* sendNotification(user);
	return saved;
});

// ✅ Composed smaller effects
const userWorkflow = Effect.gen(function* () {
	const user = yield* fetchUser();
	const processedOrders = yield* processUserOrders(user.id);
	yield* notifyUser(user, processedOrders);
	return processedOrders;
});
```

## Common Patterns

### Resource Management

```typescript
const withDatabase = Effect.gen(function* () {
	const db = yield* acquireConnection();

	yield* Effect.addFinalizer(() => Effect.sync(() => db.close()));

	return yield* useDatabase(db);
});
```

### Error Recovery

```typescript
const resilientOperation = Effect.gen(function* () {
	return yield* primaryOperation().pipe(
		Effect.retry({ times: 3 }),
		Effect.orElse(() => fallbackOperation()),
		Effect.orElseSucceed(() => defaultValue)
	);
});
```

## Next Steps

Now that you understand the Effect type, learn about:

- [Generators](generators.md) for async/await-like syntax
- [Error Management](../error-management/) for comprehensive error handling
- [Services & Layers](../requirements-management/) for dependency injection
