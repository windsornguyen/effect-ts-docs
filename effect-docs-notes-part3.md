# Effect Documentation Notes - Part 3

This document continues the comprehensive notes on Effect's features and patterns.

## Table of Contents

### Remaining Topics

- [Remaining Error Management](#remaining-error-management)
- [Remaining Getting Started](#remaining-getting-started)
- [Micro](#micro)
- [Platform](#platform)
- [Remaining Requirements Management](#remaining-requirements-management)
- [Scheduling](#scheduling)
- [Remaining Schema](#remaining-schema)
- [Sink](#sink)
- [Stream](#stream)
- [Testing](#testing)
- [Trait](#trait)

---

## Notes by Topic

## Remaining Error Management

### Error Accumulation

Error Accumulation allows managing errors in sequential execution contexts. By default, Effect's sequential combinators have a "fail fast" policy, but several methods enable flexible error collection.

#### Core Concepts

- **Fail Fast Policy**: Default behavior stops at first error
- **Error Collection**: Gather multiple errors for comprehensive handling
- **Cause Accumulation**: Collect errors into Effect's `Cause` structure

#### Key Operations

**`validate`**

- Combines effects and continues processing despite errors
- Collects all errors into a `Cause`
- Returns tuple of results or accumulated errors

```typescript
const program = Effect.validate(effect1, effect2).pipe(
	Effect.match({
		onFailure: (cause) => console.log("Accumulated errors:", cause),
		onSuccess: ([result1, result2]) => console.log("Results:", result1, result2),
	})
);
```

**`validateAll`**

- Applies effectful operation to each collection element
- Continues processing all elements regardless of failures
- Lossy: discards successes if any errors occur

```typescript
const program = Effect.validateAll(items, (item) => processItem(item));
```

**`validateFirst`**

- Processes collection elements sequentially
- Returns first successful result
- If no success, returns all accumulated errors

```typescript
const program = Effect.validateFirst(configs, (config) => loadConfig(config));
```

**`partition`**

- Most flexible approach
- Returns tuple separating failures and successes
- Preserves both successful and failed results

```typescript
const program = Effect.partition(items, (item) => processItem(item)).pipe(
	Effect.map(([failures, successes]) => ({
		failed: failures.length,
		succeeded: successes.length,
	}))
);
```

#### Best Practices

- Choose method based on specific error handling requirements
- Use `validate` for combining effects with error accumulation
- Use `validateAll` for comprehensive error checking scenarios
- Use `validateFirst` when seeking first valid result
- Use `partition` when maintaining complete context is important

### Error Channel Operations

Operations that transform, inspect, and handle errors in the error channel without affecting the success path.

#### Core Concepts

- **Error Channel**: Separate channel for handling failures
- **Error Transformation**: Modify error types without changing success/failure status
- **Error Inspection**: Observe errors without altering effect behavior

#### Key Operations

**Map Operations**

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

**Error Inspection Methods**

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

**Filtering Strategies**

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

#### Best Practices

- Use tap methods for side effects without altering behavior
- Choose appropriate filtering strategy based on error severity
- Leverage `mapError` for consistent error type transformations
- Use `tapErrorCause` for comprehensive error analysis

### Fallback

Fallback mechanisms provide alternative execution paths when primary effects fail.

#### Core Concepts

- **Graceful Degradation**: Provide alternatives when primary path fails
- **Sequential Fallback**: Try alternatives in order until success
- **Default Values**: Ensure successful execution with fallback values

#### Key Operations

**`orElse`**

```typescript
const program = Effect.orElse(primaryEffect, () => fallbackEffect);
```

**`orElseFail`**

```typescript
const program = Effect.orElseFail(validate(-1), () => "Custom failure message");
```

**`orElseSucceed`**

```typescript
const program = Effect.orElseSucceed(fetchUserPreferences, () => defaultPreferences);
```

**`firstSuccessOf`**

```typescript
const config = Effect.firstSuccessOf([masterConfig, backupConfig, defaultConfig]);
```

#### Common Patterns

```typescript
// Configuration with fallbacks
const getConfig = Effect.firstSuccessOf([
	Effect.fromPromise(() => fetch("/api/config")),
	Effect.fromPromise(() => fetch("/backup/config")),
	Effect.succeed(defaultConfig),
]);

// Service with graceful degradation
const serviceCall = primaryService.pipe(
	Effect.orElse(() => backupService),
	Effect.orElseSucceed(() => cachedResponse)
);
```

#### Best Practices

- Use lazy evaluation for fallback effects to avoid unnecessary computation
- Order fallbacks from most preferred to least preferred
- Consider using `orElseSucceed` for guaranteed success scenarios
- Handle fallback chains with appropriate error logging

### Matching

Pattern matching provides sophisticated ways to handle success and failure scenarios with custom logic.

#### Core Concepts

- **Outcome Handling**: Process both success and failure cases
- **Side Effect Integration**: Perform actions based on results
- **Cause Analysis**: Detailed error cause inspection

#### Key Operations

**`Effect.match`**

```typescript
const program = effect.pipe(
	Effect.match({
		onFailure: (error) => `Operation failed: ${error.message}`,
		onSuccess: (value) => `Operation succeeded: ${value}`,
	})
);
```

**`Effect.matchEffect`**

```typescript
const program = effect.pipe(
	Effect.matchEffect({
		onFailure: (error) => Console.log(`Error: ${error}`).pipe(Effect.as("Error handled")),
		onSuccess: (value) => Console.log(`Success: ${value}`).pipe(Effect.as("Success handled")),
	})
);
```

**`Effect.matchCause`**

```typescript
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
```

**`Effect.matchCauseEffect`**

```typescript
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

#### Best Practices

- Use `match` for simple success/failure handling without side effects
- Use `matchEffect` when handlers need to perform additional effects
- Use `matchCause` for detailed error analysis and differentiated handling
- Prefer pattern matching over multiple catch blocks for clarity

### Sandboxing

Sandboxing exposes detailed error causes for comprehensive error inspection and recovery.

#### Core Concepts

- **Error Cause Exposure**: Transform effects to reveal full error information
- **Granular Error Handling**: Handle different error types distinctly
- **Error Recovery**: Implement sophisticated recovery strategies

#### Key Operations

**`Effect.sandbox`**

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
```

**`Effect.unsandbox`**

```typescript
// Restore original error handling
const restored = Effect.unsandbox(sandboxedEffect);
```

#### Error Types Handled

- **Die**: Unexpected runtime errors (defects)
- **Interrupt**: Fiber interruption events
- **Fail**: Recoverable, expected errors

#### Practical Example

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

#### Best Practices

- Use sandboxing when comprehensive error context is needed
- Implement specific handlers for each error type
- Use `unsandbox` to restore normal error handling after inspection
- Consider sandboxing for critical operations requiring detailed error analysis

### Timing Out

Time limit enforcement prevents operations from hanging indefinitely and ensures responsive applications.

#### Core Concepts

- **Time Limits**: Enforce maximum execution duration
- **Graceful Degradation**: Handle timeouts without crashing
- **Resource Management**: Prevent resource exhaustion from hanging operations

#### Key Operations

**`Effect.timeout`**

```typescript
// Fails with TimeoutException if exceeded
const timedTask = task.pipe(Effect.timeout("5 seconds"));

// With custom error handling
const robustTimedTask = timedTask.pipe(
	Effect.catchTag("TimeoutException", () => Effect.succeed("Operation timed out, using default"))
);
```

**`Effect.timeoutOption`**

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

#### Timeout Behavior

- **Interruptible Effects**: Can be terminated immediately when timeout occurs
- **Uninterruptible Effects**: Complete execution before timeout assessment

#### Common Patterns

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

#### Best Practices

- Choose appropriate timeout duration based on operation characteristics
- Use `timeoutOption` for graceful timeout handling
- Consider operation interruptibility when setting timeouts
- Implement fallback strategies for timeout scenarios
- Use shorter timeouts for user-facing operations

### Yieldable Errors

Yieldable Errors simplify error handling in generator functions by allowing direct error yielding without explicit `Effect.fail()` calls.

#### Core Concepts

- **Direct Yielding**: Yield errors directly in generator functions
- **Type Safety**: Maintain type safety with custom error classes
- **Tagged Errors**: Enable precise error handling with unique tags

#### Key Error Constructors

**`Data.Error`**

```typescript
class MyError extends Data.Error<{ message: string }> {}

const program = Effect.gen(function* () {
	const value = yield* getInput;
	if (value < 0) {
		yield* new MyError({ message: "Value must be positive" });
	}
	return value * 2;
});
```

**`Data.TaggedError`**

```typescript
class ValidationError extends Data.TaggedError("ValidationError")<{
	field: string;
	value: unknown;
}> {}

class NetworkError extends Data.TaggedError("NetworkError")<{
	url: string;
	status: number;
}> {}

const program = Effect.gen(function* () {
	const input = yield* getInput;

	if (!input.email.includes("@")) {
		yield* new ValidationError({
			field: "email",
			value: input.email,
		});
	}

	const response = yield* fetchUser(input.email);
	if (response.status !== 200) {
		yield* new NetworkError({
			url: response.url,
			status: response.status,
		});
	}

	return response.data;
}).pipe(
	Effect.catchTags({
		ValidationError: (error) => Effect.succeed(`Invalid ${error.field}: ${error.value}`),
		NetworkError: (error) => Effect.succeed(`Network error ${error.status} at ${error.url}`),
	})
);
```

#### Advanced Patterns

```typescript
// Multiple error types with specific handling
class AuthError extends Data.TaggedError("AuthError")<{ reason: string }> {}
class RateLimitError extends Data.TaggedError("RateLimitError")<{ retryAfter: number }> {}
class DataError extends Data.TaggedError("DataError")<{ details: string }> {}

const apiOperation = Effect.gen(function* () {
	const auth = yield* checkAuth;
	if (!auth.valid) {
		yield* new AuthError({ reason: "Token expired" });
	}

	const rateLimit = yield* checkRateLimit;
	if (rateLimit.exceeded) {
		yield* new RateLimitError({ retryAfter: rateLimit.resetTime });
	}

	const data = yield* fetchData;
	if (!data.valid) {
		yield* new DataError({ details: data.errors.join(", ") });
	}

	return data.result;
}).pipe(
	Effect.catchTags({
		AuthError: (error) => Effect.fail(`Authentication failed: ${error.reason}`),
		RateLimitError: (error) => Effect.fail(`Rate limited, retry after ${error.retryAfter}s`),
		DataError: (error) => Effect.fail(`Data validation failed: ${error.details}`),
	})
);
```

#### Best Practices

- Use `Data.TaggedError` for precise error discrimination
- Create meaningful error properties for debugging and handling
- Leverage `catchTags` for granular error handling
- Prefer yieldable errors in generator functions for cleaner syntax
- Design error hierarchies that reflect your domain's error scenarios

---

## Micro

### Micro for Effect Users

Micro is a lightweight, experimental alternative to the full Effect module designed to minimize bundle size while providing essential effect management capabilities.

#### Purpose and Design Goals

- **Minimal Bundle Size**: Starts at just 5kb gzipped
- **Standalone Module**: No dependencies on complex Effect features
- **Promise-Based**: Optimized for Promise-based APIs
- **Compatibility**: Works alongside the full Effect ecosystem

#### Key Differences from Effect

| Feature        | Effect              | Micro      |
| -------------- | ------------------- | ---------- |
| Bundle Size    | ~50kb+              | ~5kb       |
| Type System    | Full generics       | Simplified |
| Services       | Layer system        | Basic only |
| Concurrency    | Fibers, Queue, etc. | Limited    |
| Error Handling | Full Cause          | MicroExit  |
| Resources      | Scope, Finalizers   | Basic      |

#### When to Use Micro

**Use Micro for**:

- Client-side applications with bundle constraints
- Libraries wanting minimal overhead
- Simple asynchronous workflows
- Basic error handling needs

**Use Effect for**:

- Complex concurrent applications
- Advanced dependency injection
- Full-featured error management
- Resource-intensive operations

#### Migration Example

```typescript
// Effect version
import { Effect, Layer, Ref } from "effect";

const program = Effect.gen(function* () {
	const ref = yield* Ref.make(0);
	yield* Ref.update(ref, (n) => n + 1);
	return yield* Ref.get(ref);
});

// Micro version (simplified)
import { Micro } from "effect";

const program = Micro.gen(function* () {
	let count = 0;
	count = count + 1;
	return count;
});
```

#### Bundle Size Comparison

```javascript
// Full Effect import
import { Effect, pipe, Layer, Ref, Queue } from "effect";
// Bundle: ~50kb+ gzipped

// Micro import
import { Micro } from "effect";
// Bundle: ~5kb gzipped
```

### Getting Started with Micro

#### Installation

```bash
npm install effect
# or
pnpm add effect
# or
yarn add effect
```

#### Basic Usage

```typescript
import { Micro } from "effect";

// Creating Micro effects
const getValue = Micro.succeed(42);
const getError = Micro.fail("Something went wrong");

// From promises
const fetchData = Micro.promise(() => fetch("/api/data").then((r) => r.json()));

// Running effects
Micro.runPromise(getValue).then(console.log); // 42
```

#### Core APIs

**Creation**:

```typescript
// Success
Micro.succeed(value);

// Failure
Micro.fail(error);

// From sync function
Micro.sync(() => {
	console.log("side effect");
	return 42;
});

// From promise
Micro.promise(() => fetch("/api"));

// Try/catch
Micro.try({
	try: () => JSON.parse(input),
	catch: (e) => new ParseError(e),
});
```

**Error Handling**:

```typescript
const program = Micro.gen(function* () {
	return yield* riskyOperation();
}).pipe(
	Micro.catchAll((error) => Micro.succeed(`Recovered from: ${error}`)),
	Micro.catchTag("NetworkError", () => Micro.succeed("Using cached data"))
);
```

**Transformation**:

```typescript
const doubled = Micro.map(getValue, (n) => n * 2);
const chained = Micro.flatMap(getValue, (n) => Micro.succeed(n + 10));
```

#### Working with Services

```typescript
// Define a simple service
class Logger {
	log(message: string) {
		return Micro.sync(() => console.log(message));
	}
}

// Use in program
const program = Micro.gen(function* () {
	const logger = new Logger();
	yield* logger.log("Starting...");
	const result = yield* compute();
	yield* logger.log(`Result: ${result}`);
	return result;
});
```

#### Error Types

```typescript
// Tagged errors for Micro
class NetworkError {
	readonly _tag = "NetworkError";
	constructor(readonly status: number) {}
}

class ValidationError {
	readonly _tag = "ValidationError";
	constructor(readonly field: string) {}
}

// Using tagged errors
const fetchUser = Micro.gen(function* () {
	const response = yield* Micro.promise(() => fetch("/api/user"));

	if (!response.ok) {
		return yield* Micro.fail(new NetworkError(response.status));
	}

	const data = yield* Micro.promise(() => response.json());

	if (!data.email) {
		return yield* Micro.fail(new ValidationError("email"));
	}

	return data;
});
```

#### Practical Examples

**API Client**:

```typescript
class ApiClient {
	constructor(private baseUrl: string) {}

	get(path: string) {
		return Micro.promise(() =>
			fetch(`${this.baseUrl}${path}`).then((r) => (r.ok ? r.json() : Promise.reject(r.status)))
		).pipe(Micro.catchAll((status) => Micro.fail(new NetworkError(status))));
	}
}

const client = new ApiClient("https://api.example.com");
const userData = client.get("/users/123");
```

**Form Validation**:

```typescript
const validateForm = (data: unknown) =>
	Micro.gen(function* () {
		if (typeof data !== "object" || !data) {
			return yield* Micro.fail(new ValidationError("data"));
		}

		const { email, password } = data as any;

		if (!email || !email.includes("@")) {
			return yield* Micro.fail(new ValidationError("email"));
		}

		if (!password || password.length < 8) {
			return yield* Micro.fail(new ValidationError("password"));
		}

		return { email, password };
	});
```

#### Best Practices

1. **Keep It Simple**: Micro is designed for simplicity
2. **Use for Client-Side**: Ideal for browser applications
3. **Basic Error Handling**: Use tagged errors for discrimination
4. **Avoid Complex State**: No Ref/Queue - use simpler patterns
5. **Leverage Promises**: Built for Promise-based workflows

#### Limitations

- No Layer system for dependency injection
- No advanced concurrency primitives (Fiber, Queue, etc.)
- Limited error cause analysis
- No resource management with Scope
- Simplified type signatures

#### Migration Path

When your needs grow beyond Micro:

````typescript
// Start with Micro
import { Micro } from "effect"
const simple = Micro.succeed(42)

// Upgrade to Effect when needed
import { Effect } from "effect"
const complex = Effect.succeed(42).pipe(
  Effect.tap(() => Console.log("Now with more features!"))
)

---

## Platform

Effect Platform provides cross-platform abstractions for building applications across different JavaScript/TypeScript runtime environments while maintaining a consistent API.

### Introduction to Effect Platform

#### Purpose and Design Goals

Effect Platform creates platform-independent abstractions that enable developers to write code once and run it across multiple environments:

- **Node.js** - Server-side applications
- **Deno** - Modern runtime with built-in security
- **Bun** - Fast JavaScript runtime and bundler
- **Browsers** - Client-side applications

#### Key Features

- **Cross-Platform Compatibility**: Unified API across different runtimes
- **Modular Architecture**: Import only what you need
- **Effect Integration**: Built on Effect's type-safe, composable foundation
- **Consistent Error Handling**: Unified error management across platforms

#### Installation

```bash
npm install @effect/platform
````

#### Supported Modules

**Stable Modules**:

- `Command` - System command execution
- `FileSystem` - File and directory operations
- `KeyValueStore` - Key-value data storage
- `Path` - File path utilities
- `PlatformLogger` - File-based logging
- `Runtime` - Program execution with error handling
- `Terminal` - Terminal input/output operations

**Experimental Modules**:

- HTTP API, Client, and Server
- Socket communication
- Worker management

#### Basic Usage Pattern

```typescript
import { Path } from "@effect/platform";
import { Effect } from "effect";

const program = Effect.gen(function* () {
	const path = yield* Path.Path;
	const myPath = path.join("tmp", "file.txt");
	console.log(myPath); // Cross-platform path handling
});
```

#### Platform-Specific Contexts

Enable runtime-specific functionality using platform layers:

```typescript
import { NodeContext } from "@effect/platform-node";
import { BunContext } from "@effect/platform-bun";

// Node.js specific features
const nodeProgram = program.pipe(Effect.provide(NodeContext.layer));

// Bun specific features
const bunProgram = program.pipe(Effect.provide(BunContext.layer));
```

---

### Command

The Command module provides a functional, effect-based approach to executing system commands with advanced configuration and robust error handling.

#### Core Concepts

- **Command Creation**: Define commands with arguments and configuration
- **Execution Control**: Multiple execution modes for different use cases
- **Stream Processing**: Handle command output as streams
- **Process Management**: Full control over process lifecycle

#### Creating Commands

```typescript
import { Command } from "@effect/platform";

// Basic command creation
const listFiles = Command.make("ls", "-al");
const gitStatus = Command.make("git", "status", "--porcelain");

// Command with environment variables
const envCommand = Command.make("node", "script.js").pipe(
	Command.env({ NODE_ENV: "production", DEBUG: "true" })
);

// Command with input
const echoCommand = Command.make("cat").pipe(Command.stdin("Hello, World!"));
```

#### Execution Methods

**String Output**:

```typescript
const program = Effect.gen(function* () {
	const output = yield* Command.make("pwd").pipe(Command.string);
	console.log("Current directory:", output.trim());
});
```

**Line-by-Line Output**:

```typescript
const program = Effect.gen(function* () {
	const lines = yield* Command.make("ls", "-1").pipe(Command.lines);
	lines.forEach((line, index) => console.log(`${index + 1}: ${line}`));
});
```

**Stream Output**:

```typescript
import { Stream } from "effect";

const program = Effect.gen(function* () {
	const stream = yield* Command.make("tail", "-f", "log.txt").pipe(Command.stream);

	yield* stream.pipe(
		Stream.map((chunk) => chunk.toString()),
		Stream.tap(Console.log),
		Stream.runDrain
	);
});
```

**Exit Code Only**:

```typescript
const program = Effect.gen(function* () {
	const exitCode = yield* Command.make("test", "-f", "file.txt").pipe(Command.exitCode);

	if (exitCode === 0) {
		console.log("File exists");
	} else {
		console.log("File does not exist");
	}
});
```

#### Advanced Process Management

```typescript
const program = Effect.gen(function* () {
	const process = yield* Command.make("long-running-command").pipe(Command.start);

	// Get all process details
	const [exitCode, stdout, stderr] = yield* Effect.all([
		process.exitCode,
		Stream.runCollect(process.stdout).pipe(Effect.map((chunks) => chunks.join(""))),
		Stream.runCollect(process.stderr).pipe(Effect.map((chunks) => chunks.join(""))),
	]);

	return { exitCode, stdout, stderr };
});
```

#### Configuration Options

```typescript
const configuredCommand = Command.make("npm", "install").pipe(
	// Set working directory
	Command.workingDirectory("/path/to/project"),

	// Set environment variables
	Command.env({
		NODE_ENV: "production",
		PATH: "/usr/local/bin:/usr/bin:/bin",
	}),

	// Provide stdin input
	Command.stdin("user input"),

	// Run in shell
	Command.runInShell(true)
);
```

#### Error Handling

```typescript
const robustCommand = Effect.gen(function* () {
	const result = yield* Command.make("risky-command").pipe(
		Command.string,
		Effect.catchTags({
			SystemError: (error) => Effect.succeed(`Command failed: ${error.message}`),
			BadArgument: (error) => Effect.fail(`Invalid arguments: ${error.message}`),
		})
	);
	return result;
});
```

#### Practical Examples

**Git Operations**:

```typescript
const gitOperations = {
	status: () =>
		Command.make("git", "status", "--porcelain").pipe(
			Command.lines,
			Effect.map((lines) => lines.filter((line) => line.trim().length > 0))
		),

	commit: (message: string) =>
		Command.make("git", "commit", "-m", message).pipe(
			Command.string,
			Effect.map((output) => output.includes("nothing to commit"))
		),

	push: () =>
		Command.make("git", "push").pipe(
			Command.exitCode,
			Effect.map((code) => code === 0)
		),
};
```

**Build Pipeline**:

```typescript
const buildPipeline = Effect.gen(function* () {
	// Install dependencies
	yield* Command.make("npm", "install").pipe(
		Command.string,
		Effect.tap(() => Console.log("Dependencies installed"))
	);

	// Run tests
	const testResult = yield* Command.make("npm", "test").pipe(Command.exitCode);

	if (testResult !== 0) {
		return yield* Effect.fail("Tests failed");
	}

	// Build application
	yield* Command.make("npm", "run", "build").pipe(
		Command.string,
		Effect.tap(() => Console.log("Build completed"))
	);

	return "Pipeline completed successfully";
});
```

#### Best Practices

- Use appropriate execution method based on output needs
- Handle errors explicitly with tagged error types
- Leverage streaming for large outputs or long-running processes
- Set environment variables and working directory as needed
- Use `Effect.timeout` for commands that might hang
- Test commands across different platforms when building cross-platform tools

---

### FileSystem

The FileSystem module provides comprehensive, effect-based file and directory operations with platform-agnostic interfaces and robust error handling.

#### Core Concepts

- **Universal Interface**: Consistent API across all supported platforms
- **Effect Integration**: All operations return Effects for composability
- **Stream Support**: Efficient handling of large files through streaming
- **Error Safety**: Explicit error handling with typed error channels

#### Basic File Operations

**Reading Files**:

```typescript
import { FileSystem } from "@effect/platform";
import { Effect } from "effect";

const program = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Read file as string
	const content = yield* fs.readFileString("config.json");
	const config = JSON.parse(content);

	// Read file as Uint8Array
	const binaryData = yield* fs.readFile("image.png");

	return { config, imageSize: binaryData.length };
});
```

**Writing Files**:

```typescript
const writeFiles = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Write string to file
	yield* fs.writeFileString("output.txt", "Hello, World!");

	// Write binary data
	const imageData = new Uint8Array([
		/* image bytes */
	]);
	yield* fs.writeFile("copy.png", imageData);

	// Append to file
	yield* fs.appendFileString("log.txt", "New log entry\n");
});
```

#### Directory Management

```typescript
const directoryOps = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Create directory (with parents)
	yield* fs.makeDirectory("path/to/new/dir", { recursive: true });

	// List directory contents
	const files = yield* fs.readDirectory("src");

	// Check if path exists
	const exists = yield* fs.exists("package.json");

	// Remove file or directory
	yield* fs.remove("temp-file.txt");
	yield* fs.remove("temp-dir", { recursive: true });

	return { files, exists };
});
```

#### File Metadata and Permissions

```typescript
const fileInfo = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Get file stats
	const stats = yield* fs.stat("important-file.txt");
	console.log({
		size: stats.size,
		isFile: stats.type === "File",
		isDirectory: stats.type === "Directory",
		modified: stats.mtime,
	});

	// Change permissions (Unix-like systems)
	yield* fs.chmod("script.sh", 0o755); // Make executable

	// Change ownership (Unix-like systems)
	yield* fs.chown("data.txt", 1000, 1000); // uid, gid

	// Create symbolic link
	yield* fs.symlink("target.txt", "link.txt");
});
```

#### Streaming File Operations

```typescript
import { Stream } from "effect";

const streamOperations = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Stream file reading
	const readStream = fs.stream("large-file.txt", { chunkSize: 64 * 1024 });

	// Process file in chunks
	yield* readStream.pipe(
		Stream.map((chunk) => chunk.toString()),
		Stream.filter((line) => line.includes("important")),
		Stream.tap((line) => Console.log(`Found: ${line}`)),
		Stream.runDrain
	);

	// Stream file writing
	const writeStream = fs.sink("output.txt");
	const data = Stream.fromIterable(["line 1\n", "line 2\n", "line 3\n"]);

	yield* data.pipe(
		Stream.map((str) => new TextEncoder().encode(str)),
		Stream.run(writeStream)
	);
});
```

#### File Watching

```typescript
const watchFiles = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Watch for file changes
	const watcher = fs.watch("src");

	yield* watcher.pipe(
		Stream.tap((event) => Console.log(`File ${event.type}: ${event.paths.join(", ")}`)),
		Stream.take(10), // Watch for 10 events
		Stream.runDrain
	);
});
```

#### Temporary Files and Directories

```typescript
const tempOperations = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Create temporary file with automatic cleanup
	yield* fs.makeTempFile().pipe(
		Effect.flatMap((tempPath) =>
			Effect.gen(function* () {
				yield* fs.writeFileString(tempPath, "temporary data");
				const content = yield* fs.readFileString(tempPath);
				return content;
				// File is automatically cleaned up when effect completes
			})
		)
	);

	// Create temporary directory
	yield* fs.makeTempDirectory().pipe(
		Effect.flatMap((tempDir) =>
			Effect.gen(function* () {
				const filePath = `${tempDir}/work.txt`;
				yield* fs.writeFileString(filePath, "work in progress");
				return yield* fs.readFileString(filePath);
				// Directory is automatically cleaned up
			})
		)
	);
});
```

#### Advanced File Operations

```typescript
const advancedOps = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Copy file
	yield* fs.copy("source.txt", "destination.txt");

	// Move/rename file
	yield* fs.rename("old-name.txt", "new-name.txt");

	// Copy directory recursively
	yield* fs.copy("src-dir", "dest-dir", { recursive: true });

	// Get real path (resolve symlinks)
	const realPath = yield* fs.realPath("might-be-symlink.txt");

	// Create hard link
	yield* fs.link("original.txt", "hardlink.txt");
});
```

#### Error Handling

```typescript
const robustFileOps = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	const result = yield* fs.readFileString("might-not-exist.txt").pipe(
		Effect.catchTags({
			SystemError: (error) => {
				if (error.reason === "NotFound") {
					return Effect.succeed("File not found, using default content");
				}
				return Effect.fail(`File system error: ${error.message}`);
			},
		})
	);

	return result;
});
```

#### Testing with Mock FileSystem

```typescript
import { FileSystem } from "@effect/platform";

