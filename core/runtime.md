# Runtime System

The Effect Runtime System is responsible for executing Effect programs, transforming immutable descriptions into actual execution with proper error handling, resource management, and concurrency.

## Core Components

The runtime consists of three main components:

### 1. Context<R>

Provides required resources and services to the Effect program.

### 2. FiberRefs

Tracks fiber-specific state (similar to thread-local storage) including:

- Current span for tracing
- Log annotations
- Runtime flags
- Fork scope

### 3. RuntimeFlags

Configures runtime behavior such as:

- Interruption handling
- Cooperative yielding
- Stack trace collection
- Logging and metrics

## Execution Flow

```
┌────────────────────────────────┐
│  Context<R> + Effect<A, E, R>  │
└────────────────────────────────┘
               │
               ▼
┌────────────────────────────────┐
│      Effect Runtime System     │
│                                │
│  • Execute program steps       │
│  • Handle errors               │
│  • Manage concurrency         │
│  • Resource cleanup           │
│  • Interruption handling      │
└────────────────────────────────┘
               │
               ▼
┌────────────────────────────────┐
│          Exit<A, E>            │
└────────────────────────────────┘
```

## Runtime Types

### Default Runtime

Most Effect programs use the default runtime automatically:

```typescript
import { Effect } from "effect";

const program = Effect.gen(function* () {
	yield* Effect.log("Hello, World!");
	return 42;
});

// Uses default runtime
Effect.runPromise(program).then(console.log);
```

### ManagedRuntime

For applications that need to configure services and manage lifecycle:

```typescript
import { ManagedRuntime, Layer } from "effect";

// Create application layer
const AppLayer = Layer.merge(DatabaseLive, LoggerLive);

// Create managed runtime
const runtime = ManagedRuntime.make(AppLayer);

// Use runtime
const program = Effect.gen(function* () {
	const db = yield* Database;
	const users = yield* db.query("SELECT * FROM users");
	return users;
});

// Execute with managed runtime
runtime.runPromise(program).then(console.log);

// Cleanup when application shuts down
runtime.dispose();
```

### Custom Runtime

For advanced use cases requiring fine-grained control:

```typescript
import { Runtime, Context, FiberRefs, RuntimeFlags } from "effect";

const customRuntime = Runtime.make({
	context: Context.make(MyService, myServiceImpl),
	fiberRefs: FiberRefs.empty(),
	runtimeFlags: RuntimeFlags.enable(RuntimeFlags.none, RuntimeFlags.Interruption),
});

// Use custom runtime
Runtime.runPromise(customRuntime)(program);
```

## Runtime Methods

### Basic Execution

```typescript
// Convert to Promise
Effect.runPromise(effect);

// Synchronous execution (throws on failure)
Effect.runSync(effect);

// Get Exit result
Effect.runPromiseExit(effect);
Effect.runSyncExit(effect);

// Background execution
Effect.runFork(effect);

// With callback
Effect.runCallback(effect, (exit) => {
	console.log("Effect completed:", exit);
});
```

### Runtime-Specific Execution

```typescript
// With custom runtime
Runtime.runPromise(customRuntime)(effect);
Runtime.runSync(customRuntime)(effect);
Runtime.runFork(customRuntime)(effect);

// With managed runtime
const managedRuntime = ManagedRuntime.make(layer);
managedRuntime.runPromise(effect);
managedRuntime.runSync(effect);
managedRuntime.runFork(effect);
```

## Runtime Responsibilities

### 1. Program Execution

The runtime executes Effect programs step by step:

```typescript
const program = Effect.gen(function* () {
	yield* Effect.log("Step 1");
	const result = yield* computeValue();
	yield* Effect.log(`Step 2: ${result}`);
	return result * 2;
});

// Runtime executes each step in sequence
Effect.runPromise(program);
```

### 2. Error Handling

Manages both expected and unexpected errors:

