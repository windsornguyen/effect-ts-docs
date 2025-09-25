# Effect Documentation Notes

This document contains comprehensive notes on Effect's features and patterns, organized by topic.

## Table of Contents

### Core Concepts

- [Getting Started](#getting-started)
- [The Effect Type](#the-effect-type)
- [Creating Effects](#creating-effects)
- [Running Effects](#running-effects)
- [Using Generators](#using-generators)

### Error Management

- [Expected Errors](#expected-errors)
- [Unexpected Errors](#unexpected-errors)
- [Error Accumulation](#error-accumulation)
- [Retrying](#retrying)
- [Fallback](#fallback)

### Concurrency

- [Basic Concurrency](#basic-concurrency)
- [Fibers](#fibers)
- [Queue](#queue)
- [Deferred](#deferred)
- [Semaphore](#semaphore)

### Data Types

- [Option](#option)
- [Either](#either)
- [Chunk](#chunk)
- [Exit](#exit)
- [Cause](#cause)

### Schema

- [Introduction to Schema](#introduction-to-schema)
- [Basic Usage](#basic-usage)
- [Transformations](#transformations)
- [Filters](#filters)
- [Error Messages](#error-messages)

### Requirements Management

- [Services](#services)
- [Layers](#layers)
- [Layer Memoization](#layer-memoization)
- [Default Services](#default-services)

### Platform

- [Introduction to Platform](#introduction-to-platform)
- [FileSystem](#filesystem)
- [Command](#command)
- [KeyValueStore](#keyvaluestore)

### Observability

- [Logging](#logging)
- [Metrics](#metrics)
- [Tracing](#tracing)
- [Supervisor](#supervisor)

### State Management

- [Ref](#ref)
- [SynchronizedRef](#synchronizedref)
- [SubscriptionRef](#subscriptionref)

### Streaming

- [Introduction to Streams](#introduction-to-streams)
- [Creating Streams](#creating-streams)
- [Consuming Streams](#consuming-streams)
- [Stream Operations](#stream-operations)

---

## Notes by Topic

### Batching

**Purpose**: Optimize performance by combining multiple similar requests into a single API call.

**Key Benefits**:

- Reduces network overhead
- Minimizes API request count
- Improves application performance

**Core Concepts**:

1. **Request**: A structured data model representing an API request
2. **RequestResolver**: Handles how requests are processed, especially in batch

**Implementation Example**:

```typescript
// Define a batched request
interface GetUserById extends Request<User, GetUserError> {
	readonly id: number;
}

// Create a batched resolver
const GetUserByIdResolver = RequestResolver.makeBatched((requests: readonly GetUserById[]) =>
	Effect.tryPromise(() =>
		fetch("/getUserByIdBatch", {
			method: "POST",
			body: JSON.stringify({
				users: requests.map((req) => ({ id: req.id })),
			}),
		}).then((res) => res.json())
	)
);
```

**Key APIs**:

- `Request.tagged()` - Create typed request constructors
- `RequestResolver.makeBatched()` - Create batch-capable resolvers
- `Effect.request()` - Execute requests through resolvers
- `Effect.forEach()` - Process collections with concurrency control

**Best Practices**:

- Design requests to be comparable (for deduplication)
- Implement batching where backend supports it
- Use typed requests for type safety
- Handle errors explicitly

### Configuration

**Purpose**: Declarative way to specify and manage application settings with flexible loading and validation.

**Core Concepts**:

1. **Config**: Frontend for defining configuration requirements
2. **ConfigProvider**: Backend for loading configuration from various sources

**Built-in Config Types**:

- `Config.string(name)` - Read as string
- `Config.number(name)` - Read as floating-point
- `Config.boolean(name)` - Read as true/false
- `Config.integer(name)` - Read as whole number
- `Config.date(name)` - Parse into Date object
- `Config.redacted(name)` - Handle sensitive values securely

**Basic Usage**:

```typescript
const program = Effect.gen(function* () {
	const host = yield* Config.string("HOST");
	const port = yield* Config.number("PORT");
	const apiKey = yield* Config.redacted("API_KEY");
});
```

**Advanced Features**:

1. **Validation**:

```typescript
Config.string("NAME").pipe(
	Config.validate({
		message: "Expected a string at least 4 characters long",
		validation: (s) => s.length >= 4,
	})
);
```

2. **Default Values**:

```typescript
Config.number("PORT").pipe(Config.withDefault(8080));
```

3. **Redaction** (for sensitive data):

```typescript
const apiKey = yield * Config.redacted("API_KEY");
// Value is hidden from logs and toString()
```

4. **Complex Types**:

```typescript
// Arrays
Config.array(Config.string("TAGS"));

// HashSets (unique values)
Config.hashSet(Config.string("FEATURES"));

// HashMaps
Config.hashMap(Config.string, ":");
```

**ConfigProvider Sources**:

- Environment variables (default)
- JSON files
- Nested configuration
- Custom providers

**Best Practices**:

- Use redacted for sensitive values
- Apply validation for critical configs
- Provide sensible defaults
- Keep configuration declarative

### Runtime Introduction

**Purpose**: System responsible for executing Effect programs, transforming blueprints into actual execution.

**Core Components**:

1. **Context<R>** - Provides required resources/services
2. **FiberRefs** - Tracks fiber-specific state (like thread-local storage)
3. **RuntimeFlags** - Configures runtime behavior (interruption, tracing, etc.)

**Execution Flow**:

```
┌────────────────────────────────┐
│  Context<R> + Effect<A, E, R>  │
└────────────────────────────────┘
               │
               ▼
┌────────────────────────────────┐
│      Effect Runtime System     │
└────────────────────────────────┘
               │
               ▼
┌────────────────────────────────┐
│          Exit<A, E>            │
└────────────────────────────────┘
```

**Runtime Responsibilities**:

- Execute program steps in a loop
- Handle both expected and unexpected errors
- Manage concurrency through fiber creation
- Ensure cooperative yielding
- Manage resource cleanup
- Handle async operations transparently

**Creating Runtimes**:

1. **Default Runtime** (most common):

```typescript
import { Effect } from "effect";
// Uses default runtime automatically
```

2. **Custom Runtime**:

```typescript
const runtime = Runtime.make({
	context: Context.make(MyService, myServiceImpl),
	fiberRefs: FiberRefs.empty(),
	runtimeFlags: RuntimeFlags.none,
});
```

3. **ManagedRuntime** (for top-level apps):

```typescript
const runtime = ManagedRuntime.make(Layer.merge(DatabaseLive, LoggerLive));
runtime.runSync(program);
```

**Key Runtime Functions**:

- `Runtime.runPromise(effect)` - Convert to Promise
- `Runtime.runFork(effect)` - Execute in background
- `Runtime.runSync(effect)` - Synchronous execution
- `Runtime.runCallback(effect, callback)` - With completion callback

**Best Practices**:

- Use default runtime unless specific needs
- Use ManagedRuntime for applications
- Configure runtime at application boundaries
- Avoid runtime configuration in library code

## Getting Started

### The Effect Type

**Purpose**: Immutable, lazy description of a workflow that can succeed, fail, or require dependencies.

**Type Signature**: `Effect<Success, Error, Requirements>`

- **Success**: Type of the successful result
- **Error**: Type of expected errors
- **Requirements**: Services/context needed

**Key Characteristics**:

- Immutable data structure
- Lazy evaluation (description, not execution)
- Executed by the Effect Runtime System

**Type Utilities**:

```typescript
// Extract type parameters
type Success = Effect.Success<typeof program>;
type Error = Effect.Error<typeof program>;
type Context = Effect.Context<typeof program>;
```

### Creating Effects

**Synchronous Effects**:

```typescript
// Always succeeds
Effect.succeed(42);

// Always fails (recoverable)
Effect.fail("error");

// Side-effectful, no errors
Effect.sync(() => console.log("hello"));

// May throw exceptions
Effect.try(() => JSON.parse(str));

// Try with custom error mapping
Effect.try({
	try: () => JSON.parse(str),
	catch: (e) => new ParseError(e),
});
```

**Asynchronous Effects**:

```typescript
// Promise that always resolves
Effect.promise(() => fetch("/api"));

// Promise that may reject
Effect.tryPromise(() => fetch("/api"));

// With custom error mapping
Effect.tryPromise({
	try: () => fetch("/api"),
	catch: (e) => new NetworkError(e),
});

// Callback-based APIs
Effect.async<string>((resume) => {
	setTimeout(() => {
		resume(Effect.succeed("done"));
	}, 1000);
});
```

### Running Effects

**Execution Methods**:

```typescript
// Synchronous execution (must be sync + error-free)
Effect.runSync(effect);

// Returns Exit<A, E>
Effect.runSyncExit(effect);

// Convert to Promise
Effect.runPromise(effect);

// Promise with Exit
Effect.runPromiseExit(effect);

// Background execution (returns Fiber)
Effect.runFork(effect);
```

**Execution Flow**:

1. Effect creates a description
2. Runtime executes the description
3. Returns result or handles errors

**Best Practices**:

- Use `runFork` as default choice
- Run effects at application boundaries
- Use async methods for most scenarios

### Using Generators

**Purpose**: Async/await-like syntax with enhanced error handling and control flow.

**Basic Syntax**:

```typescript
const program = Effect.gen(function* () {
	const a = yield* Effect.succeed(1);
	const b = yield* Effect.succeed(2);
	return a + b;
});
```

**Error Handling**:

```typescript
Effect.gen(function* () {
	const user = yield* getUserById(id);

	if (!user) {
		return yield* Effect.fail(new UserNotFound());
	}

	return user.name;
});
```

**Control Flow**:

```typescript
Effect.gen(function* () {
	// Conditionals
	if (yield* checkCondition) {
		yield* doSomething;
	}

	// Loops
	for (const item of items) {
		yield* processItem(item);
	}

	// Early return
	if (yield* shouldStop) {
		return "stopped";
	}
});
```

**Key Features**:

- Short-circuits on first error
- Full TypeScript type inference
- Supports all control flow constructs
- `yield*` unwraps Effect values

**Configuration**:

```json
// tsconfig.json
{
	"compilerOptions": {
		"downlevelIteration": true,
		// or
		"target": "es2015"
	}
}
```

## Error Management

### Expected Errors

**Purpose**: Track and handle anticipated failures at the type level.

**Core Concepts**:

- Errors tracked in Effect's "Error channel"
- Type system captures potential error types
- Compile-time error handling verification

**Key APIs**:

```typescript
// Transform to Either (preserves error info)
Effect.either: Effect<A, E, R> -> Effect<Either<A, E>, never, R>

// Transform to Option (discards error info)
Effect.option: Effect<A, E, R> -> Effect<Option<A>, never, R>

// Handle all errors
Effect.catchAll((error) => Effect.succeed(fallback))

// Handle specific errors
Effect.catchSome((error) => {
  if (error._tag === "NetworkError") {
    return Option.some(Effect.succeed("offline"))
  }
  return Option.none()
})

// Handle specific error tags
Effect.catchTag("NetworkError", (error) =>
  Effect.succeed("offline")
)
```

**Tagged Errors Pattern**:

```typescript
class HttpError extends Data.TaggedError("HttpError")<{
	status: number;
	message: string;
}> {}

class ValidationError extends Data.TaggedError("ValidationError")<{
	field: string;
	message: string;
}> {}

const program = Effect.gen(function* () {
	const data = yield* validate(input).pipe(
		Effect.mapError(
			() =>
				new ValidationError({
					field: "email",
					message: "Invalid format",
				})
		)
	);
	return data;
});
```

### Unexpected Errors (Defects)

**Purpose**: Handle critical, unrecoverable errors that should terminate execution.

**Core Concepts**:

- Defects are not tracked in type system
- Should rarely be recovered from
- Used for programming errors and critical failures

**Key APIs**:

```typescript
// Create defects
Effect.die("Critical error");
Effect.dieMessage("System failure");

// Convert failure to defect
someEffect.pipe(Effect.orDie);

// With custom message
someEffect.pipe(Effect.orDieWith((error) => new Error(`Fatal: ${error}`)));

// Rare: Handle defects
Effect.catchAllDefect((defect) => {
	console.error("Defect caught:", defect);
	return Effect.fail("SystemError");
});
```

**Best Practices**:

- Only catch defects at system boundaries
- Log/report rather than recover
- Use for non-recoverable scenarios

### Retrying

**Purpose**: Handle transient failures with configurable retry strategies.

**Basic Retry**:

```typescript
// Retry up to 5 times
Effect.retry(task, { times: 5 });

// Retry with schedule
const policy = Schedule.exponential("100 millis");
Effect.retry(task, policy);

// Retry with condition
Effect.retry(task, {
	while: (error) => error._tag === "NetworkError",
});

// Until specific condition
Effect.retry(task, {
	until: (error) => error.status === 404,
});
```

**Advanced Patterns**:

```typescript
// Exponential backoff with jitter
const retryPolicy = pipe(
	Schedule.exponential("100 millis"),
	Schedule.jittered,
	Schedule.whileInput((error) => error._tag === "RateLimitError")
);

// Retry with fallback
Effect.retryOrElse(primaryOperation, retryPolicy, (error, retriesCount) => fallbackOperation);
```

### Fallback Strategies

**Purpose**: Provide alternative paths when operations fail.

**Key APIs**:

```typescript
// Try alternative effect
primary.pipe(Effect.orElse(() => secondary));

// Replace with error
effect.pipe(Effect.orElseFail(() => "Custom error"));

// Replace with success value
effect.pipe(Effect.orElseSucceed(() => defaultValue));

// Try multiple sequentially
Effect.firstSuccessOf([
	fetchFromCache,
	fetchFromPrimary,
	fetchFromSecondary,
	Effect.succeed(defaultData),
]);
```

**Real-world Pattern**:

```typescript
const getUserData = (userId: string) =>
	Effect.gen(function* () {
		const data = yield* pipe(
			fetchFromCache(userId),
			Effect.orElse(() =>
				fetchFromAPI(userId).pipe(
					Effect.retry({ times: 3 }),
					Effect.tap((data) => saveToCache(userId, data))
				)
			),
			Effect.orElseSucceed(() => ({
				id: userId,
				name: "Unknown User",
				cached: false,
			}))
		);
		return data;
	});
```

**Best Practices**:

- Use fallbacks for user experience
- Chain fallbacks for critical operations
- Provide meaningful defaults
- Consider performance implications

## Concurrency

### Basic Concurrency

**Purpose**: Control parallel execution with flexible concurrency options.

**Concurrency Modes**:

```typescript
// Sequential (default) - one at a time
Effect.all([task1, task2, task3]);

// Numbered - limit concurrent tasks
Effect.all([task1, task2, task3], { concurrency: 2 });

// Unbounded - all at once
Effect.all([task1, task2, task3], { concurrency: "unbounded" });

// Inherit - use context setting
Effect.all([task1, task2, task3], { concurrency: "inherit" });
```

**Error Handling Options**:

```typescript
// Default: fail fast on first error
Effect.all([...], { mode: "default" })

// Either: collect all results as Either
Effect.all([...], { mode: "either" })

// Validate: collect all errors and successes
Effect.all([...], { mode: "validate" })
```

**Racing Effects**:

```typescript
// First to complete wins
Effect.race(task1, task2)

// All must complete (concurrent)
Effect.zip(task1, task2)

// Custom racing logic
Effect.raceWith(task1, task2, {
  onSelfDone: (exit1, fiber2) => ...,
  onOtherDone: (exit2, fiber1) => ...
})
```

### Fibers

**Purpose**: Lightweight virtual threads for concurrent execution.

**Core Concepts**:

- Every Effect runs on a fiber
- Support structured concurrency
- Interruption-safe with cleanup

**Creating Fibers**:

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

**Managing Fibers**:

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

**Fiber Lifecycle**:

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

### Queue

**Purpose**: Type-safe in-memory queues with back-pressure.

**Queue Types**:

```typescript
// Bounded - blocks when full
const bounded = yield * Queue.bounded<string>(10);

// Dropping - discards new items when full
const dropping = yield * Queue.dropping<string>(10);

// Sliding - removes old items for new
const sliding = yield * Queue.sliding<string>(10);

// Unbounded - no limit
const unbounded = yield * Queue.unbounded<string>();
```

**Core Operations**:

```typescript
// Add items
yield * Queue.offer(queue, item);
yield * Queue.offerAll(queue, [item1, item2]);

// Take items (blocking)
const item = yield * Queue.take(queue);
const items = yield * Queue.takeN(queue, 5);
const upTo = yield * Queue.takeUpTo(queue, 5);

// Non-blocking
const maybe = yield * Queue.poll(queue);

// Inspection
const size = yield * Queue.size(queue);
const isEmpty = yield * Queue.isEmpty(queue);
```

**Producer-Consumer Pattern**:

```typescript
const program = Effect.gen(function* () {
	const queue = yield* Queue.bounded<number>(100);

	// Producer
	const producer = yield* Effect.fork(
		Effect.repeat(Queue.offer(queue, Math.random()), Schedule.fixed("100 millis"))
	);

	// Consumer
	const consumer = yield* Effect.fork(
		Effect.forever(
			Effect.gen(function* () {
				const value = yield* Queue.take(queue);
				yield* processValue(value);
			})
		)
	);

	yield* Fiber.join(Effect.zip(producer, consumer));
});
```

### Deferred

**Purpose**: One-time asynchronous variable for coordination.

**Core Concepts**:

- Can only be completed once
- Type-safe Promise alternative
- Useful for synchronization

**Basic Usage**:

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

**Coordination Pattern**:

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

**Best Practices**:

- Use Deferred for one-time coordination
- Prefer Queue for multiple values
- Consider higher-level primitives first
- Handle completion atomically

## Data Types

### Option

**Purpose**: Represents optional values - either present (`Some`) or absent (`None`).

**When to Use**:

- Initial values that may not exist
- Partial functions with potentially missing results
- Optional fields in data structures
- Replace null/undefined checks

**Creation**:

```typescript
Option.some(42); // Some(42)
Option.none(); // None
Option.fromNullable(value); // Convert nullable
Option.liftPredicate((x) => x > 0)(5); // Some(5)
```

**Transformations**:

```typescript
const doubled = option.pipe(
	Option.map((x) => x * 2),
	Option.filter((x) => x > 10),
	Option.flatMap((x) => Option.some(x + 1))
);
```

**Extraction**:

```typescript
// Pattern matching
Option.match(option, {
	onSome: (value) => `Got: ${value}`,
	onNone: () => "No value",
});

// With default
Option.getOrElse(option, () => 0);

// Throw on None
Option.getOrThrow(option);
```

**Practical Pattern**:

```typescript
interface User {
	id: number;
	email: Option<string>;
	profile: Option<{
		bio: Option<string>;
		avatar: Option<string>;
	}>;
}

// Safe nested access
const bio = user.profile.pipe(
	Option.flatMap((p) => p.bio),
	Option.getOrElse(() => "No bio")
);
```

### Either

**Purpose**: Represents exclusive choice between success (`Right`) or failure (`Left`).

**When to Use**:

- Simple error handling
- Validation operations
- Functions that can fail
- Alternative to exceptions

**Creation**:

```typescript
Either.right(42); // Success
Either.left("error"); // Failure
Either.try(() => JSON.parse(str)); // Catch exceptions
```

**Transformations**:

```typescript
either.pipe(
	Either.map((x) => x * 2), // Transform Right
	Either.mapLeft((e) => `Error: ${e}`), // Transform Left
	Either.mapBoth({
		onLeft: (e) => new Error(e),
		onRight: (v) => v.toString(),
	})
);
```

**Validation Pattern**:

```typescript
const validateAge = (age: number) => (age >= 18 ? Either.right(age) : Either.left("Must be 18+"));

const validateEmail = (email: string) =>
	email.includes("@") ? Either.right(email) : Either.left("Invalid email");

// Combine validations
const validateUser = (age: number, email: string) =>
	Either.all({
		age: validateAge(age),
		email: validateEmail(email),
	});
```

**Pattern Matching**:

```typescript
Either.match(result, {
	onLeft: (error) => console.error(error),
	onRight: (value) => console.log(value),
});
```

### Chunk

**Purpose**: Immutable collection optimized for concatenation performance.

**When to Use**:

- Frequent concatenation operations
- Immutable data requirements
- Concurrent programming
- Large-scale data processing

**Creation**:

```typescript
Chunk.empty<number>();
Chunk.make(1, 2, 3);
Chunk.fromIterable([1, 2, 3]);
Chunk.single(42);
```

**Operations**:

```typescript
// Efficient concatenation
Chunk.appendAll(chunk1, chunk2);
Chunk.prepend(chunk, 0);

// Slicing
Chunk.take(chunk, 5);
Chunk.drop(chunk, 2);
Chunk.slice(chunk, 1, 4);

// Transformation
Chunk.map(chunk, (x) => x * 2);
Chunk.filter(chunk, (x) => x > 0);
Chunk.flatMap(chunk, (x) => Chunk.make(x, x));
```

**Conversion**:

```typescript
// To array
const array = Chunk.toReadonlyArray(chunk);

// From array (safe)
const chunk = Chunk.fromIterable(array);

// From array (fast but unsafe)
const chunk = Chunk.unsafeFromArray(array);
```

**Performance Tips**:

- Use for repeated concatenations
- `unsafeFromArray` for performance (with care)
- Structural sharing for efficiency

### Cause

**Purpose**: Comprehensive error representation with context and stack traces.

**When to Use**:

- Detailed error logging
- Concurrent error handling
- Error analysis and debugging
- Complex error scenarios

**Cause Types**:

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

**Inspection**:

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

**Pattern for Error Analysis**:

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

**Integration Example**:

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

## Schema

### Introduction to Schema

**Purpose**: Type-safe validation and transformation of data from external sources.

**Core Benefits**:

- Runtime validation with compile-time guarantees
- Bidirectional transformations (encode/decode)
- Rich error messages
- Composable schema definitions

**The Rule of Schemas**: `encode(decode(data)) === data`

### Basic Usage

**Primitive Schemas**:

```typescript
import * as S from "@effect/schema/Schema";

// Basic types
S.String; // string validation
S.Number; // number validation
S.Boolean; // boolean validation
S.null; // null validation
S.undefined; // undefined validation

// Literals
S.Literal("apple", "banana", "orange");

// Unions
S.Union(S.String, S.Number);

// Objects
S.Struct({
	name: S.String,
	age: S.Number,
	email: S.optional(S.String),
});

// Arrays
S.Array(S.String);

// Records
S.Record(S.String, S.Number);
```

**Decoding/Encoding**:

```typescript
// Define schema
const User = S.Struct({
	id: S.Number,
	name: S.String,
	email: S.String,
	age: S.optional(S.Number),
});

// Type extraction
type User = S.Schema.Type<typeof User>;

// Decode (parse)
const decodeUser = S.decodeUnknown(User);
const user = decodeUser({ id: 1, name: "John", email: "john@example.com" });

// Encode
const encodeUser = S.encode(User);
const encoded = encodeUser(user);

// With error handling
S.decodeUnknownEither(User)(data).pipe(
	Either.match({
		onLeft: (errors) => console.error(S.formatError(errors)),
		onRight: (user) => console.log(user),
	})
);
```

### Transformations

**Purpose**: Convert between different representations while maintaining type safety.

**Transform (Infallible)**:

```typescript
// String to Date
const DateFromString = S.transform(S.String, S.Date, {
	decode: (s) => new Date(s),
	encode: (d) => d.toISOString(),
});

// Boolean from string literals
const BooleanFromString = S.transform(S.Literal("yes", "no"), S.Boolean, {
	decode: (s) => s === "yes",
	encode: (b) => (b ? "yes" : "no"),
});
```

**Transform with Validation**:

```typescript
const PositiveInt = S.transformOrFail(S.Number, S.Number.pipe(S.int(), S.positive()), {
	decode: (n) =>
		n > 0 && Number.isInteger(n)
			? ParseResult.succeed(n)
			: ParseResult.fail(new ParseResult.Type(ast, n)),
	encode: ParseResult.succeed,
});
```

**Async Transformations**:

```typescript
// Validate against external API
const ValidatedUserId = S.transformOrFail(S.String, S.String.pipe(S.brand("UserId")), {
	decode: (id) =>
		Effect.tryPromise({
			try: () => fetch(`/api/users/${id}`),
			catch: () => new ParseResult.Type(ast, id, "User not found"),
		}).pipe(Effect.map(() => id)),
});
```

### Filters

**Purpose**: Add custom validation logic to schemas.

**Basic Filters**:

```typescript
// String length
const LongString = S.String.pipe(
	S.filter((s) => s.length >= 10, {
		message: () => "String must be at least 10 characters",
	})
);

// Custom validation
const ValidEmail = S.String.pipe(
	S.filter((s) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(s), {
		message: () => "Invalid email format",
	})
);

// Number range
const Percentage = S.Number.pipe(
	S.filter((n) => n >= 0 && n <= 100, {
		message: (n) => `${n} is not a valid percentage`,
	})
);
```

**Filter Return Types**:

- `true` or `undefined` - Pass
- `false` - Fail with default message
- `string` - Fail with custom message
- `ParseResult.ParseIssue` - Detailed error

**Built-in Filters**:

```typescript
// String filters
S.String.pipe(S.minLength(5), S.maxLength(50), S.pattern(/^[A-Z]/));

// Number filters
S.Number.pipe(
	S.int(), // Integer
	S.positive(), // > 0
	S.negative(), // < 0
	S.between(0, 100) // Range
);

// Array filters
S.Array(S.String).pipe(S.minItems(1), S.maxItems(10));
```

**Refinements**:

```typescript
// Type narrowing with refinements
const isEven = (n: number): n is number => n % 2 === 0;

const EvenNumber = S.Number.pipe(
	S.filter(isEven, {
		message: () => "Must be an even number",
	})
);
```

### Real-World Patterns

**API Response Validation**:

```typescript
const ApiResponse = S.Struct({
	data: S.Array(
		S.Struct({
			id: S.String,
			name: S.String,
			createdAt: S.Date,
		})
	),
	pagination: S.Struct({
		page: S.Number,
		total: S.Number,
	}),
	error: S.optional(S.String),
});

// Use in API calls
const fetchUsers = Effect.gen(function* () {
	const response = yield* Http.request.get("/api/users");
	const body = yield* Http.response.json(response);
	return yield* S.decodeUnknown(ApiResponse)(body);
});
```

**Form Validation**:

```typescript
const RegistrationForm = S.Struct({
	username: S.String.pipe(S.minLength(3), S.maxLength(20), S.pattern(/^[a-zA-Z0-9_]+$/)),
	email: S.String.pipe(S.filter(isValidEmail)),
	password: S.String.pipe(S.minLength(8), S.filter(hasUpperCase), S.filter(hasNumber)),
	confirmPassword: S.String,
}).pipe(S.filter((form) => form.password === form.confirmPassword || "Passwords must match"));
```

**Configuration Parsing**:

```typescript
const AppConfig = S.Struct({
	port: S.Number.pipe(S.int(), S.positive()),
	host: S.String,
	database: S.Struct({
		url: S.String,
		poolSize: S.Number.pipe(S.int(), S.positive()),
	}),
	features: S.Record(S.String, S.Boolean),
});

// Load and validate config
const loadConfig = S.decode(AppConfig)(JSON.parse(fs.readFileSync("config.json", "utf8")));
```

## Requirements Management

### Services

**Purpose**: Define reusable components that provide specific functionality with type-safe dependency injection.

**Core Concepts**:

- Services are declared in Effect's `Requirements` type parameter
- Each service has a unique "tag" for identification
- Services must be provided before effect execution

**Defining Services**:

```typescript
// Basic service definition
class Random extends Context.Tag("Random")<
	Random,
	{
		readonly next: Effect.Effect<number>;
		readonly nextInt: (min: number, max: number) => Effect.Effect<number>;
	}
>() {}

// Service with methods
class Logger extends Context.Tag("Logger")<
	Logger,
	{
		readonly log: (message: string) => Effect.Effect<void>;
		readonly error: (message: string) => Effect.Effect<void>;
	}
>() {}
```

**Using Services**:

```typescript
const program = Effect.gen(function* () {
	// Access service
	const random = yield* Random;
	const logger = yield* Logger;

	// Use service methods
	const num = yield* random.next;
	yield* logger.log(`Generated: ${num}`);
});

// Type: Effect<void, never, Random | Logger>
```

**Providing Services**:

```typescript
// Simple implementation
const runnable = program.pipe(
	Effect.provideService(Random, {
		next: Effect.sync(Math.random),
		nextInt: (min, max) => Effect.sync(() => Math.floor(Math.random() * (max - min + 1)) + min),
	}),
	Effect.provideService(Logger, {
		log: (msg) => Effect.sync(() => console.log(msg)),
		error: (msg) => Effect.sync(() => console.error(msg)),
	})
);
```

### Layers

**Purpose**: Constructors for services that manage complex dependencies and initialization.

**Layer Type**: `Layer<RequirementsOut, Error, RequirementsIn>`

**Creating Layers**:

```typescript
// Simple layer (no dependencies)
const ConfigLive = Layer.succeed(Config, {
	apiUrl: "https://api.example.com",
	timeout: 5000,
});

// Layer from effect
const RandomLive = Layer.effect(
	Random,
	Effect.succeed({
		next: Effect.sync(Math.random),
		nextInt: (min, max) => Effect.sync(() => Math.floor(Math.random() * (max - min + 1)) + min),
	})
);

// Layer with dependencies
const LoggerLive = Layer.effect(
	Logger,
	Effect.gen(function* () {
		const config = yield* Config;

		return {
			log: (message) =>
				Effect.sync(() => {
					if (config.logLevel !== "SILENT") {
						console.log(`[${new Date().toISOString()}] ${message}`);
					}
				}),
			error: (message) =>
				Effect.sync(() => {
					console.error(`[ERROR] ${message}`);
				}),
		};
	})
);
```

**Layer Composition**:

```typescript
// Merge layers (combine services)
const AppLayer = Layer.merge(ConfigLive, Layer.merge(RandomLive, LoggerLive));

// Sequential composition
const DatabaseLayer = pipe(
	ConfigLive,
	Layer.provide(ConnectionPoolLive),
	Layer.provide(DatabaseLive)
);

// Using layers
const program = Effect.gen(function* () {
	const db = yield* Database;
	return yield* db.query("SELECT * FROM users");
});

const runnable = Effect.provide(program, DatabaseLayer);
```

**Advanced Patterns**:

```typescript
// Scoped layers (resource management)
const FileSystemLive = Layer.scoped(
	FileSystem,
	Effect.gen(function* () {
		const handle = yield* openFileHandle();

		yield* Effect.addFinalizer(() => Effect.sync(() => handle.close()));

		return {
			read: (path) => Effect.sync(() => handle.read(path)),
			write: (path, data) => Effect.sync(() => handle.write(path, data)),
		};
	})
);

// Layer from class
class LoggerImpl implements Logger.Service {
	constructor(private config: Config.Service) {}

	log(message: string) {
		return Effect.sync(() => {
			console.log(`[${this.config.env}] ${message}`);
		});
	}
}

const LoggerLive = Layer.effect(
	Logger,
	Effect.map(Config, (config) => new LoggerImpl(config))
);
```

**Real-World Example**:

```typescript
// Define services
class Database extends Context.Tag("Database")<
  Database,
  {
    readonly query: <T>(sql: string) => Effect.Effect<T[], DbError>
    readonly transaction: <T>(
      fn: (tx: Transaction) => Effect.Effect<T, DbError>
    ) => Effect.Effect<T, DbError>
  }
>() {}

// Layer with complex setup
const DatabaseLive = Layer.scoped(
  Database,
  Effect.gen(function* () {
    const config = yield* Config
    const pool = yield* createConnectionPool(config.database)

    yield* Effect.addFinalizer(() =>
      Effect.sync(() => pool.end())
    )

    return {
      query: (sql) => Effect.tryPromise({
        try: () => pool.query(sql),
        catch: (e) => new DbError({ cause: e })
      }),
      transaction: (fn) => // ... implementation
    }
  })
)

// Application layer
const MainLayer = Layer.merge(
  ConfigLive,
  Layer.merge(LoggerLive, DatabaseLive)
)

// Use in program
const program = Effect.gen(function* () {
  const db = yield* Database
  const users = yield* db.query("SELECT * FROM users")
  return users
})

Effect.runPromise(Effect.provide(program, MainLayer))
```

**Testing with Layers**:

```typescript
// Test layer
const DatabaseTest = Layer.succeed(Database, {
	query: () => Effect.succeed([{ id: 1, name: "Test User" }]),
	transaction: (fn) => fn(mockTransaction),
});

// Run tests with test layer
const test = Effect.provide(program, DatabaseTest);
```

**Best Practices**:

- Keep service interfaces minimal and focused
- Handle complex dependencies in layers, not services
- Use scoped layers for resource management
- Compose layers to build application architecture
- Replace layers for testing, not services

## Additional Resources

### Effect vs Promise

**Key Differences**:
| Aspect | Promise | Effect |
|--------|---------|--------|
| Evaluation | Eager (runs immediately) | Lazy (runs when executed) |
| Execution | One-shot | Multi-shot (repeatable) |
| Type Safety | No error/dependency tracking | Explicit error & dependency types |
| Concurrency | Basic | Structured with interruption |
| Synchronous | Always async | Sync until async needed |

**Why Effect**:

- **Type-safe errors**: Know exactly what can fail
- **Dependency injection**: Track required services
- **Better composition**: Rich set of operators
- **Repeatable**: Run effects multiple times

**Migration from Promises**:

```typescript
// From Promise
const fetchUser = async (id: string): Promise<User> => {
	const response = await fetch(`/api/users/${id}`);
	if (!response.ok) throw new Error("Failed");
	return response.json();
};

// To Effect
const fetchUser = (id: string): Effect.Effect<User, NetworkError | ParseError> =>
	Effect.gen(function* () {
		const response = yield* Effect.tryPromise({
			try: () => fetch(`/api/users/${id}`),
			catch: () => new NetworkError(),
		});

		if (!response.ok) {
			yield* Effect.fail(new NetworkError());
		}

		return yield* Effect.tryPromise({
			try: () => response.json(),
			catch: () => new ParseError(),
		});
	});
```

### Effect vs fp-ts

**Evolution**: fp-ts is merging with Effect (considered "fp-ts v3")

**What Effect Adds**:

- Built-in runtime with services (Clock, Random, Tracer)
- Fiber-based concurrency
- Resource management
- Interruption support
- Logging, metrics, tracing
- Configuration management
- Stream processing
- Dual APIs for better DX

**Key Improvements**:

```typescript
// fp-ts style
import { pipe } from "fp-ts/function";
import * as TE from "fp-ts/TaskEither";

const program = pipe(
	fetchUser(id),
	TE.chain((user) => updateUser(user)),
	TE.mapLeft(formatError)
);

// Effect style
const program = fetchUser(id).pipe(
	Effect.flatMap((user) => updateUser(user)),
	Effect.mapError(formatError)
);
```

**Bundle Size**: Effect is larger (~25k gzipped min) but includes more features. Use "Micro" module for smaller bundles.

### Common Myths About Effect

**Performance Myths**:

- ❌ "Generators are slow" - Performance similar to async/await
- ❌ "Too much overhead" - Designed for app coordination, not micro-optimizations
- ✅ Reality: Reasonable performance for production applications

**Learning Curve Myths**:

- ❌ "Too complex to learn" - Productive with 10-20 core functions
- ❌ "Like RxJS complexity" - Different goals, Effect focuses on type safety
- ✅ Reality: Gradual learning path, start simple

**Bundle Size Myths**:

- ❌ "Too large for production" - Tree-shaking friendly
- ❌ "Adds too much code" - Can reduce overall code size
- ✅ Reality: ~25k gzipped minimum, scales well

**Core Functions to Start With**:

```typescript
// Creation
Effect.succeed, Effect.fail, Effect.sync, Effect.tryPromise;

// Transformation
Effect.map, Effect.flatMap, Effect.mapError;

// Error handling
Effect.catchAll, Effect.orElse;

// Execution
Effect.runPromise, Effect.runSync;

// Generators
Effect.gen;
```

**When to Use Effect**:

- Complex error handling requirements
- Need for dependency injection
- Concurrent/async coordination
- Type-safe service architectures
- Testable business logic

**When Not to Use Effect**:

- Simple scripts
- Performance-critical hot paths
- Teams resistant to FP concepts

## Code Style

### Branded Types

**Purpose**: Create distinct types with same underlying structure to prevent accidental misuse.

**Nominal Branding** (compile-time only):

```typescript
import { Brand } from "effect";

// Define branded types
type UserId = number & Brand.Brand<"UserId">;
const UserId = Brand.nominal<UserId>();

type ProductId = number & Brand.Brand<"ProductId">;
const ProductId = Brand.nominal<ProductId>();

// Usage
const userId = UserId(123);
const productId = ProductId(456);

// Type error: Cannot assign ProductId to UserId
// const wrong: UserId = productId
```

**Refined Branding** (with runtime validation):

```typescript
// Positive integer brand
type PositiveInt = number & Brand.Brand<"PositiveInt">;
const PositiveInt = Brand.refined<PositiveInt>(
	(n) => Number.isInteger(n) && n > 0,
	(n) => Brand.error(`Expected positive integer, got ${n}`)
);

// Email brand
type Email = string & Brand.Brand<"Email">;
const Email = Brand.refined<Email>(
	(s) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(s),
	(s) => Brand.error(`Invalid email: ${s}`)
);

// Usage
const age = PositiveInt(25); // Success
const email = Email("user@example.com"); // Success
// const invalid = PositiveInt(-5) // Runtime error
```

**Combining Constraints**:

```typescript
type Int = number & Brand.Brand<"Int">;
const Int = Brand.refined<Int>(
	(n) => Number.isInteger(n),
	(n) => Brand.error(`Expected integer, got ${n}`)
);

type Positive = number & Brand.Brand<"Positive">;
const Positive = Brand.refined<Positive>(
	(n) => n > 0,
	(n) => Brand.error(`Expected positive number, got ${n}`)
);

// Combine brands
type PositiveInt = Int & Positive;
const PositiveInt = Brand.all(Int, Positive);
```

### Pattern Matching

**Purpose**: Type-safe conditional logic with exhaustive case handling.

**Basic Pattern Matching**:

```typescript
import { Match } from "effect";

// Type matching
const describeValue = Match.type<string | number | boolean>().pipe(
	Match.when(Match.string, (s) => `string: "${s}"`),
	Match.when(Match.number, (n) => `number: ${n}`),
	Match.when(Match.boolean, (b) => `boolean: ${b}`),
	Match.exhaustive
);

describeValue("hello"); // "string: \"hello\""
describeValue(42); // "number: 42"
```

**Tagged Union Matching**:

```typescript
type Result<A> =
	| { _tag: "loading" }
	| { _tag: "success"; data: A }
	| { _tag: "error"; error: Error };

const renderResult = <A>(result: Result<A>) =>
	Match.value(result).pipe(
		Match.tag("loading", () => "Loading..."),
		Match.tag("success", ({ data }) => `Success: ${data}`),
		Match.tag("error", ({ error }) => `Error: ${error.message}`),
		Match.exhaustive
	);

// Group tags
const isComplete = <A>(result: Result<A>) =>
	Match.value(result).pipe(
		Match.tag("success", "error", () => true),
		Match.tag("loading", () => false),
		Match.exhaustive
	);
```

**Advanced Patterns**:

```typescript
// With predicates
const classifyNumber = Match.type<number>().pipe(
	Match.when(
		(n) => n === 0,
		() => "zero"
	),
	Match.when(
		(n) => n > 0,
		() => "positive"
	),
	Match.when(
		(n) => n < 0,
		() => "negative"
	),
	Match.exhaustive
);

// Excluding values
const matchNonEmpty = Match.type<string>().pipe(
	Match.not("", (s) => `non-empty: ${s}`),
	Match.orElse(() => "empty string")
);

// Return type annotation
const calculate = Match.type<{ op: string; a: number; b: number }>().pipe(
	Match.withReturnType<number>(),
	Match.when({ op: "add" }, ({ a, b }) => a + b),
	Match.when({ op: "mul" }, ({ a, b }) => a * b),
	Match.orElse(() => 0)
);
```

### Dual APIs

**Purpose**: Functions with two signatures for flexibility in usage.

**Understanding Dual APIs**:

```typescript
// Function signature with dual API
declare const map: {
	// Data-last (for piping)
	<A, B>(f: (a: A) => B): <E, R>(self: Effect<A, E, R>) => Effect<B, E, R>;

	// Data-first (direct call)
	<A, E, R, B>(self: Effect<A, E, R>, f: (a: A) => B): Effect<B, E, R>;
};
```

**Usage Patterns**:

```typescript
// Data-last with pipe (complex chains)
const result1 = pipe(
	Effect.succeed(1),
	Effect.map((n) => n + 1),
	Effect.map((n) => n * 2),
	Effect.map((n) => `Result: ${n}`)
);

// Data-first (simple operations)
const doubled = Effect.map(Effect.succeed(5), (n) => n * 2);

// Real-world example
const processUser = (userId: UserId) =>
	pipe(
		fetchUser(userId),
		Effect.map((user) => ({ ...user, lastSeen: Date.now() })),
		Effect.flatMap(updateUser),
		Effect.tap((user) => logActivity(user.id))
	);

// vs simpler operation
const userName = Effect.map(userEffect, (user) => user.name);
```

### Guidelines

**Graceful Application Execution**:

```typescript
import { NodeRuntime } from "@effect/platform-node";

const program = pipe(
	Effect.sync(() => console.log("Starting...")),
	Effect.flatMap(() => mainLogic),
	Effect.ensuring(Effect.sync(() => console.log("Cleanup"))),
	Effect.scoped
);

// Use platform-specific runtime
NodeRuntime.runMain(program);
```

**Explicit Function Calls**:

```typescript
// ✅ ALWAYS use explicit functions
Effect.map(value, (x) => transform(x));
Effect.filter(list, (item) => predicate(item));

// ❌ AVOID point-free style
Effect.map(value, transform);
Effect.filter(list, predicate);

// Why? Prevents:
// - Type inference issues
// - Unclear stack traces
// - Function overload problems
// - Debugging difficulties
```

**Best Practices Summary**:

1. **Use branded types** for domain modeling
2. **Pattern match** for complex conditionals
3. **Choose dual API variant** based on context
4. **Write explicit code** over clever abstractions
5. **Use platform runtimes** for proper lifecycle

**Common Patterns**:

```typescript
// Domain modeling with brands
type CustomerId = string & Brand.Brand<"CustomerId">;
type OrderId = string & Brand.Brand<"OrderId">;
type Amount = number & Brand.Brand<"Amount">;

// Exhaustive error handling
const handleError = (error: AppError) =>
	Match.value(error).pipe(
		Match.tag("NetworkError", () => retry(3)),
		Match.tag("ValidationError", () => Effect.fail(error)),
		Match.tag("AuthError", () => redirectToLogin()),
		Match.exhaustive
	);

// Flexible API usage
const transform = isComplexChain
	? pipe(data, Effect.map(f1), Effect.map(f2))
	: Effect.map(data, simpleTransform);
```

## State Management

### Ref

**Purpose**: Mutable reference for managing state in concurrent applications.

**Core Concepts**:

- Thread-safe mutable state container
- All operations are effectful
- Safe for concurrent access
- Immutable update patterns

**Basic Operations**:

```typescript
import { Ref } from "effect"

// Create
const counterRef = yield* Ref.make(0)

// Read
const value = yield* Ref.get(counterRef)

// Write
yield* Ref.set(counterRef, 10)

// Update
yield* Ref.update(counterRef, n => n + 1)

// Update and get old value
const old = yield* Ref.getAndUpdate(counterRef, n => n * 2)

// Update and get new value
const new = yield* Ref.updateAndGet(counterRef, n => n * 2)

// Modify with computation
const [oldVal, result] = yield* Ref.modify(counterRef, n => [n * 2, n])
```

**Service Pattern**:

```typescript
// Define state as service
class CounterState extends Context.Tag("CounterState")<CounterState, Ref.Ref<number>>() {}

// Create layer
const CounterStateLive = Layer.effect(CounterState, Ref.make(0));

// Use in program
const increment = Effect.gen(function* () {
	const counter = yield* CounterState;
	yield* Ref.update(counter, (n) => n + 1);
});
```

**Concurrent Example**:

```typescript
const sharedCounter = Effect.gen(function* () {
	const ref = yield* Ref.make(0);

	// Launch 100 concurrent increments
	yield* Effect.all(
		Array.from({ length: 100 }, () => Ref.update(ref, (n) => n + 1)),
		{ concurrency: "unbounded" }
	);

	return yield* Ref.get(ref); // Always 100
});
```

### SynchronizedRef

**Purpose**: Ref with support for effectful updates in concurrent environments.

**Key Difference**: Update functions can perform effects.

**Effectful Updates**:

```typescript
import { SynchronizedRef } from "effect";

// Create
const cacheRef = yield * SynchronizedRef.make<string[]>([]);

// Effectful update
yield *
	SynchronizedRef.updateEffect(cacheRef, (current) =>
		Effect.gen(function* () {
			// Can perform effects during update
			const newData = yield* fetchDataFromAPI();
			return [...current, newData];
		})
	);

// Concurrent effectful updates
const results =
	yield *
	Effect.all(
		[1, 2, 3].map((id) =>
			SynchronizedRef.updateEffect(cacheRef, (cache) =>
				Effect.gen(function* () {
					const data = yield* fetchItem(id);
					return [...cache, data];
				})
			)
		),
		{ concurrency: "unbounded" }
	);
```

**Real-World Pattern**:

```typescript
// Database query cache
const dbCache = yield * SynchronizedRef.make(new Map<string, User>());

const getCachedUser = (id: string) =>
	SynchronizedRef.modifyEffect(dbCache, (cache) =>
		Effect.gen(function* () {
			const cached = cache.get(id);
			if (cached) {
				return [cached, cache] as const;
			}

			// Fetch from database
			const user = yield* queryDatabase(id);
			const newCache = new Map(cache);
			newCache.set(id, user);

			return [user, newCache] as const;
		})
	);
```

### SubscriptionRef

**Purpose**: SynchronizedRef that broadcasts changes to subscribers.

**Core API**:

```typescript
import { SubscriptionRef, Stream } from "effect";

// Create
const stateRef = yield * SubscriptionRef.make(0);

// Access changes stream
const changes: Stream.Stream<number> = stateRef.changes;

// Subscribe to changes
const subscription = Stream.run(
	stateRef.changes,
	Sink.forEach((value) => Console.log(`State changed to: ${value}`))
);

// Update triggers notifications
yield * SubscriptionRef.set(stateRef, 42);
```

**Reactive Pattern**:

```typescript
// Shared application state
interface AppState {
	user: User | null;
	theme: "light" | "dark";
	notifications: Notification[];
}

const appState =
	yield *
	SubscriptionRef.make<AppState>({
		user: null,
		theme: "light",
		notifications: [],
	});

// Different parts subscribe to changes
const userUpdates = Stream.pipe(
	appState.changes,
	Stream.map((state) => state.user),
	Stream.filter((user) => user !== null)
);

const themeUpdates = Stream.pipe(
	appState.changes,
	Stream.map((state) => state.theme),
	Stream.changes // Only emit when theme actually changes
);
```

**Multi-Client Example**:

```typescript
// Server maintaining shared state
const serverState = yield * SubscriptionRef.make({ count: 0 });

// Client handler
const handleClient = (clientId: string) =>
	Effect.gen(function* () {
		// Subscribe to state changes
		const subscription = yield* Effect.fork(
			Stream.run(
				serverState.changes,
				Sink.forEach((state) => sendToClient(clientId, state))
			)
		);

		// Handle client commands
		yield* receiveCommands(clientId, (cmd) =>
			SubscriptionRef.update(serverState, (state) => processCommand(state, cmd))
		);

		// Cleanup on disconnect
		yield* Fiber.interrupt(subscription);
	});
```

**Comparison**:
| Feature | Ref | SynchronizedRef | SubscriptionRef |
|---------|-----|-----------------|-----------------|
| Basic Updates | ✅ | ✅ | ✅ |
| Effectful Updates | ❌ | ✅ | ✅ |
| Change Notifications | ❌ | ❌ | ✅ |
| Use Case | Simple state | Complex updates | Reactive state |

**Best Practices**:

1. Use **Ref** for simple concurrent state
2. Use **SynchronizedRef** when updates need effects
3. Use **SubscriptionRef** for reactive/observable state
4. Wrap in services for dependency injection
5. Prefer immutable update patterns

## Observability

### Logging

**Purpose**: Structured, performance-optimized logging with dynamic control.

**Basic Logging**:

```typescript
// Log levels
Effect.log("info message"); // INFO (default)
Effect.logDebug("debug details"); // DEBUG
Effect.logWarning("warning"); // WARNING
Effect.logError("error occurred"); // ERROR
Effect.logFatal("critical issue"); // FATAL

// With context
Effect.log("Processing order").pipe(
	Effect.annotateLogs("orderId", "12345"),
	Effect.annotateLogs("userId", "user-789")
);
```

**Log Levels Configuration**:

```typescript
import { Logger, LogLevel } from "effect";

// Set minimum log level
const program = myEffect.pipe(Logger.withMinimumLogLevel(LogLevel.Info));

// Per-environment configuration
const productionLogger = Logger.withMinimumLogLevel(
	process.env.NODE_ENV === "production" ? LogLevel.Warning : LogLevel.Debug
);
```

**Structured Logging**:

```typescript
// Add persistent annotations
const serviceLayer = Layer.effect(
	Logger.Logger,
	Effect.map(Logger.Logger, (logger) =>
		logger.pipe(
			Logger.withAnnotations({
				service: "payment-service",
				version: "1.0.0",
			})
		)
	)
);

// Custom logger
const jsonLogger = Logger.make(({ logLevel, message, annotations, timestamp }) => {
	console.log(
		JSON.stringify({
			level: logLevel.label,
			message,
			...annotations,
			timestamp,
		})
	);
});
```

**Span Integration**:

```typescript
// Convert logs to span events
Effect.logInfo("Processing started").pipe(
	Effect.withSpan("process-order", {
		logToSpanEvents: true,
	})
);
```

### Metrics

**Purpose**: Type-safe performance and business metrics collection.

**Metric Types**:

```typescript
import { Metric } from "effect";

// Counter - cumulative values
const requestCount = Metric.counter("http_requests_total", {
	description: "Total HTTP requests",
	bigint: false,
});

// Gauge - point-in-time values
const queueSize = Metric.gauge("queue_size", {
	description: "Current queue size",
});

// Histogram - value distributions
const responseTime = Metric.histogram("response_time_ms", {
	description: "Response time in milliseconds",
	boundaries: [10, 50, 100, 500, 1000],
});

// Summary - statistical distributions
const taskDuration = Metric.summary("task_duration_seconds", {
	description: "Task processing duration",
	quantiles: [0.5, 0.9, 0.99],
	maxAge: "1 hour",
	maxSize: 1000,
});

// Frequency - occurrence counting
const errorTypes = Metric.frequency("error_types", {
	description: "Frequency of error types",
});
```

**Using Metrics**:

```typescript
const processRequest = Effect.gen(function* () {
	// Increment counter
	yield* Metric.increment(requestCount);

	// Update gauge
	yield* Metric.set(queueSize, queue.length);

	// Record histogram value
	const start = Date.now();
	const result = yield* doWork();
	yield* Metric.record(responseTime, Date.now() - start);

	// Track error frequency
	yield* Effect.catchAll(doWork(), (error) =>
		Metric.increment(errorTypes, {
			labels: { errorType: error._tag },
		})
	);

	return result;
});
```

**Tagged Metrics**:

```typescript
// Add labels/tags
const httpRequests = Metric.counter("http_requests").pipe(
	Metric.taggedWith({
		method: "GET",
		endpoint: "/api/users",
	})
);

// Dynamic tags
const recordRequest = (method: string, status: number) =>
	Metric.increment(httpRequests).pipe(Metric.taggedWith({ method, status: status.toString() }));
```

### Tracing

**Purpose**: Distributed request tracking with timing and context.

**Basic Spans**:

```typescript
// Create span
const program = Effect.void.pipe(Effect.withSpan("operation-name"));

// With attributes
Effect.void.pipe(
	Effect.withSpan("database-query", {
		attributes: {
			"db.table": "users",
			"db.operation": "SELECT",
		},
	})
);

// Nested spans
const parentOperation = Effect.gen(function* () {
	yield* Effect.sleep("20 millis");

	yield* childOperation.pipe(Effect.withSpan("child-operation"));
}).pipe(Effect.withSpan("parent-operation"));
```

**Span Annotations**:

```typescript
const traced = Effect.gen(function* () {
	// Add to current span
	yield* Effect.annotateCurrentSpan("user.id", userId);
	yield* Effect.annotateCurrentSpan("request.id", requestId);

	// Add event to span
	yield* Effect.currentSpan.pipe(
		Effect.flatMap((span) =>
			span.event("payment.processed", {
				amount: 100,
				currency: "USD",
			})
		)
	);
});
```

**OpenTelemetry Integration**:

```typescript
import { NodeSdk } from "@effect/opentelemetry";
import { BatchSpanProcessor } from "@opentelemetry/sdk-trace-base";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";

const TracingLayer = NodeSdk.layer(() => ({
	resource: {
		serviceName: "my-service",
		serviceVersion: "1.0.0",
	},
	spanProcessor: new BatchSpanProcessor(
		new OTLPTraceExporter({
			url: "http://localhost:4318/v1/traces",
		})
	),
}));

// Use in program
const program = myEffect.pipe(Effect.provide(TracingLayer));
```

### Production Patterns

**Complete Observability**:

```typescript
const processOrder = (orderId: string) =>
	Effect.gen(function* () {
		// Start span
		yield* Effect.annotateCurrentSpan("order.id", orderId);

		// Log with context
		yield* Effect.log("Processing order").pipe(Effect.annotateLogs({ orderId }));

		// Track metrics
		yield* Metric.increment(ordersProcessed);
		const startTime = yield* Clock.currentTimeMillis;

		try {
			const result = yield* orderService.process(orderId);

			// Success metrics
			yield* Metric.increment(ordersSuccessful);

			return result;
		} catch (error) {
			// Error tracking
			yield* Effect.logError("Order processing failed", error);
			yield* Metric.increment(ordersFailed, {
				labels: { errorType: error._tag },
			});

			throw error;
		} finally {
			// Timing metric
			const duration = yield* Clock.currentTimeMillis.pipe(Effect.map((now) => now - startTime));
			yield* Metric.record(orderProcessingTime, duration);
		}
	}).pipe(Effect.withSpan("process-order"));
```

**Environment Configuration**:

```typescript
const ObservabilityLayer = Layer.merge(
	Layer.merge(
		// Logging
		Logger.replace(
			Logger.defaultLogger,
			process.env.NODE_ENV === "production" ? Logger.json : Logger.pretty
		),
		// Minimum log level
		Logger.minimumLogLevel(process.env.LOG_LEVEL || "INFO")
	),
	// Tracing
	process.env.ENABLE_TRACING === "true" ? TracingLayer : Layer.empty
);
```

**Best Practices**:

1. Use structured logging with consistent fields
2. Choose appropriate metric types for measurements
3. Create meaningful span hierarchies
4. Add context through annotations
5. Configure based on environment
6. Monitor both technical and business metrics
7. Export to visualization tools (Grafana, Jaeger)

## Resource Management

### Scope

**Purpose**: Manages resource lifecycles with automatic cleanup guarantees.

**Core Concepts**:

- Represents resource lifetime
- Automatic cleanup on scope close
- Finalizers for custom cleanup logic
- Safe resource composition

**Basic Scope Usage**:

```typescript
// Scoped effect
const program = Effect.scoped(
	Effect.gen(function* () {
		// Resources acquired here
		const resource = yield* acquireResource();

		// Use resource
		yield* useResource(resource);

		// Automatic cleanup when scope ends
	})
);

// Manual scope management
const manual = Effect.gen(function* () {
	const scope = yield* Scope.make();

	// Use scope
	const result = yield* program.pipe(Effect.provideService(Scope.Scope, scope));

	// Close scope manually
	yield* Scope.close(scope, Exit.succeed(result));

	return result;
});
```

### Finalizers

**Purpose**: Define cleanup logic for resources.

**Adding Finalizers**:

```typescript
const withResource = Effect.gen(function* () {
	// Acquire resource
	const file = yield* openFile("data.txt");

	// Add finalizer for cleanup
	yield* Effect.addFinalizer((exit) =>
		Effect.sync(() => {
			console.log(`Closing file. Exit: ${exit._tag}`);
			file.close();
		})
	);

	// Use resource
	return yield* readFile(file);
});

// Finalizer with exit handling
yield *
	Effect.addFinalizer((exit) =>
		Exit.match(exit, {
			onFailure: (cause) => Console.log(`Cleanup after failure: ${cause}`),
			onSuccess: () => Console.log("Normal cleanup"),
		})
	);
```

**Finalizer Ordering**:

```typescript
// Finalizers execute in reverse order
const program = Effect.gen(function* () {
	yield* Effect.addFinalizer(() => Console.log("3"));
	yield* Effect.addFinalizer(() => Console.log("2"));
	yield* Effect.addFinalizer(() => Console.log("1"));

	return "done";
});
// Output: 1, 2, 3
```

### Resource Patterns

**Acquire-Use-Release**:

```typescript
const acquireRelease = <A, E, R>(
	acquire: Effect.Effect<A, E, R>,
	release: (a: A) => Effect.Effect<void>
) =>
	Effect.acquireRelease(acquire, (a, exit) =>
		release(a).pipe(Effect.tapError((error) => Console.error(`Release failed: ${error}`)))
	);

// Usage
const withConnection = acquireRelease(openConnection(), (conn) => closeConnection(conn));
```

**Scoped Resources**:

```typescript
// Define scoped resource
const FileHandle = class extends Context.Tag("FileHandle")<
	FileHandle,
	{ readonly read: () => Effect.Effect<string> }
>() {};

// Scoped layer
const FileHandleLive = Layer.scoped(
	FileHandle,
	Effect.gen(function* () {
		const handle = yield* openFile("data.txt");

		yield* Effect.addFinalizer(() => Effect.sync(() => handle.close()));

		return {
			read: () => Effect.sync(() => handle.read()),
		};
	})
);
```

### Resource Pool Pattern

```typescript
const ConnectionPool = class extends Context.Tag("ConnectionPool")<
	ConnectionPool,
	{
		readonly acquire: Effect.Effect<Connection, PoolError, Scope.Scope>;
		readonly size: Effect.Effect<number>;
	}
>() {};

const ConnectionPoolLive = Layer.scoped(
	ConnectionPool,
	Effect.gen(function* () {
		const connections = yield* Ref.make<Connection[]>([]);
		const available = yield* Queue.bounded<Connection>(10);

		// Initialize pool
		yield* Effect.all(
			Array.from({ length: 10 }, () =>
				Effect.gen(function* () {
					const conn = yield* createConnection();
					yield* Queue.offer(available, conn);
					yield* Ref.update(connections, (cs) => [...cs, conn]);
				})
			)
		);

		// Cleanup all connections
		yield* Effect.addFinalizer(() =>
			Effect.gen(function* () {
				const conns = yield* Ref.get(connections);
				yield* Effect.all(conns.map((conn) => closeConnection(conn)));
			})
		);

		return {
			acquire: Effect.gen(function* () {
				const conn = yield* Queue.take(available);

				// Return connection on scope close
				yield* Effect.addFinalizer(() => Queue.offer(available, conn));

				return conn;
			}),
			size: Queue.size(available),
		};
	})
);
```

### Nested Scopes

```typescript
const nestedScopes = Effect.gen(function* () {
	console.log("Outer scope start");

	yield* Effect.addFinalizer(() => Console.log("Outer finalizer"));

	const result = yield* Effect.scoped(
		Effect.gen(function* () {
			console.log("Inner scope start");

			yield* Effect.addFinalizer(() => Console.log("Inner finalizer"));

			return "inner result";
		})
	);

	console.log("After inner scope");
	return result;
});
// Output:
// Outer scope start
// Inner scope start
// Inner finalizer
// After inner scope
// Outer finalizer
```

### Fork and Scope

```typescript
// Forked fibers in scopes
const forkInScope = Effect.gen(function* () {
	const fiber = yield* Effect.fork(longRunningTask).pipe(Effect.forkScoped);

	// Fiber will be interrupted when scope closes
	yield* Effect.sleep("1 second");

	// No need to manually interrupt
});
```

### Real-World Example

```typescript
const processFiles = Effect.gen(function* () {
	// Temporary directory scope
	const tempDir = yield* Effect.acquireRelease(createTempDirectory(), (dir) =>
		deleteTempDirectory(dir)
	);

	// Process files in parallel with resource safety
	const results = yield* Effect.forEach(
		files,
		(file) =>
			Effect.scoped(
				Effect.gen(function* () {
					const handle = yield* openFile(file);

					yield* Effect.addFinalizer(() => closeFile(handle));

					const content = yield* readFile(handle);
					const processed = yield* processContent(content);

					const tempFile = `${tempDir}/${file}.tmp`;
					yield* writeFile(tempFile, processed);

					return tempFile;
				})
			),
		{ concurrency: 5 }
	);

	// Merge results
	yield* mergeFiles(results, outputPath);
});
```

**Best Practices**:

1. Always use scoped effects for resources
2. Add finalizers immediately after acquisition
3. Handle finalizer failures gracefully
4. Use `acquireRelease` for simple patterns
5. Leverage scoped services for complex resources
6. Test interruption scenarios
7. Monitor resource usage in production