const testFileOps = Effect.gen(function* () {
	const mockContent = new Map([
		["config.json", '{"env": "test"}'],
		["data.txt", "test data"],
	]);

	const result = yield* myFileFunction();

	// Test expects specific file operations
}).pipe(
	Effect.provide(FileSystem.layerNoop) // Mock file system
);
```

#### Practical Examples

**Configuration Loader**:

```typescript
const loadConfig = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Try multiple config locations
	const configPaths = ["./config.json", "./config/app.json", "/etc/myapp/config.json"];

	for (const path of configPaths) {
		const exists = yield* fs.exists(path);
		if (exists) {
			const content = yield* fs.readFileString(path);
			return JSON.parse(content);
		}
	}

	return yield* Effect.fail("No configuration file found");
});
```

**Log File Manager**:

```typescript
const logManager = {
	write: (message: string) =>
		Effect.gen(function* () {
			const fs = yield* FileSystem.FileSystem;
			const timestamp = new Date().toISOString();
			const logEntry = `[${timestamp}] ${message}\n`;

			yield* fs.appendFileString("app.log", logEntry);
		}),

	rotate: () =>
		Effect.gen(function* () {
			const fs = yield* FileSystem.FileSystem;
			const exists = yield* fs.exists("app.log");

			if (exists) {
				const stats = yield* fs.stat("app.log");
				if (stats.size > 10 * 1024 * 1024) {
					// 10MB
					const timestamp = Date.now();
					yield* fs.rename("app.log", `app.log.${timestamp}`);
				}
			}
		}),
};
```

#### Best Practices

- Use streaming for large files to avoid memory issues
- Always handle potential file system errors explicitly
- Use temporary files for atomic operations
- Leverage the testing layer for unit tests
- Set appropriate permissions when creating files
- Use `exists()` checks before file operations when uncertainty exists
- Prefer `readFileString` for text files and `readFile` for binary data

---

### KeyValueStore

The KeyValueStore provides a type-safe, effectful abstraction for key-value storage operations with multiple backend implementations and schema-based validation.

#### Core Concepts

- **Unified Interface**: Consistent API across different storage backends
- **Type Safety**: Schema-based validation for complex data structures
- **Multiple Implementations**: In-memory, file system, and custom backends
- **Effect Integration**: All operations return Effects for composability

#### Basic Operations

```typescript
import { KeyValueStore } from "@effect/platform";
import { Effect } from "effect";