```typescript
const program = Effect.gen(function* () {
	try {
		return yield* riskyOperation();
	} catch (defect) {
		// Runtime catches defects
		yield* Effect.logError(`Unexpected error: ${defect}`);
		throw defect;
	}
}).pipe(
	Effect.catchAll((error) => {
		// Runtime handles expected errors
		return Effect.succeed(`Handled: ${error}`);
	})
);
```

### 3. Resource Management

Ensures proper resource cleanup:

```typescript
const program = Effect.gen(function* () {
	const resource = yield* acquireResource();

	yield* Effect.addFinalizer(() =>
		Effect.sync(() => {
			console.log("Cleaning up resource");
			resource.cleanup();
		})
	);

	return yield* useResource(resource);
});

// Runtime guarantees finalizer execution
Effect.runPromise(program);
```

### 4. Concurrency Management

Handles fiber creation and coordination:

```typescript
const program = Effect.gen(function* () {
	// Runtime manages fiber lifecycle
	const fiber1 = yield* Effect.fork(task1);
	const fiber2 = yield* Effect.fork(task2);

	const [result1, result2] = yield* Effect.all([Fiber.join(fiber1), Fiber.join(fiber2)]);

	return { result1, result2 };
});
```

### 5. Cooperative Yielding

Ensures fair execution and responsiveness:

```typescript
const longRunningTask = Effect.gen(function* () {
	for (let i = 0; i < 1000000; i++) {
		// Runtime periodically yields control
		if (i % 10000 === 0) {
			yield* Effect.yieldNow(); // Explicit yield point
		}
		// Do work
	}
});
```

## Platform-Specific Runtimes

### Node.js Runtime

```typescript
import { NodeRuntime } from "@effect/platform-node";

const program = Effect.gen(function* () {
	yield* Effect.log("Running on Node.js");
	return "Node.js application";
});

// Graceful shutdown handling
NodeRuntime.runMain(program);
```

### Browser Runtime

```typescript
import { BrowserRuntime } from "@effect/platform-browser";

const program = Effect.gen(function* () {
	yield* Effect.log("Running in browser");
	return "Browser application";
});

BrowserRuntime.runMain(program);
```

## Runtime Configuration

### Configuring Runtime Flags

```typescript
import { RuntimeFlags } from "effect";

// Enable specific features
const flags = RuntimeFlags.enable(RuntimeFlags.none, RuntimeFlags.Interruption, RuntimeFlags.OpLog);

const runtime = Runtime.make({
	context: Context.empty(),
	fiberRefs: FiberRefs.empty(),
	runtimeFlags: flags,
});
```

### Available RuntimeFlags

- `Interruption`: Enable fiber interruption
- `OpLog`: Log Effect operations (debugging)
- `OpSupervision`: Enable operation supervision
- `RuntimeMetrics`: Collect runtime metrics
- `WindDown`: Graceful shutdown support

### FiberRefs Configuration

```typescript
const customFiberRefs = FiberRefs.empty().pipe(
	FiberRefs.set(FiberRef.currentLogLevel, LogLevel.Debug),
	FiberRefs.set(FiberRef.currentLogAnnotations, HashMap.make(["service", "my-app"]))
);

const runtime = Runtime.make({
	context: Context.empty(),
	fiberRefs: customFiberRefs,
	runtimeFlags: RuntimeFlags.none,
});
```

## Error Handling in Runtime

### Handling Runtime Failures

```typescript
const program = Effect.gen(function* () {
	return yield* Effect.die("Critical failure");
});

Effect.runPromiseExit(program).then((exit) => {
	if (Exit.isFailure(exit)) {
		console.error("Program failed:", Cause.pretty(exit.cause));
	} else {
		console.log("Program succeeded:", exit.value);
	}
});
```

### Unhandled Error Recovery

```typescript
const robustProgram = program.pipe(
	Effect.catchAllDefect((defect) => {
		// Handle programming errors
		console.error("Unhandled defect:", defect);
		return Effect.succeed("Recovered from defect");
	})
);
```

## Production Patterns

### Application Bootstrap