const basicOperations = Effect.gen(function* () {
	const kv = yield* KeyValueStore.KeyValueStore;

	// Set a value
	yield* kv.set("user:123", "John Doe");

	// Get a value
	const user = yield* kv.get("user:123");
	console.log(user); // Option<string>

	// Remove a key
	yield* kv.remove("user:123");

	// Check if key exists
	const exists = yield* kv.has("user:123");

	// Get store size
	const size = yield* kv.size;

	// Clear all keys
	yield* kv.clear;
});
```

#### Working with Binary Data

```typescript
const binaryOperations = Effect.gen(function* () {
	const kv = yield* KeyValueStore.KeyValueStore;

	// Store binary data
	const imageData = new Uint8Array([
		/* image bytes */
	]);
	yield* kv.set("avatar:123", imageData);

	// Retrieve binary data
	const storedImage = yield* kv.get("avatar:123");
	return Option.map(storedImage, (data) => data.length);
});
```

#### Atomic Operations

```typescript
const atomicOps = Effect.gen(function* () {
	const kv = yield* KeyValueStore.KeyValueStore;

	// Atomic modify operation
	const newCounter = yield* kv.modify("counter", (current) => {
		const currentValue = current.pipe(
			Option.map((data) => parseInt(new TextDecoder().decode(data), 10)),
			Option.getOrElse(() => 0)
		);

		const newValue = currentValue + 1;
		const encoded = new TextEncoder().encode(newValue.toString());

		return [newValue, Option.some(encoded)]; // [return value, new stored value]
	});

	console.log(`Counter is now: ${newCounter}`);
});
```

#### Schema-Based Type Safety

```typescript
import { Schema } from "@effect/schema";

// Define schemas for your data
const User = Schema.Struct({
	id: Schema.String,
	name: Schema.String,
	email: Schema.String,
	age: Schema.Number,
});

const Settings = Schema.Struct({
	theme: Schema.Literal("light", "dark"),
	notifications: Schema.Boolean,
	language: Schema.String,
});

const typedOperations = Effect.gen(function* () {
	const kv = yield* KeyValueStore.KeyValueStore;

	// Create typed key-value stores
	const userStore = kv.forSchema(User);
	const settingsStore = kv.forSchema(Settings);

	// Type-safe operations
	const user = {
		id: "123",
		name: "John Doe",
		email: "john@example.com",
		age: 30,
	};

	yield* userStore.set("user:123", user); // Fully typed

	const retrievedUser = yield* userStore.get("user:123");
	// retrievedUser is Option<typeof User>

	const settings = {
		theme: "dark" as const,
		notifications: true,
		language: "en",
	};

	yield* settingsStore.set("settings:123", settings);
});
```

#### Built-in Implementations

**In-Memory Store**:

```typescript
import { KeyValueStore } from "@effect/platform";

const memoryStoreProgram = program.pipe(Effect.provide(KeyValueStore.layerMemory));
```

**File System Store**:

```typescript
import { KeyValueStore } from "@effect/platform";

const fileStoreProgram = program.pipe(
	Effect.provide(KeyValueStore.layerFileSystem("/path/to/storage/directory"))
);
```

#### Custom Key-Value Store Implementation

```typescript
class RedisKeyValueStore implements KeyValueStore.KeyValueStore {
	constructor(private redis: RedisClient) {}

	get(key: string) {
		return Effect.tryPromise({
			try: () =>
				this.redis
					.get(key)
					.then((value) => (value ? Option.some(new TextEncoder().encode(value)) : Option.none())),
			catch: (error) => new KeyValueStoreError({ reason: "Unknown", error }),
		});
	}

	set(key: string, value: Uint8Array) {
		return Effect.tryPromise({
			try: () => this.redis.set(key, new TextDecoder().decode(value)),
			catch: (error) => new KeyValueStoreError({ reason: "Unknown", error }),
		});
	}

	// Implement other required methods...
}

const redisLayer = Layer.succeed(KeyValueStore.KeyValueStore, new RedisKeyValueStore(redisClient));
```

#### Practical Examples

**User Session Management**:

```typescript
const SessionData = Schema.Struct({
	userId: Schema.String,
	expiresAt: Schema.Date,
	permissions: Schema.Array(Schema.String),
});

const sessionManager = {
	create: (sessionId: string, userId: string, permissions: string[]) =>
		Effect.gen(function* () {
			const kv = yield* KeyValueStore.KeyValueStore;
			const sessionStore = kv.forSchema(SessionData);

			const session = {
				userId,
				expiresAt: new Date(Date.now() + 24 * 60 * 60 * 1000), // 24 hours
				permissions,
			};

			yield* sessionStore.set(`session:${sessionId}`, session);
		}),

	validate: (sessionId: string) =>
		Effect.gen(function* () {
			const kv = yield* KeyValueStore.KeyValueStore;
			const sessionStore = kv.forSchema(SessionData);

			const session = yield* sessionStore.get(`session:${sessionId}`);

			return Option.flatMap(session, (sessionData) =>
				sessionData.expiresAt > new Date() ? Option.some(sessionData) : Option.none()
			);
		}),

	cleanup: () =>
		Effect.gen(function* () {
			const kv = yield* KeyValueStore.KeyValueStore;
			const sessionStore = kv.forSchema(SessionData);

			// This would require implementing a scan/iterate method
			// for production use
		}),
};
```

**Configuration Cache**:

```typescript
const ConfigCache = Schema.Struct({
	value: Schema.Unknown,
	cachedAt: Schema.Date,
	ttl: Schema.Number, // seconds
});

const configCache = {
	get: (key: string) =>
		Effect.gen(function* () {
			const kv = yield* KeyValueStore.KeyValueStore;
			const cache = kv.forSchema(ConfigCache);

			const cached = yield* cache.get(`config:${key}`);

			return Option.flatMap(cached, (config) => {
				const ageSeconds = (Date.now() - config.cachedAt.getTime()) / 1000;
				return ageSeconds < config.ttl ? Option.some(config.value) : Option.none();
			});
		}),

	set: (key: string, value: unknown, ttlSeconds: number = 3600) =>
		Effect.gen(function* () {
			const kv = yield* KeyValueStore.KeyValueStore;
			const cache = kv.forSchema(ConfigCache);

			yield* cache.set(`config:${key}`, {
				value,
				cachedAt: new Date(),
				ttl: ttlSeconds,
			});
		}),
};
```

**Distributed Locking**:

```typescript
const distributedLock = {
	acquire: (lockKey: string, ttlMs: number = 30000) =>
		Effect.gen(function* () {
			const kv = yield* KeyValueStore.KeyValueStore;
			const lockId = crypto.randomUUID();
			const expiresAt = Date.now() + ttlMs;

			// Try to acquire lock atomically
			const acquired = yield* kv.modify(`lock:${lockKey}`, (current) => {
				if (Option.isNone(current)) {
					// Lock is available
					const lockData = new TextEncoder().encode(JSON.stringify({ lockId, expiresAt }));
					return [Option.some(lockId), Option.some(lockData)];
				} else {
					// Check if existing lock is expired
					const lockInfo = JSON.parse(new TextDecoder().decode(current.value));
					if (Date.now() > lockInfo.expiresAt) {
						const lockData = new TextEncoder().encode(JSON.stringify({ lockId, expiresAt }));
						return [Option.some(lockId), Option.some(lockData)];
					}
					return [Option.none(), current];
				}
			});

			return acquired;
		}),

	release: (lockKey: string, lockId: string) =>
		Effect.gen(function* () {
			const kv = yield* KeyValueStore.KeyValueStore;

			yield* kv.modify(`lock:${lockKey}`, (current) => {
				if (Option.isSome(current)) {
					const lockInfo = JSON.parse(new TextDecoder().decode(current.value));
					if (lockInfo.lockId === lockId) {
						return [true, Option.none()]; // Release lock
					}
				}
				return [false, current]; // Not our lock or doesn't exist
			});
		}),
};
```

#### Best Practices

- Use schema-based stores for complex data structures
- Choose appropriate storage backend based on persistence needs
- Implement proper error handling for storage operations
- Use atomic operations for race-condition-sensitive updates
- Consider TTL/expiration for cache-like use cases
- Test with in-memory store for unit tests
- Handle `Option` return types appropriately
- Use binary operations for performance-critical scenarios

---

### Path

The Path module provides cross-platform file path manipulation utilities with a consistent API across different operating systems.

#### Core Concepts

- **Cross-Platform Compatibility**: Unified path operations across Windows, macOS, and Linux
- **Immutable Operations**: All path operations return new values without side effects
- **Effect Integration**: Path service accessed through Effect context
- **POSIX and Windows Support**: Handles platform-specific path conventions

#### Basic Path Operations

```typescript
import { Path } from "@effect/platform";
import { Effect } from "effect";

const pathOperations = Effect.gen(function* () {
	const path = yield* Path.Path;

	// Join path segments
	const filePath = path.join("src", "components", "Button.tsx");
	console.log(filePath); // "src/components/Button.tsx" (Unix) or "src\components\Button.tsx" (Windows)

	// Get directory name
	const dir = path.dirname("/home/user/documents/file.txt");
	console.log(dir); // "/home/user/documents"

	// Get base name
	const base = path.basename("/home/user/documents/file.txt");
	console.log(base); // "file.txt"

	// Get file extension
	const ext = path.extname("document.pdf");
	console.log(ext); // ".pdf"

	return { filePath, dir, base, ext };
});
```

#### Path Analysis

```typescript
const pathAnalysis = Effect.gen(function* () {
	const path = yield* Path.Path;

	// Check if path is absolute
	const isAbs1 = path.isAbsolute("/home/user/file.txt"); // true (Unix)
	const isAbs2 = path.isAbsolute("C:\\Users\\file.txt"); // true (Windows)
	const isAbs3 = path.isAbsolute("relative/path.txt"); // false

	// Parse path into components
	const parsed = path.parse("/home/user/documents/report.pdf");
	console.log(parsed);
	// {
	//   root: "/",
	//   dir: "/home/user/documents",
	//   base: "report.pdf",
	//   ext: ".pdf",
	//   name: "report"
	// }

	return { isAbs1, isAbs2, isAbs3, parsed };
});
```

#### Path Resolution and Normalization

```typescript
const pathResolution = Effect.gen(function* () {
	const path = yield* Path.Path;

	// Resolve relative paths to absolute
	const resolved = path.resolve("src", "../lib", "utils.ts");
	console.log(resolved); // Absolute path to utils.ts

	// Normalize path (resolve . and .. segments)
	const normalized = path.normalize("src/../lib/./utils/../index.ts");
	console.log(normalized); // "lib/index.ts"

	// Get relative path between two paths
	const relative = path.relative("/home/user/project", "/home/user/project/src/index.ts");
	console.log(relative); // "src/index.ts"

	return { resolved, normalized, relative };
});
```

#### Path Construction

```typescript
const pathConstruction = Effect.gen(function* () {
	const path = yield* Path.Path;

	// Format path from components
	const formatted = path.format({
		root: "/",
		dir: "/home/user/documents",
		base: "report.pdf",
	});
	console.log(formatted); // "/home/user/documents/report.pdf"

	// Build paths programmatically
	const projectPath = path.join(process.cwd(), "src");
	const componentPath = path.join(projectPath, "components", "Button.tsx");

	// Convert path separators
	const windowsPath = path.normalize("src/components/Button.tsx");
	console.log(windowsPath); // Normalized for current platform

	return { formatted, projectPath, componentPath, windowsPath };
});
```

#### Practical Examples

**Project File Structure Navigation**:

```typescript
const projectNavigator = {
	getSrcPath: (filename: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			return path.join("src", filename);
		}),

	getTestPath: (srcFile: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const parsed = path.parse(srcFile);
			const testFile = `${parsed.name}.test${parsed.ext}`;
			return path.join("tests", testFile);
		}),

	getDistPath: (srcFile: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const relativePath = path.relative("src", srcFile);
			const parsed = path.parse(relativePath);
			const jsFile = `${parsed.name}.js`;
			return path.join("dist", parsed.dir, jsFile);
		}),
};

// Usage
const navigation = Effect.gen(function* () {
	const srcFile = yield* projectNavigator.getSrcPath("components/Button.tsx");
	const testFile = yield* projectNavigator.getTestPath(srcFile);
	const distFile = yield* projectNavigator.getDistPath(srcFile);

	return { srcFile, testFile, distFile };
});
```

**Configuration File Finder**:

```typescript
const configFinder = {
	findConfig: (startDir: string, configName: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const fs = yield* FileSystem.FileSystem;

			let currentDir = startDir;
			const root = path.parse(currentDir).root;

			while (currentDir !== root) {
				const configPath = path.join(currentDir, configName);
				const exists = yield* fs.exists(configPath);

				if (exists) {
					return Option.some(configPath);
				}

				currentDir = path.dirname(currentDir);
			}

			return Option.none();
		}),

	findConfigInAncestors: (filePath: string, configNames: string[]) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const startDir = path.dirname(filePath);

			for (const configName of configNames) {
				const found = yield* configFinder.findConfig(startDir, configName);
				if (Option.isSome(found)) {
					return found;
				}
			}

			return Option.none();
		}),
};
```

**Path Utilities for Build Tools**:

```typescript
const buildUtils = {
	resolveEntry: (entry: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;

			if (path.isAbsolute(entry)) {
				return entry;
			}

			return path.resolve(process.cwd(), entry);
		}),

	createOutputPath: (inputPath: string, outputDir: string, newExt?: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const parsed = path.parse(inputPath);
			const fileName = newExt ? `${parsed.name}.${newExt}` : parsed.base;

			return path.join(outputDir, fileName);
		}),

	makeRelativeToBase: (fullPath: string, basePath: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;

			if (!path.isAbsolute(fullPath)) {
				return fullPath;
			}

			return path.relative(basePath, fullPath);
		}),

	ensureTrailingSlash: (dirPath: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const sep = path.sep;

			return dirPath.endsWith(sep) ? dirPath : `${dirPath}${sep}`;
		}),
};
```

**Cross-Platform Path Handling**:

```typescript
const crossPlatformPaths = Effect.gen(function* () {
	const path = yield* Path.Path;

	// Handle different path separators
	const normalizePath = (inputPath: string) => {
		// Convert all separators to current platform
		return path.normalize(inputPath.replace(/[/\\]/g, path.sep));
	};

	// Build paths that work on all platforms
	const configPaths = [
		path.join(os.homedir(), ".myapp", "config.json"),
		path.join("/etc", "myapp", "config.json"),
		path.join(process.cwd(), "config", "app.json"),
	];

	// Convert Windows paths to POSIX for URLs
	const toPosixPath = (windowsPath: string) => {
		return windowsPath.replace(/\\/g, "/");
	};

	// Convert POSIX paths to Windows
	const toWindowsPath = (posixPath: string) => {
		return posixPath.replace(/\//g, "\\");
	};

	return {
		configPaths,
		normalized: normalizePath("src\\components/Button.tsx"),
		posix: toPosixPath("src\\components\\Button.tsx"),
		windows: toWindowsPath("src/components/Button.tsx"),
	};
});
```

**File Extension Management**:

```typescript
const extensionUtils = {
	changeExtension: (filePath: string, newExt: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const parsed = path.parse(filePath);

			return path.format({
				...parsed,
				base: undefined, // Remove base to use name + ext
				ext: newExt.startsWith(".") ? newExt : `.${newExt}`,
			});
		}),

	removeExtension: (filePath: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const parsed = path.parse(filePath);

			return path.format({
				...parsed,
				base: undefined,
				ext: "",
			});
		}),

	hasExtension: (filePath: string, extensions: string[]) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const ext = path.extname(filePath).toLowerCase();

			return extensions.some(
				(validExt) => ext === (validExt.startsWith(".") ? validExt : `.${validExt}`)
			);
		}),
};
```

#### Platform-Specific Considerations

```typescript
const platformSpecific = Effect.gen(function* () {
	const path = yield* Path.Path;

	// Get platform-specific separator
	const separator = path.sep; // "/" on Unix, "\" on Windows

	// Handle drive letters on Windows
	const windowsPath = "C:\\Users\\John\\Documents";
	const parsed = path.parse(windowsPath);
	console.log(parsed.root); // "C:\\" on Windows, "/" on Unix

	// Safe path joining regardless of platform
	const safePath = path.join("home", "user", "documents", "file.txt");

	return { separator, parsed, safePath };
});
```

#### Best Practices

- Always use `path.join()` instead of string concatenation for paths
- Use `path.resolve()` to convert relative paths to absolute paths
- Use `path.normalize()` to clean up paths with `..` and `.` segments
- Check `path.isAbsolute()` before making assumptions about path type
- Use `path.relative()` for calculating relative paths between locations
- Parse paths with `path.parse()` for detailed component access
- Handle both POSIX and Windows path formats in cross-platform code
- Use the Path service consistently rather than Node.js path module directly
- Test path operations on different platforms when building cross-platform tools

---

### PlatformLogger

The PlatformLogger module provides file-based logging capabilities with configurable formatting, log levels, and file management features.

#### Core Concepts

- **File-Based Logging**: Write logs directly to files with automatic handling
- **Configurable Formatting**: Control log output format and structure
- **Log Levels**: Support for multiple severity levels with filtering
- **Integration**: Works seamlessly with Effect's built-in logging system

#### Basic File Logging

```typescript
import { PlatformLogger } from "@effect/platform";
import { Logger, Effect } from "effect";