```typescript
const bootstrap = Effect.gen(function* () {
	// Load configuration
	const config = yield* loadConfiguration();

	// Initialize services
	const database = yield* initializeDatabase(config.database);
	const logger = yield* initializeLogger(config.logging);

	// Create application layer
	const appLayer = Layer.merge(Layer.succeed(Database, database), Layer.succeed(Logger, logger));

	return appLayer;
});

const main = Effect.gen(function* () {
	const layer = yield* bootstrap;

	return yield* applicationLogic.pipe(Effect.provide(layer));
});

// Run with proper error handling
Effect.runPromise(main).catch((error) => {
	console.error("Application failed to start:", error);
	process.exit(1);
});
```

### Graceful Shutdown

```typescript
import { NodeRuntime } from "@effect/platform-node";

const application = Effect.gen(function* () {
	yield* Effect.log("Application starting...");

	// Setup cleanup
	yield* Effect.addFinalizer(() =>
		Effect.gen(function* () {
			yield* Effect.log("Shutting down gracefully...");
			yield* closeConnections();
			yield* flushLogs();
		})
	);

	// Main application logic
	yield* runServer();
});

// NodeRuntime handles SIGINT/SIGTERM
NodeRuntime.runMain(application);
```

### Runtime Monitoring

```typescript
const monitoredRuntime = Runtime.make({
	context: Context.empty(),
	fiberRefs: FiberRefs.empty(),
	runtimeFlags: RuntimeFlags.enable(RuntimeFlags.none, RuntimeFlags.RuntimeMetrics),
});

const program = Effect.gen(function* () {
	// Your application logic
	yield* applicationWorkflow();

	// Get runtime metrics
	const metrics = yield* Metric.snapshot;
	yield* Effect.log(`Runtime metrics: ${JSON.stringify(metrics)}`);
});
```

## Best Practices

### 1. Use Appropriate Runtime for Context

```typescript
// ✅ For applications
const app = ManagedRuntime.make(AppLayer);

// ✅ For libraries
export const myLibraryFunction = (input: string) =>
	Effect.gen(function* () {
		// Library logic that can be run with any runtime
		return yield* processInput(input);
	});

// ❌ Don't create custom runtimes unless necessary
const unnecessaryRuntime = Runtime.make({
	// Complex configuration for simple use case
});
```

### 2. Handle Errors at Runtime Boundaries

```typescript
// ✅ Handle errors where runtime meets application
const main = Effect.gen(function* () {
	return yield* businessLogic();
}).pipe(
	Effect.catchAll((error) => {
		console.error("Business logic failed:", error);
		return Effect.succeed("Fallback result");
	}),
	Effect.tapErrorCause((cause) =>
		Effect.sync(() => {
			// Log unexpected errors
			console.error("Unexpected failure:", Cause.pretty(cause));
		})
	)
);

Effect.runPromise(main);
```

### 3. Use Platform Runtimes for Applications

```typescript
// ✅ For Node.js applications
import { NodeRuntime } from "@effect/platform-node";

NodeRuntime.runMain(program); // Handles signals, graceful shutdown

// ✅ For browser applications
import { BrowserRuntime } from "@effect/platform-browser";

BrowserRuntime.runMain(program); // Browser-optimized runtime
```

### 4. Configure Runtime for Environment

```typescript
const productionRuntime = Runtime.make({
	context: Context.empty(),
	fiberRefs: FiberRefs.empty(),
	runtimeFlags:
		process.env.NODE_ENV === "production"
			? RuntimeFlags.none // Minimal overhead
			: RuntimeFlags.enable(RuntimeFlags.none, RuntimeFlags.OpLog), // Debug info
});
```

## Next Steps

Now that you understand the runtime system, explore:

- [Error Management](../error-management/) for comprehensive error handling
- [Concurrency](../concurrency/) for fiber-based concurrent programming
- [Services & Layers](../requirements-management/) for dependency injection
- [Platform](../platform/) for cross-platform abstractions