const basicLogging = Effect.gen(function* () {
	yield* Effect.log("Application started");
	yield* Effect.logInfo("User logged in");
	yield* Effect.logWarning("Database connection slow");
	yield* Effect.logError("Failed to save data");
}).pipe(Effect.provide(PlatformLogger.layer("app.log")));
```

#### Logger Configuration

```typescript
const configuredLogging = Effect.gen(function* () {
	yield* Effect.log("Configured message");
}).pipe(
	Effect.provide(
		PlatformLogger.layer("app.log", {
			// Custom format function
			format: (entry) => {
				const timestamp = new Date(entry.date).toISOString();
				const level = entry.level._tag.toUpperCase();
				return `[${timestamp}] ${level}: ${entry.message}\n`;
			},

			// Filter log levels
			minimumLogLevel: Logger.LogLevel.Info,
		})
	)
);
```

#### Advanced Logging Patterns

**Structured Logging**:

```typescript
const structuredLogging = Effect.gen(function* () {
	// Add context to logs
	yield* Effect.log("User action").pipe(
		Effect.annotateCurrentSpan("userId", "12345"),
		Effect.annotateCurrentSpan("action", "login")
	);

	// Log with structured data
	yield* Effect.logInfo("Database query executed", {
		query: "SELECT * FROM users",
		duration: "45ms",
		rowCount: 10,
	});
}).pipe(
	Effect.provide(
		PlatformLogger.layer("structured.log", {
			format: (entry) => {
				const data = {
					timestamp: entry.date,
					level: entry.level._tag,
					message: entry.message,
					annotations: entry.annotations,
					spans: entry.spans,
				};
				return JSON.stringify(data) + "\n";
			},
		})
	)
);
```

**Multiple Log Files**:

```typescript
const multiFileLogging = Effect.gen(function* () {
	// Application logs
	yield* Effect.logInfo("Application event");

	// Error logs (separate file)
	yield* Effect.logError("Critical error occurred");

	// Access logs
	yield* Effect.log("User accessed resource").pipe(Effect.annotateLogs("category", "access"));
}).pipe(
	Effect.provide(
		Layer.mergeAll(
			// Main application log
			PlatformLogger.layer("app.log", {
				format: standardFormat,
				minimumLogLevel: Logger.LogLevel.Info,
			}),

			// Error-only log
			PlatformLogger.layer("error.log", {
				format: errorFormat,
				minimumLogLevel: Logger.LogLevel.Error,
			}),

			// Access log (filtered by annotation)
			PlatformLogger.layer("access.log", {
				format: accessFormat,
				filter: (entry) =>
					entry.annotations.has("category") && entry.annotations.get("category") === "access",
			})
		)
	)
);
```

#### Log Rotation and Management

```typescript
const logRotation = {
	checkAndRotate: (logFile: string, maxSizeBytes: number) =>
		Effect.gen(function* () {
			const fs = yield* FileSystem.FileSystem;
			const path = yield* Path.Path;

			const exists = yield* fs.exists(logFile);
			if (!exists) return;

			const stats = yield* fs.stat(logFile);
			if (stats.size > maxSizeBytes) {
				const timestamp = new Date().toISOString().replace(/[:.]/g, "-");
				const rotatedName = `${path.parse(logFile).name}-${timestamp}.log`;

				yield* fs.rename(logFile, rotatedName);
				yield* Effect.logInfo(`Log rotated to ${rotatedName}`);
			}
		}),

	cleanOldLogs: (logDir: string, keepDays: number) =>
		Effect.gen(function* () {
			const fs = yield* FileSystem.FileSystem;
			const path = yield* Path.Path;

			const files = yield* fs.readDirectory(logDir);
			const cutoffDate = new Date(Date.now() - keepDays * 24 * 60 * 60 * 1000);

			for (const file of files) {
				if (file.endsWith(".log")) {
					const filePath = path.join(logDir, file);
					const stats = yield* fs.stat(filePath);

					if (stats.mtime < cutoffDate) {
						yield* fs.remove(filePath);
						yield* Effect.logInfo(`Removed old log file: ${file}`);
					}
				}
			}
		}),
};
```

#### Custom Log Formatters

```typescript
const customFormatters = {
	// Simple format
	simple: (entry: Logger.LogEntry) => {
		return `${entry.level._tag}: ${entry.message}\n`;
	},

	// Detailed format
	detailed: (entry: Logger.LogEntry) => {
		const timestamp = new Date(entry.date).toISOString();
		const level = entry.level._tag.padEnd(5);
		const spans =
			entry.spans.length > 0 ? ` [${entry.spans.map((span) => span.label).join(" > ")}]` : "";

		return `${timestamp} ${level} ${entry.message}${spans}\n`;
	},

	// JSON format
	json: (entry: Logger.LogEntry) => {
		const logData = {
			timestamp: entry.date,
			level: entry.level._tag,
			message: entry.message,
			spans: entry.spans.map((span) => ({
				label: span.label,
				timing: span.timing,
			})),
			annotations: Object.fromEntries(entry.annotations),
		};

		return JSON.stringify(logData) + "\n";
	},

	// Colored format (for development)
	colored: (entry: Logger.LogEntry) => {
		const colors = {
			Debug: "\x1b[36m", // Cyan
			Info: "\x1b[32m", // Green
			Warning: "\x1b[33m", // Yellow
			Error: "\x1b[31m", // Red
		};

		const reset = "\x1b[0m";
		const color = colors[entry.level._tag as keyof typeof colors] || "";

		return `${color}[${entry.level._tag}]${reset} ${entry.message}\n`;
	},
};
```

#### Practical Examples

**Application Logger Service**:

```typescript
class AppLogger {
	static layer = (logFile: string) =>
		PlatformLogger.layer(logFile, {
			format: customFormatters.detailed,
			minimumLogLevel: Logger.LogLevel.Info,
		});

	static withRotation = (logFile: string, maxSizeMB: number = 10) =>
		Effect.gen(function* () {
			// Check rotation before each log session
			yield* logRotation.checkAndRotate(logFile, maxSizeMB * 1024 * 1024);

			return yield* Effect.provide(Effect.unit, AppLogger.layer(logFile));
		});

	static logRequest = (method: string, url: string, status: number, duration: number) =>
		Effect.log(`${method} ${url} ${status} ${duration}ms`).pipe(
			Effect.annotateLogs("type", "request"),
			Effect.annotateLogs("method", method),
			Effect.annotateLogs("status", status.toString())
		);

	static logError = (error: Error, context?: Record<string, unknown>) =>
		Effect.logError(error.message).pipe(
			Effect.annotateLogs("error", error.name),
			Effect.annotateLogs("stack", error.stack || ""),
			context ? Effect.annotateLogs("context", JSON.stringify(context)) : Effect.unit
		);
}
```

**Development vs Production Logging**:

```typescript
const createLoggerLayer = (env: "development" | "production") => {
	if (env === "development") {
		return PlatformLogger.layer("dev.log", {
			format: customFormatters.colored,
			minimumLogLevel: Logger.LogLevel.Debug,
		});
	} else {
		return Layer.mergeAll(
			// Application logs
			PlatformLogger.layer("app.log", {
				format: customFormatters.json,
				minimumLogLevel: Logger.LogLevel.Info,
			}),

			// Error logs
			PlatformLogger.layer("error.log", {
				format: customFormatters.json,
				minimumLogLevel: Logger.LogLevel.Error,
			})
		);
	}
};

const app = Effect.gen(function* () {
	yield* Effect.logDebug("Debug information");
	yield* Effect.logInfo("Application started");
	yield* Effect.logError("Something went wrong");
}).pipe(Effect.provide(createLoggerLayer(process.env.NODE_ENV as any)));
```

**Centralized Logging Service**:

```typescript
const CentralizedLogger = {
	create: (config: {
		appLog: string;
		errorLog: string;
		accessLog: string;
		maxSizeMB: number;
		retentionDays: number;
	}) =>
		Effect.gen(function* () {
			// Setup log rotation
			const rotateTask = Effect.schedule(
				Effect.gen(function* () {
					yield* logRotation.checkAndRotate(config.appLog, config.maxSizeMB * 1024 * 1024);
					yield* logRotation.checkAndRotate(config.errorLog, config.maxSizeMB * 1024 * 1024);
					yield* logRotation.checkAndRotate(config.accessLog, config.maxSizeMB * 1024 * 1024);
				}),
				Schedule.fixed("1 hour")
			);

			// Setup cleanup task
			const cleanupTask = Effect.schedule(
				logRotation.cleanOldLogs("logs", config.retentionDays),
				Schedule.fixed("1 day")
			);

			// Start background tasks
			yield* Effect.fork(rotateTask);
			yield* Effect.fork(cleanupTask);

			return Layer.mergeAll(
				PlatformLogger.layer(config.appLog, {
					format: customFormatters.json,
				}),
				PlatformLogger.layer(config.errorLog, {
					format: customFormatters.json,
					minimumLogLevel: Logger.LogLevel.Error,
				}),
				PlatformLogger.layer(config.accessLog, {
					format: customFormatters.simple,
					filter: (entry) =>
						entry.annotations.has("type") && entry.annotations.get("type") === "access",
				})
			);
		}),
};
```

#### Integration with Effect Tracing

```typescript
const tracingLogger = Effect.gen(function* () {
	yield* Effect.withSpan("user-operation", { kind: "server" })(
		Effect.gen(function* () {
			yield* Effect.logInfo("Starting user operation");

			yield* Effect.withSpan("database-query")(
				Effect.gen(function* () {
					yield* Effect.logDebug("Executing database query");
					yield* Effect.sleep("100 millis"); // Simulate query
					yield* Effect.logDebug("Query completed");
				})
			);

			yield* Effect.logInfo("User operation completed");
		})
	);
}).pipe(
	Effect.provide(
		PlatformLogger.layer("trace.log", {
			format: (entry) => {
				const spans = entry.spans
					.map((span) => `${span.label}(${span.timing.start}ms)`)
					.join(" > ");

				return `[${entry.level._tag}] ${spans}: ${entry.message}\n`;
			},
		})
	)
);
```

#### Best Practices

- Use appropriate log levels to control verbosity in different environments
- Implement log rotation to prevent disk space issues
- Use structured logging (JSON) in production for easier parsing
- Add meaningful annotations and context to log entries
- Separate different types of logs into different files
- Configure minimum log levels based on environment
- Monitor log file sizes and implement cleanup strategies
- Use spans and tracing for complex operation logging
- Consider performance impact of logging in high-throughput applications
- Sanitize sensitive data before logging

---

### Runtime

The Runtime module provides utilities for executing Effect programs with comprehensive error handling, exit code management, and configurable program lifecycle control.

#### Core Concepts

- **Program Execution**: Run Effect programs with automatic error handling
- **Exit Code Management**: Control process exit codes based on program outcomes
- **Signal Handling**: Manage process interruption signals (SIGINT, SIGTERM)
- **Configurable Teardown**: Custom program finalization logic

#### Basic Program Execution

```typescript
import { Runtime } from "@effect/platform";
import { Effect } from "effect";

// Simple successful program
const successProgram = Effect.succeed("Hello, World!");
Runtime.runMain(successProgram); // Exits with code 0

// Program that fails
const failProgram = Effect.fail("Something went wrong!");
Runtime.runMain(failProgram); // Exits with code 1 and logs error
```

#### Configuration Options

```typescript
const configuredProgram = Effect.gen(function* () {
	yield* Effect.logInfo("Starting application");
	yield* Effect.sleep("1 second");
	yield* Effect.logInfo("Application completed");
});

// Run with custom configuration
Runtime.runMain(configuredProgram, {
	// Disable automatic error reporting
	disableErrorReporting: false,

	// Disable pretty error formatting
	disablePrettyLogger: false,

	// Custom teardown logic
	teardown: (exit, onExit) => {
		if (exit._tag === "Success") {
			console.log("Program completed successfully");
			onExit(0);
		} else {
			console.error("Program failed with errors");
			onExit(1);
		}
	},
});
```

#### Error Handling and Exit Codes

```typescript
const errorHandling = Effect.gen(function* () {
	const value = yield* Effect.fail("Business logic error");
	return value;
}).pipe(
	Effect.catchAll((error) =>
		Effect.gen(function* () {
			yield* Effect.logError(`Handled error: ${error}`);
			return "fallback value";
		})
	)
);

// Custom exit code based on error type
const customExitCodes = Effect.gen(function* () {
	throw new Error("Critical system error");
}).pipe(
	Effect.catchAllDefect((defect) => {
		if (defect instanceof Error && defect.message.includes("Critical")) {
			return Effect.fail({ code: 2, message: defect.message });
		}
		return Effect.fail({ code: 1, message: "Unknown error" });
	})
);

Runtime.runMain(customExitCodes, {
	teardown: (exit, onExit) => {
		if (exit._tag === "Failure") {
			const cause = exit.cause;
			if (cause._tag === "Fail" && typeof cause.error === "object") {
				onExit(cause.error.code);
			} else {
				onExit(1);
			}
		} else {
			onExit(0);
		}
	},
});
```

#### Signal Handling and Graceful Shutdown

```typescript
const gracefulShutdown = Effect.gen(function* () {
	// Setup cleanup resources
	const cleanup = Effect.gen(function* () {
		yield* Effect.logInfo("Cleaning up resources...");
		yield* Effect.sleep("500 millis"); // Simulate cleanup
		yield* Effect.logInfo("Cleanup completed");
	});

	// Main application logic
	yield* Effect.gen(function* () {
		yield* Effect.logInfo("Application started");

		// Long-running operation that can be interrupted
		yield* Effect.forever(
			Effect.gen(function* () {
				yield* Effect.logInfo("Processing...");
				yield* Effect.sleep("2 seconds");
			})
		);
	}).pipe(
		Effect.ensuring(cleanup) // Cleanup runs even if interrupted
	);
});

Runtime.runMain(gracefulShutdown, {
	teardown: (exit, onExit) => {
		if (exit._tag === "Failure" && exit.cause._tag === "Interrupt") {
			console.log("Application interrupted gracefully");
			onExit(0); // Clean shutdown
		} else if (exit._tag === "Failure") {
			console.error("Application failed");
			onExit(1);
		} else {
			console.log("Application completed normally");
			onExit(0);
		}
	},
});
```

#### Advanced Runtime Patterns

**Application Context Setup**:

```typescript
const createAppRuntime = (config: AppConfig) => {
	const appLayer = Layer.mergeAll(
		DatabaseLayer.fromConfig(config.database),
		LoggerLayer.fromConfig(config.logging),
		CacheLayer.fromConfig(config.cache)
	);

	return (program: Effect.Effect<void, AppError, AppServices>) =>
		Runtime.runMain(program.pipe(Effect.provide(appLayer)), {
			teardown: (exit, onExit) => {
				const exitCode = exit._tag === "Success" ? 0 : 1;

				// Log application shutdown
				const shutdownLog =
					exit._tag === "Success"
						? "Application shutdown successfully"
						: "Application shutdown with errors";

				console.log(shutdownLog);
				onExit(exitCode);
			},
		});
};

// Usage
const app = createAppRuntime(loadConfig());
app(myApplicationProgram);
```

**Development vs Production Runtime**:

```typescript
const createRuntime = (env: "development" | "production") => {
	const config =
		env === "development"
			? {
					disablePrettyLogger: false,
					disableErrorReporting: false,
				}
			: {
					disablePrettyLogger: true,
					disableErrorReporting: false,
				};

	return (program: Effect.Effect<any, any, any>) =>
		Runtime.runMain(program, {
			...config,
			teardown: (exit, onExit) => {
				if (env === "development") {
					// Detailed logging in development
					console.log("Exit details:", exit);
				}

				const exitCode = exit._tag === "Success" ? 0 : 1;
				onExit(exitCode);
			},
		});
};
```

**Health Check Integration**:

```typescript
const healthCheckRuntime = (
	program: Effect.Effect<void, AppError, AppServices>,
	healthCheck: Effect.Effect<HealthStatus, HealthError, AppServices>
) => {
	const mainProgram = Effect.gen(function* () {
		// Start health check endpoint
		yield* Effect.fork(
			Effect.forever(
				Effect.gen(function* () {
					const health = yield* healthCheck;
					yield* Effect.logInfo(`Health: ${health.status}`);
					yield* Effect.sleep("30 seconds");
				})
			)
		);

		// Run main application
		yield* program;
	});

	return Runtime.runMain(mainProgram, {
		teardown: (exit, onExit) => {
			// Perform health check before shutdown
			const finalHealthCheck = Effect.gen(function* () {
				try {
					yield* healthCheck;
					console.log("Final health check passed");
				} catch {
					console.log("Final health check failed");
				}
			});

			Effect.runSync(
				finalHealthCheck.pipe(
					Effect.provide(/* services layer */),
					Effect.catchAll(() => Effect.unit)
				)
			);

			onExit(exit._tag === "Success" ? 0 : 1);
		},
	});
};
```

#### Testing with Runtime

```typescript
// Test helper for controlled program execution
const testRuntime = <A, E>(
	program: Effect.Effect<A, E, never>
): Promise<{ result?: A; error?: E; exitCode: number }> => {
	return new Promise((resolve) => {
		let result: A | undefined;
		let error: E | undefined;

		const testProgram = program.pipe(
			Effect.tap((value) =>
				Effect.sync(() => {
					result = value;
				})
			),
			Effect.catchAll((err) =>
				Effect.sync(() => {
					error = err;
					return undefined;
				})
			)
		);

		Runtime.runMain(testProgram, {
			disableErrorReporting: true,
			teardown: (exit, onExit) => {
				const exitCode = exit._tag === "Success" ? 0 : 1;
				resolve({ result, error, exitCode });
				onExit(exitCode);
			},
		});
	});
};

// Usage in tests
const testResult = await testRuntime(
	Effect.gen(function* () {
		yield* Effect.sleep("100 millis");
		return "test result";
	})
);

expect(testResult.result).toBe("test result");
expect(testResult.exitCode).toBe(0);
```

#### CLI Application Pattern

```typescript
const createCliApp = (
	name: string,
	version: string,
	commands: Record<string, Effect.Effect<void, CliError, CliServices>>
) => {
	const cliProgram = Effect.gen(function* () {
		const args = process.argv.slice(2);
		const command = args[0];

		if (!command || command === "help") {
			console.log(`${name} v${version}`);
			console.log("Available commands:");
			Object.keys(commands).forEach((cmd) => console.log(`  ${cmd}`));
			return;
		}

		if (command === "version") {
			console.log(version);
			return;
		}

		const commandEffect = commands[command];
		if (!commandEffect) {
			return yield* Effect.fail(new CliError(`Unknown command: ${command}`));
		}

		yield* commandEffect;
	});

	return Runtime.runMain(cliProgram, {
		teardown: (exit, onExit) => {
			if (exit._tag === "Failure") {
				const cause = exit.cause;
				if (cause._tag === "Fail" && cause.error instanceof CliError) {
					console.error(`Error: ${cause.error.message}`);
					onExit(1);
				} else {
					console.error("Unexpected error occurred");
					onExit(2);
				}
			} else {
				onExit(0);
			}
		},
	});
};
```

#### Best Practices

- Use `runMain` for all top-level program execution
- Configure appropriate error reporting based on environment
- Implement graceful shutdown with proper cleanup logic
- Use custom teardown logic for specific exit code requirements
- Handle interruption signals properly for long-running processes
- Disable pretty logging in production environments
- Test runtime behavior with different exit scenarios
- Use layers to provide application context consistently
- Implement health checks for production applications
- Log important runtime events for monitoring and debugging

---

### Terminal

The Terminal module provides an abstraction for terminal input and output operations, enabling interactive command-line applications with type-safe terminal interactions.

#### Core Concepts

- **Terminal Abstraction**: Unified interface for terminal operations
- **Input Handling**: Read user input with proper error management
- **Output Management**: Display text with formatting control
- **Interactive Applications**: Build command-line interfaces and games

#### Basic Terminal Operations

```typescript
import { Terminal } from "@effect/platform";
import { Effect } from "effect";

const basicTerminal = Effect.gen(function* () {
	const terminal = yield* Terminal.Terminal;

	// Display output to the terminal
	yield* terminal.display("Welcome to the application!");
	yield* terminal.display("Please enter your name:");

	// Read user input
	const name = yield* terminal.readLine();

	yield* terminal.display(`Hello, ${name}!`);
});
```

#### Interactive Input Validation

```typescript
const validatedInput = Effect.gen(function* () {
	const terminal = yield* Terminal.Terminal;

	const getValidEmail = (): Effect.Effect<string, never, Terminal.Terminal> =>
		Effect.gen(function* () {
			yield* terminal.display("Enter your email address:");
			const input = yield* terminal.readLine();

			if (input.includes("@") && input.includes(".")) {
				return input;
			} else {
				yield* terminal.display("Invalid email format. Please try again.");
				return yield* getValidEmail(); // Recursive retry
			}
		});

	const email = yield* getValidEmail();
	yield* terminal.display(`Email confirmed: ${email}`);

	return email;
});
```

#### Menu System

```typescript
const createMenu = (options: string[]) =>
	Effect.gen(function* () {
		const terminal = yield* Terminal.Terminal;

		const displayMenu = Effect.gen(function* () {
			yield* terminal.display("\nSelect an option:");
			options.forEach((option, index) => Effect.sync(() => console.log(`${index + 1}. ${option}`)));
			yield* terminal.display("Enter your choice (number):");
		});

		const getChoice = (): Effect.Effect<number, never, Terminal.Terminal> =>
			Effect.gen(function* () {
				yield* displayMenu;
				const input = yield* terminal.readLine();
				const choice = parseInt(input, 10);

				if (choice >= 1 && choice <= options.length) {
					return choice - 1; // Return 0-based index
				} else {
					yield* terminal.display("Invalid choice. Please try again.");
					return yield* getChoice();
				}
			});

		return yield* getChoice();
	});

// Usage
const mainMenu = createMenu(["View Profile", "Edit Settings", "View Reports", "Exit"]);

const menuApp = Effect.gen(function* () {
	const choice = yield* mainMenu;
	const terminal = yield* Terminal.Terminal;

	switch (choice) {
		case 0:
			yield* terminal.display("Viewing profile...");
			break;
		case 1:
			yield* terminal.display("Editing settings...");
			break;
		case 2:
			yield* terminal.display("Viewing reports...");
			break;
		case 3:
			yield* terminal.display("Goodbye!");
			break;
	}
});
```

#### Progress Indicators

```typescript
const progressIndicator = (total: number, current: number) => {
	const percentage = Math.round((current / total) * 100);
	const barLength = 40;
	const filledLength = Math.round((barLength * current) / total);
	const bar = "█".repeat(filledLength) + "░".repeat(barLength - filledLength);

	return `Progress: [${bar}] ${percentage}% (${current}/${total})`;
};

const longRunningTask = Effect.gen(function* () {
	const terminal = yield* Terminal.Terminal;
	const total = 10;

	for (let i = 0; i <= total; i++) {
		yield* terminal.display(`\r${progressIndicator(total, i)}`);
		yield* Effect.sleep("500 millis"); // Simulate work
	}

	yield* terminal.display("\nTask completed!");
});
```

#### Interactive Game Example

```typescript
const numberGuessingGame = Effect.gen(function* () {
	const terminal = yield* Terminal.Terminal;
	const secretNumber = Math.floor(Math.random() * 100) + 1;
	let attempts = 0;
	const maxAttempts = 7;

	yield* terminal.display("🎯 Number Guessing Game!");
	yield* terminal.display("I'm thinking of a number between 1 and 100.");
	yield* terminal.display(`You have ${maxAttempts} attempts to guess it.`);

	const gameLoop = (): Effect.Effect<boolean, never, Terminal.Terminal> =>
		Effect.gen(function* () {
			if (attempts >= maxAttempts) {
				yield* terminal.display(`💀 Game over! The number was ${secretNumber}`);
				return false;
			}

			yield* terminal.display(`\nAttempt ${attempts + 1}/${maxAttempts}`);
			yield* terminal.display("Enter your guess:");

			const input = yield* terminal.readLine();
			const guess = parseInt(input, 10);

			if (isNaN(guess) || guess < 1 || guess > 100) {
				yield* terminal.display("❌ Please enter a valid number between 1 and 100");
				return yield* gameLoop();
			}

			attempts++;

			if (guess === secretNumber) {
				yield* terminal.display(`🎉 Congratulations! You guessed it in ${attempts} attempts!`);
				return true;
			} else if (guess < secretNumber) {
				yield* terminal.display("📈 Too low! Try a higher number.");
			} else {
				yield* terminal.display("📉 Too high! Try a lower number.");
			}

			return yield* gameLoop();
		});

	yield* gameLoop();
});
```

#### Command Line Interface Framework

```typescript
interface Command {
	name: string;
	description: string;
	handler: Effect.Effect<void, CommandError, Terminal.Terminal>;
}

const createCLI = (commands: Command[]) => {
	const showHelp = Effect.gen(function* () {
		const terminal = yield* Terminal.Terminal;

		yield* terminal.display("Available commands:");
		for (const cmd of commands) {
			yield* terminal.display(`  ${cmd.name.padEnd(15)} - ${cmd.description}`);
		}
		yield* terminal.display("  help             - Show this help message");
		yield* terminal.display("  exit             - Exit the application");
	});

	const commandLoop = (): Effect.Effect<void, never, Terminal.Terminal> =>
		Effect.gen(function* () {
			const terminal = yield* Terminal.Terminal;

			yield* terminal.display("\n> ");
			const input = yield* terminal.readLine();
			const [commandName, ...args] = input.trim().split(" ");

			if (commandName === "exit") {
				yield* terminal.display("Goodbye!");
				return;
			}

			if (commandName === "help" || !commandName) {
				yield* showHelp;
				return yield* commandLoop();
			}

			const command = commands.find((cmd) => cmd.name === commandName);
			if (!command) {
				yield* terminal.display(`Unknown command: ${commandName}`);
				yield* terminal.display("Type 'help' to see available commands.");
				return yield* commandLoop();
			}

			yield* command.handler.pipe(
				Effect.catchAll((error) => terminal.display(`Error: ${error.message}`))
			);

			return yield* commandLoop();
		});

	return Effect.gen(function* () {
		const terminal = yield* Terminal.Terminal;

		yield* terminal.display("Welcome to the CLI! Type 'help' for available commands.");
		yield* commandLoop();
	});
};

// Example usage
const cliCommands: Command[] = [
	{
		name: "status",
		description: "Show system status",
		handler: Effect.gen(function* () {
			const terminal = yield* Terminal.Terminal;
			yield* terminal.display("System Status: Running");
			yield* terminal.display(`Uptime: ${process.uptime()} seconds`);
		}),
	},
	{
		name: "users",
		description: "List users",
		handler: Effect.gen(function* () {
			const terminal = yield* Terminal.Terminal;
			yield* terminal.display("Active users:");
			yield* terminal.display("- admin");
			yield* terminal.display("- user1");
			yield* terminal.display("- user2");
		}),
	},
];

const cliApp = createCLI(cliCommands);
```

#### Form Input Handling

```typescript
interface UserForm {
	name: string;
	email: string;
	age: number;
}

const collectUserInfo = Effect.gen(function* () {
	const terminal = yield* Terminal.Terminal;

	yield* terminal.display("=== User Registration ===");

	// Name input
	yield* terminal.display("Full Name:");
	const name = yield* terminal.readLine();

	// Email input with validation
	const getEmail = (): Effect.Effect<string, never, Terminal.Terminal> =>
		Effect.gen(function* () {
			yield* terminal.display("Email Address:");
			const email = yield* terminal.readLine();

			if (!email.includes("@")) {
				yield* terminal.display("Invalid email format. Please try again.");
				return yield* getEmail();
			}

			return email;
		});

	const email = yield* getEmail();

	// Age input with validation
	const getAge = (): Effect.Effect<number, never, Terminal.Terminal> =>
		Effect.gen(function* () {
			yield* terminal.display("Age:");
			const ageInput = yield* terminal.readLine();
			const age = parseInt(ageInput, 10);

			if (isNaN(age) || age < 1 || age > 120) {
				yield* terminal.display("Please enter a valid age (1-120).");
				return yield* getAge();
			}

			return age;
		});

	const age = yield* getAge();

	// Confirmation
	const userInfo: UserForm = { name, email, age };

	yield* terminal.display("\n=== Confirmation ===");
	yield* terminal.display(`Name: ${userInfo.name}`);
	yield* terminal.display(`Email: ${userInfo.email}`);
	yield* terminal.display(`Age: ${userInfo.age}`);
	yield* terminal.display("\nIs this information correct? (y/n)");

	const confirmation = yield* terminal.readLine();

	if (confirmation.toLowerCase() === "y" || confirmation.toLowerCase() === "yes") {
		yield* terminal.display("Registration completed!");
		return userInfo;
	} else {
		yield* terminal.display("Registration cancelled.");
		return yield* collectUserInfo(); // Start over
	}
});
```

#### Practical Examples

**System Administration Tool**:

```typescript
const systemAdmin = Effect.gen(function* () {
	const terminal = yield* Terminal.Terminal;

	yield* terminal.display("🖥️  System Administration Tool");

	const choice = yield* createMenu([
		"Check Disk Usage",
		"View Running Processes",
		"System Information",
		"Network Status",
	]);

	switch (choice) {
		case 0:
			yield* terminal.display("Checking disk usage...");
			// Integrate with Command module
			break;
		case 1:
			yield* terminal.display("Listing processes...");
			break;
		case 2:
			yield* terminal.display("System Information:");
			yield* terminal.display(`Platform: ${process.platform}`);
			yield* terminal.display(`Node.js: ${process.version}`);
			break;
		case 3:
			yield* terminal.display("Checking network...");
			break;
	}
});
```

**Interactive Configuration Setup**:

```typescript
const configSetup = Effect.gen(function* () {
	const terminal = yield* Terminal.Terminal;

	yield* terminal.display("⚙️  Application Configuration Setup");

	// Database configuration
	yield* terminal.display("\n--- Database Configuration ---");
	yield* terminal.display("Database Host (default: localhost):");
	const dbHost = yield* terminal
		.readLine()
		.pipe(Effect.map((input) => input.trim() || "localhost"));

	yield* terminal.display("Database Port (default: 5432):");
	const dbPortInput = yield* terminal.readLine();
	const dbPort = parseInt(dbPortInput) || 5432;

	// API configuration
	yield* terminal.display("\n--- API Configuration ---");
	yield* terminal.display("API Port (default: 3000):");
	const apiPortInput = yield* terminal.readLine();
	const apiPort = parseInt(apiPortInput) || 3000;

	const config = {
		database: {
			host: dbHost,
			port: dbPort,
		},
		api: {
			port: apiPort,
		},
	};

	yield* terminal.display("\n--- Configuration Summary ---");
	yield* terminal.display(JSON.stringify(config, null, 2));

	return config;
});
```

#### Best Practices

- Validate user input immediately and provide clear error messages
- Use recursive functions for input retry logic
- Implement clear menu systems for complex interactions
- Provide confirmation steps for destructive operations
- Handle edge cases like empty input or special characters
- Use progress indicators for long-running operations
- Design responsive interfaces that handle interruption gracefully
- Test terminal applications across different terminal environments
- Consider accessibility and provide alternative input methods where needed
- Use clear, consistent messaging and formatting throughout the interface

---

## Remaining Requirements Management

### Layer Memoization

Layer memoization is a crucial optimization technique in Effect that prevents redundant service initialization when layers are used multiple times in a dependency graph.

#### Core Concepts

**Memoization**: A layer is created once and reused across all its dependents, avoiding duplicate initialization work.

**Reference Equality**: Layers are memoized based on their reference - the same layer instance will be shared when provided globally.

#### Automatic Memoization

When providing layers globally, Effect automatically memoizes them:

```typescript
import { Effect, Layer, Context } from "effect";

// Service definitions
class A extends Context.Tag("A")<A, { value: number }>() {}
class B extends Context.Tag("B")<B, { data: string }>() {}
class C extends Context.Tag("C")<C, { flag: boolean }>() {}

// Layer implementations
const ALive = Layer.effect(
	A,
	Effect.gen(function* () {
		yield* Console.log("Constructing A");
		return { value: 42 };
	})
);

const BLive = Layer.effect(
	B,
	Effect.gen(function* () {
		const a = yield* A;
		yield* Console.log("Constructing B");
		return { data: `B(${a.value})` };
	})
).pipe(Layer.provide(ALive));

const CLive = Layer.effect(
	C,
	Effect.gen(function* () {
		const a = yield* A;
		yield* Console.log("Constructing C");
		return { flag: a.value > 0 };
	})
).pipe(Layer.provide(ALive));

// Using both B and C
const program = Effect.gen(function* () {
	const b = yield* B;
	const c = yield* C;
	return { b, c };
});

// ALive is constructed only once!
const runnable = Effect.provide(program, Layer.merge(BLive, CLive));
```

Output:

```
Constructing A  // Only once!
Constructing B
Constructing C
```

#### Manual Memoization

For cases where automatic memoization doesn't apply (like local provision), use `Layer.memoize`:

```typescript
const program = Effect.gen(function* () {
	// Manual memoization for explicit control
	const memoized = yield* Layer.memoize(ALive);

	// Both will use the same instance
	const b = yield* Effect.provide(B, memoized);
	const c = yield* Effect.provide(C, memoized);

	return { b, c };
});
```

#### Common Patterns

**Shared Database Connection**:

```typescript
class Database extends Context.Tag("Database")<
	Database,
	{ query: (sql: string) => Effect.Effect<any[]> }
>() {}

const DatabaseLive = Layer.effect(
	Database,
	Effect.gen(function* () {
		yield* Console.log("Establishing database connection");
		const connection = yield* createConnection();

		return {
			query: (sql) => Effect.promise(() => connection.query(sql)),
		};
	})
);

// Multiple services using the same database
const UsersLive = Layer.effect(
	Users,
	Effect.gen(function* () {
		const db = yield* Database;
		// Uses memoized database connection
	})
).pipe(Layer.provide(DatabaseLive));

const OrdersLive = Layer.effect(
	Orders,
	Effect.gen(function* () {
		const db = yield* Database;
		// Reuses the same database connection
	})
).pipe(Layer.provide(DatabaseLive));
```

**Configuration Layer**:

```typescript
const ConfigLive = Layer.effect(
	Config,
	Effect.gen(function* () {
		yield* Console.log("Loading configuration");
		const config = yield* loadConfig();
		return config;
	})
);

// Automatically memoized when used by multiple services
const AppLive = Layer.merge(HttpServerLive, DatabaseLive, CacheLive).pipe(
	Layer.provide(ConfigLive)
);
```

#### Best Practices

1. **Reuse Layer Instances**: Create layers once and reuse them
2. **Global Provision**: Prefer providing layers at the program level
3. **Be Careful with Dynamic Layers**: Dynamically created layers lose memoization
4. **Use `Layer.memoize` for Local Provision**: When you need explicit control

### Managing Layers

Layers are Effect's solution for dependency injection, providing a clean way to construct services with complex dependency graphs.

#### What Are Layers?

Layers are "recipes" for constructing services. They encapsulate:

- How to create a service
- What dependencies are needed
- How to handle construction errors

**Layer Type Structure**:

```typescript
Layer<RequirementsOut, Error, RequirementsIn>;
```

- `RequirementsOut`: Services this layer provides
- `Error`: Possible construction errors
- `RequirementsIn`: Services this layer needs

#### Creating Layers

**Simple Service (No Dependencies)**:

```typescript
class Random extends Context.Tag("Random")<Random, { next: () => Effect.Effect<number> }>() {}

const RandomLive = Layer.succeed(Random, { next: () => Effect.sync(() => Math.random()) });
```

**Service with Dependencies**:

```typescript
class Logger extends Context.Tag("Logger")<
	Logger,
	{ log: (message: string) => Effect.Effect<void> }
>() {}

const LoggerLive = Layer.effect(
	Logger,
	Effect.gen(function* () {
		const config = yield* Config;
		const prefix = config.logPrefix;

		return {
			log: (message) => Console.log(`${prefix}: ${message}`),
		};
	})
);
```

#### Composing Layers

**Merging Layers**:

```typescript
// Combine independent layers
const AppConfigLive = Layer.merge(ConfigLive, RandomLive);

// Both Config and Random are available
const program = Effect.gen(function* () {
	const config = yield* Config;
	const random = yield* Random;
	// ...
});
```

**Sequential Composition**:

```typescript
// Logger depends on Config
const MainLive = ConfigLive.pipe(Layer.provide(LoggerLive));
```

**Complex Dependencies**:

```typescript
// Service dependency graph
const RepositoryLive = Layer.effect(
	Repository,
	Effect.gen(function* () {
		const db = yield* Database;
		const logger = yield* Logger;
		// ...
	})
);

const ServiceLive = Layer.effect(
	Service,
	Effect.gen(function* () {
		const repo = yield* Repository;
		const cache = yield* Cache;
		const logger = yield* Logger;
		// ...
	})
);

// Compose the full application layer
const AppLive = Layer.merge(ConfigLive, DatabaseLive).pipe(
	Layer.provide(Layer.merge(LoggerLive, CacheLive)),
	Layer.provide(RepositoryLive),
	Layer.provide(ServiceLive)
);
```

#### Layer Lifecycle

**Scoped Resources**:

```typescript
const ServerLive = Layer.scoped(
	Server,
	Effect.gen(function* () {
		const config = yield* Config;

		yield* Console.log("Starting server...");
		const server = yield* startServer(config.port);

		// Cleanup on scope close
		yield* Effect.addFinalizer(() =>
			Console.log("Shutting down server...").pipe(Effect.zipRight(stopServer(server)))
		);

		return server;
	})
);
```

**Resource Management**:

```typescript
const ConnectionPoolLive = Layer.scoped(
	ConnectionPool,
	Effect.gen(function* () {
		const config = yield* Config;

		// Acquire resources
		const pool = yield* createPool(config.database);

		// Register cleanup
		yield* Effect.addFinalizer(() => Effect.promise(() => pool.close()));

		return pool;
	})
);
```

#### Advanced Patterns

**Fresh Layers**:

```typescript
// Create a new instance each time
const FreshLoggerLive = Layer.fresh(LoggerLive);

// Each service gets its own logger instance
const Service1Live = Layer.provide(ServiceALive, FreshLoggerLive);
const Service2Live = Layer.provide(ServiceBLive, FreshLoggerLive);
```

**Suspended Layers**:

```typescript
// Delay layer construction
const LazyConfigLive = Layer.suspend(() => {
	const env = process.env.NODE_ENV;
	return env === "production" ? ProductionConfigLive : DevelopmentConfigLive;
});
```

**Layer Retry**:

```typescript
// Retry layer construction on failure
const ResilientDatabaseLive = DatabaseLive.pipe(Layer.retry(Schedule.exponential("100 millis")));
```

**Testing with Layers**:

```typescript
// Test layer implementations
const TestDatabaseLive = Layer.succeed(Database, {
	query: () => Effect.succeed([{ id: 1, name: "Test" }]),
});

// Swap implementations for testing
const TestAppLive = AppLive.pipe(Layer.provide(TestDatabaseLive));
```

#### Best Practices

1. **Keep Services Interface-Focused**: Define what, not how
2. **Manage Dependencies at Construction**: Use layers for DI
3. **Avoid Service Requirements in Methods**: Keep interfaces clean
4. **Use Scoped Layers for Resources**: Ensure proper cleanup
5. **Compose Layers Incrementally**: Build from simple to complex
6. **Test with Alternative Layers**: Easy testing through layer swapping
7. **Document Layer Requirements**: Make dependencies explicit

---

## Testing

### TestClock

TestClock is Effect's powerful testing utility that allows precise control over time during tests without waiting for actual time to pass.

#### Core Concepts

**Purpose**: Enable testing of time-dependent effects by manually controlling clock progression.

**Key Characteristics**:

- Clock time doesn't progress automatically
- Manual time advancement triggers scheduled effects
- Eliminates real-time delays in unit tests

#### Basic Usage

```typescript
import { TestClock, Effect, TestServices } from "effect";

const testProgram = Effect.gen(function* () {
	// Fork a time-dependent effect
	const fiber = yield* Effect.delay("5 minutes")(Console.log("5 minutes passed!")).pipe(
		Effect.fork
	);

	// Advance time manually
	yield* TestClock.adjust("5 minutes");

	// Wait for effect to complete
	yield* Fiber.join(fiber);
}).pipe(Effect.provide(TestServices.TestServices));
```

#### Key APIs

**Time Adjustment**:

```typescript
// Advance time by duration
yield * TestClock.adjust("10 seconds");
yield * TestClock.adjust(Duration.minutes(5));

// Set absolute time
yield * TestClock.setTime(new Date("2024-01-01"));

// Get current test time
const currentTime = yield * TestClock.currentTimeMillis;
```

#### Common Testing Patterns

**Timeout Testing**:

```typescript
const timeoutTest = Effect.gen(function* () {
	const result = yield* Effect.sleep("2 minutes").pipe(
		Effect.timeoutTo({
			duration: "1 minute",
			onSuccess: () => "completed",
			onTimeout: () => "timed out",
		}),
		Effect.fork
	);

	// Don't advance time enough to complete
	yield* TestClock.adjust("30 seconds");
	const intermediate = yield* Fiber.poll(result);
	// Should still be running

	// Advance past timeout
	yield* TestClock.adjust("45 seconds");
	const final = yield* Fiber.join(result);
	// Should be "timed out"

	return final;
}).pipe(Effect.provide(TestServices.TestServices));
```

**Recurring Effects**:

```typescript
const recurringTest = Effect.gen(function* () {
	const counter = yield* Ref.make(0);

	// Start recurring effect
	const fiber = yield* Effect.gen(function* () {
		yield* Ref.update(counter, (n) => n + 1);
	}).pipe(Effect.delay("1 hour"), Effect.forever, Effect.fork);

	// Test multiple cycles
	for (let i = 0; i < 5; i++) {
		yield* TestClock.adjust("1 hour");
		const count = yield* Ref.get(counter);
		yield* Effect.sync(() => expect(count).toBe(i + 1));
	}

	yield* Fiber.interrupt(fiber);
}).pipe(Effect.provide(TestServices.TestServices));
```

**Deferred Execution**:

```typescript
const deferredTest = Effect.gen(function* () {
	const deferred = yield* Deferred.make<string, never>();

	// Schedule completion after delay
	const completionFiber = yield* Effect.gen(function* () {
		yield* Effect.sleep("10 seconds");
		yield* Deferred.succeed(deferred, "completed");
	}).pipe(Effect.fork);

	// Test that it's not completed yet
	const immediate = yield* Deferred.poll(deferred);
	yield* Effect.sync(() => expect(immediate).toBeNone());

	// Advance time and test completion
	yield* TestClock.adjust("10 seconds");
	const result = yield* Deferred.await(deferred);
	yield* Effect.sync(() => expect(result).toBe("completed"));
}).pipe(Effect.provide(TestServices.TestServices));
```

#### Advanced Patterns

**Racing with Time**:

```typescript
const raceTest = Effect.gen(function* () {
	const slowTask = Effect.sleep("5 minutes").pipe(Effect.as("slow"));

	const timeout = Effect.sleep("2 minutes").pipe(Effect.as("timeout"));

	const raceFiber = yield* Effect.race(slowTask, timeout).pipe(Effect.fork);

	// Fast-forward to timeout
	yield* TestClock.adjust("2 minutes");
	const result = yield* Fiber.join(raceFiber);

	yield* Effect.sync(() => expect(result).toBe("timeout"));
}).pipe(Effect.provide(TestServices.TestServices));
```

**Schedule Testing**:

```typescript
const scheduleTest = Effect.gen(function* () {
	const attempts = yield* Ref.make(0);

	const retryingEffect = Effect.gen(function* () {
		yield* Ref.update(attempts, (n) => n + 1);
		const count = yield* Ref.get(attempts);
		if (count < 3) {
			return yield* Effect.fail("not ready");
		}
		return "success";
	}).pipe(Effect.retry(Schedule.spaced("1 minute")));

	const fiber = yield* Effect.fork(retryingEffect);

	// Advance through retry schedule
	yield* TestClock.adjust("1 minute"); // First retry
	yield* TestClock.adjust("1 minute"); // Second retry
	yield* TestClock.adjust("1 minute"); // Success

	const result = yield* Fiber.join(fiber);
	yield* Effect.sync(() => expect(result).toBe("success"));
}).pipe(Effect.provide(TestServices.TestServices));
```

#### Best Practices

1. **Always Provide TestServices**: Include `TestServices.TestServices` layer
2. **Fork Time-Dependent Effects**: Use `Effect.fork` for concurrent time effects
3. **Strategic Time Advancement**: Advance time precisely to test exact timing
4. **Test Edge Cases**: Verify behavior at timeout boundaries
5. **Clean Up Resources**: Interrupt fibers and clean up state between tests

---

## Trait

### Equal

The Equal trait provides a mechanism for implementing value-based equality checks in TypeScript, going beyond JavaScript's default reference-based comparison.

#### Core Concepts

**Purpose**: Enable custom equality logic for objects based on their content rather than memory addresses.

**Benefits**:

- Predictable object comparisons
- Data integrity in collections
- Support for value-based equality semantics

#### Implementation Methods

**Manual Implementation**:

```typescript
import { Equal, Hash } from "effect";

class Person implements Equal {
	constructor(
		readonly id: number,
		readonly name: string,
		readonly age: number
	) {}

	[Equal.symbol](that: Equal): boolean {
		if (that instanceof Person) {
			return (
				Equal.equals(this.id, that.id) &&
				Equal.equals(this.name, that.name) &&
				Equal.equals(this.age, that.age)
			);
		}
		return false;
	}

	[Hash.symbol](): number {
		return Hash.combine(Hash.hash(this.id), Hash.hash(this.name), Hash.hash(this.age));
	}
}

// Usage
const person1 = new Person(1, "Alice", 30);
const person2 = new Person(1, "Alice", 30);
const person3 = new Person(2, "Bob", 25);

Equal.equals(person1, person2); // true (same content)
Equal.equals(person1, person3); // false (different content)
```

**Using Data Module** (Simplified):

```typescript
import { Data, Equal } from "effect";

// Automatic equality implementation
const alice = Data.struct({
	id: 1,
	name: "Alice",
	age: 30,
});

const alice2 = Data.struct({
	id: 1,
	name: "Alice",
	age: 30,
});

const bob = Data.struct({
	id: 2,
	name: "Bob",
	age: 25,
});

Equal.equals(alice, alice2); // true
Equal.equals(alice, bob); // false
```

#### Integration with Collections

**HashSet Example**:

```typescript
import { HashSet, Data, Equal } from "effect";

const User = Data.struct<{ id: number; name: string }>;

const users = HashSet.empty<typeof User>().pipe(
	HashSet.add(User({ id: 1, name: "Alice" })),
	HashSet.add(User({ id: 1, name: "Alice" })), // Duplicate (same content)
	HashSet.add(User({ id: 2, name: "Bob" }))
);

// Only 2 unique users
console.log(HashSet.size(users)); // 2
```

**HashMap Example**:

```typescript
import { HashMap, Data } from "effect";

const Product = Data.struct<{
	id: string;
	name: string;
	price: number;
}>;

const inventory = HashMap.empty<typeof Product, number>().pipe(
	HashMap.set(Product({ id: "123", name: "Widget", price: 9.99 }), 100),
	HashMap.set(Product({ id: "456", name: "Gadget", price: 19.99 }), 50)
);

// Look up by value equality
const widget = Product({ id: "123", name: "Widget", price: 9.99 });
const stock = HashMap.get(inventory, widget); // Some(100)
```

#### Advanced Patterns

**Nested Structures**:

```typescript
const Address = Data.struct<{
	street: string;
	city: string;
	zipCode: string;
}>;

const Employee = Data.struct<{
	id: number;
	name: string;
	address: typeof Address;
}>;

const emp1 = Employee({
	id: 1,
	name: "Alice",
	address: Address({
		street: "123 Main St",
		city: "Springfield",
		zipCode: "12345",
	}),
});

const emp2 = Employee({
	id: 1,
	name: "Alice",
	address: Address({
		street: "123 Main St",
		city: "Springfield",
		zipCode: "12345",
	}),
});

Equal.equals(emp1, emp2); // true (deep equality)
```

#### Best Practices

1. **Use Data Module**: Prefer `Data.struct()` for simple cases
2. **Implement Hash**: Always implement both Equal and Hash together
3. **Consistent Logic**: Ensure equal objects have equal hash codes
4. **Performance**: Base equality on most discriminating properties first
5. **Immutability**: Work best with immutable data structures

### Hash

The Hash trait optimizes equality checks by providing a quick preliminary comparison mechanism, particularly valuable in hash-based data structures.

#### Core Concepts

**Purpose**: Enable fast equality checks by generating hash codes that can quickly eliminate non-equal values.

**Hash Comparison Logic**:

- Different hash codes -> definitely not equal
- Same hash codes -> potentially equal (requires full equality check)
- Dramatically speeds up collection operations

#### Implementation

**Basic Implementation**:

```typescript
import { Hash, Equal } from "effect";

class Product implements Equal, Hash {
	constructor(
		readonly sku: string,
		readonly name: string,
		readonly price: number
	) {}

	[Equal.symbol](that: Equal): boolean {
		return (
			that instanceof Product &&
			this.sku === that.sku &&
			this.name === that.name &&
			this.price === that.price
		);
	}

	[Hash.symbol](): number {
		// Hash based on most unique property
		return Hash.hash(this.sku);
	}
}
```

**Advanced Hashing**:

```typescript
class ComplexKey implements Equal, Hash {
	constructor(
		readonly userId: number,
		readonly timestamp: Date,
		readonly action: string
	) {}

	[Equal.symbol](that: Equal): boolean {
		return (
			that instanceof ComplexKey &&
			this.userId === that.userId &&
			this.timestamp.getTime() === that.timestamp.getTime() &&
			this.action === that.action
		);
	}

	[Hash.symbol](): number {
		// Combine multiple hash values
		return Hash.combine(
			Hash.hash(this.userId),
			Hash.hash(this.timestamp.getTime()),
			Hash.hash(this.action)
		);
	}
}
```

#### Hash Utilities

**Combining Hashes**:

```typescript
// Combine multiple hash values
const combinedHash = Hash.combine(Hash.hash("string"), Hash.hash(42), Hash.hash(true));

// Hash arrays
const arrayHash = Hash.array([1, 2, 3, 4]);

// Hash with custom structure
const structHash = Hash.structure({
	name: "Alice",
	age: 30,
	active: true,
});
```

#### Performance Optimization

**Strategic Hash Design**:

```typescript
class CacheKey implements Equal, Hash {
	constructor(
		readonly endpoint: string,
		readonly params: Record<string, unknown>,
		readonly userId: number
	) {}

	[Hash.symbol](): number {
		// Use most discriminating properties for hash
		return Hash.combine(
			Hash.hash(this.endpoint),
			Hash.hash(this.userId)
			// Skip params hash for performance if endpoint+userId is unique enough
		);
	}

	[Equal.symbol](that: Equal): boolean {
		return (
			that instanceof CacheKey &&
			this.endpoint === that.endpoint &&
			this.userId === that.userId &&
			Equal.equals(this.params, that.params)
		); // Full check only if hash matches
	}
}
```

#### Best Practices

1. **Hash Most Unique Properties**: Base hash on properties that best distinguish objects
2. **Consistent Hashing**: Equal objects must have equal hash codes
3. **Performance Balance**: Balance hash computation cost vs discrimination
4. **Avoid Hash Collisions**: Design hash functions to minimize collisions
5. **Use Built-in Utilities**: Leverage `Hash.combine()` and other utilities
6. **Test Hash Distribution**: Ensure good hash distribution for your data

---
