# Effect Documentation Notes - Part 4

<!-- TODO: Better organization of topics to avoid overlap with other parts:
   - Part 1 (effect-docs-notes.md): Core fundamentals, basic error management, concurrency, data types
   - Part 2 (effect-docs-notes-part2.md): Caching, AI integration, specialized behaviors
   - Part 3 (effect-docs-notes-part3.md): Advanced error management, Micro, Platform, Testing, Traits
   - Part 4 (this file): Getting Started details, Scheduling, Schema validation, Sink/Stream processing

   Consider reorganizing into thematic files rather than numbered parts.
-->

## Remaining Getting Started

### 1. Introduction

**Purpose**: Effect is a TypeScript library for creating complex synchronous and asynchronous programs with a focus on developer productivity and code quality.

**Core Philosophy**:

- Provide powerful, composable building blocks for software development
- Make complex programming tasks more manageable and predictable
- Leverage TypeScript's type system for better code safety

**Key Features**:

1. **Concurrency**: Fiber-based model for scalable, low-latency applications
2. **Composability**: Enables building maintainable and flexible software
3. **Resource Safety**: Manages resource acquisition and release automatically
4. **Type Safety**: Full TypeScript integration with strong typing
5. **Error Handling**: Structured, explicit error management
6. **Asynchronicity**: Consistent API across sync and async operations
7. **Observability**: Built-in tracing capabilities for debugging

**When to Use Effect**:

- Building complex applications requiring robust concurrency
- Projects needing advanced error handling mechanisms
- Developing type-safe, maintainable TypeScript applications
- When you need predictable resource management

**Community**: Active Discord community for support and collaboration.

---

### 2. Installation

**Requirements**:

- TypeScript 5.4 or newer
- Supports Node.js, Deno, and Bun

**Installation Methods**:

#### Automatic Installation (Recommended)

```bash
npx create-effect-app@latest
```

- Supports npm, pnpm, Yarn, Bun, and Deno
- Interactive CLI with guided setup
- Handles all configurations automatically

#### Manual Installation - Node.js

```bash
mkdir my-effect-app
cd my-effect-app
npm init -y
npm install typescript @types/node --save-dev
npm install effect
npx tsc --init
```

Ensure `tsconfig.json` has `"strict": true`.

**Minimal Example**:

```typescript
import { Effect, Console } from "effect";

const program = Console.log("Hello, World!");
Effect.runSync(program);
```

#### Manual Installation - Deno

```bash
deno add npm:effect
```

```typescript
// main.ts
import { Effect, Console } from "effect";
const program = Console.log("Hello, World!");
Effect.runSync(program);
```

Run: `deno run main.ts`

#### Manual Installation - Bun

```bash
bun init
bun add effect
```

Run: `bun index.ts`

#### Vite + React Setup

```bash
npm create vite@latest my-react-effect-app -- --template react-ts
cd my-react-effect-app
npm install
npm install effect
```

**Key Recommendations**:

- Always use TypeScript's strict mode
- Verify installation with a simple "Hello, World!" program
- Choose installation method based on your platform

---

### 3. Importing Effect

**Core Import Pattern**:

```typescript
import { Effect } from "effect";
```

**Alternative Import Patterns**:

```typescript
// Namespace import for specific modules
import * as Effect from "effect/Effect";
import * as Console from "effect/Console";
import * as Data from "effect/Data";
```

**Design Philosophy**:

- **Tree Shakeability**: Only bundle what you use
- **Code Extendibility**: Modular design for easy extension
- **Function-Based Approach**: Prefer functions over methods

**Import Best Practices**:

```typescript
// ✅ Good - Named imports
import { Effect, Console, pipe } from "effect";

// ✅ Good - Specific module imports
import * as Effect from "effect/Effect";
import * as Array from "effect/Array";

// ❌ Avoid - Full namespace import (hurts tree-shaking)
import * as EffectAll from "effect";
```

**Getting Started Approach**:

1. Start with core Effect functions
2. Import only what you need for better bundle optimization
3. Gradually explore specialized modules as needed
4. Learn the `Effect` type as the foundational concept

**Essential Modules for Beginners**:

- `Effect` - Core effect operations
- `Console` - Logging and output
- `pipe` - Function composition
- `Data` - Immutable data structures

---

### 4. Creating Effects

**Core Concept**: Effects are units of computation that encapsulate side effects, providing structured handling of success, failure, and side effects.

**Key Creation Methods**:

#### 1. `Effect.succeed`

Creates an effect that always succeeds:

```typescript
const successEffect = Effect.succeed(42);
// Type: Effect<number, never, never>
```

#### 2. `Effect.fail`

Creates an effect representing a recoverable error:

```typescript
const errorEffect = Effect.fail(new Error("Something went wrong"));
// Type: Effect<never, Error, never>
```

#### 3. `Effect.sync`

For synchronous side-effectful computations (must not throw):

```typescript
const syncEffect = Effect.sync(() => {
	console.log("This is a side effect");
	return "result";
});
```

#### 4. `Effect.try`

For synchronous computations that might fail:

```typescript
const tryEffect = Effect.try({
	try: () => JSON.parse(jsonString),
	catch: (error) => new Error(`Parse failed: ${error}`),
});
```

#### 5. `Effect.promise`

For asynchronous computations guaranteed to succeed:

```typescript
const promiseEffect = Effect.promise(() => fetch("/api/data").then((res) => res.json()));
```

#### 6. `Effect.tryPromise`

For asynchronous operations that might fail:

```typescript
const tryPromiseEffect = Effect.tryPromise({
	try: () => fetch("/api/data"),
	catch: (error) => new Error(`Network error: ${error}`),
});
```

#### 7. `Effect.async`

For callback-based asynchronous functions:

```typescript
const asyncEffect = Effect.async<string, Error>((resume) => {
	const timer = setTimeout(() => {
		resume(Effect.succeed("Timer completed"));
	}, 1000);

	// Cleanup function
	return Effect.sync(() => clearTimeout(timer));
});
```

**Practical Example**:

```typescript
const divide = (a: number, b: number): Effect.Effect<number, Error> =>
	b === 0 ? Effect.fail(new Error("Cannot divide by zero")) : Effect.succeed(a / b);

const program = pipe(
	divide(10, 2),
	Effect.map((result) => `Result: ${result}`),
	Effect.catchAll((error) => Effect.succeed(`Error: ${error.message}`))
);
```

**Best Practices**:

- Use appropriate constructor based on operation characteristics
- Handle potential errors explicitly through the type system
- Leverage deferred execution for better resource management
- Compose effects for complex workflows

---

### 5. Building Pipelines

**Purpose**: Pipelines enable composing and sequencing operations in a readable, modular way.

**Core Concepts**:

- Effects are immutable computational workflows
- Pipelines improve code organization and reusability
- Operations are chained sequentially or conditionally

**Key Pipeline Operations**:

#### 1. `pipe`

Composes functions sequentially:

```typescript
import { pipe } from "effect";

const result = pipe(
	5,
	(x) => x + 1, // 6
	(x) => x * 2, // 12
	(x) => x - 10 // 2
);
```

#### 2. `Effect.map`

Transforms the value inside an effect:

```typescript
const mappedEffect = pipe(
	Effect.succeed(5),
	Effect.map((x) => x * 2),
	Effect.map((x) => `Result: ${x}`)
);
```

#### 3. `Effect.flatMap`

Chains effects that depend on previous results:

```typescript
const fetchUser = (id: number) => Effect.succeed({ id, name: "John" });
const fetchProfile = (user: { id: number }) =>
	Effect.succeed({ userId: user.id, bio: "Developer" });

const program = pipe(
	fetchUser(1),
	Effect.flatMap((user) => fetchProfile(user)),
	Effect.map((profile) => `Bio: ${profile.bio}`)
);
```

#### 4. `Effect.andThen`

Chains two actions in sequence:

```typescript
const program = pipe(
	Effect.succeed("first"),
	Effect.andThen(() => Effect.succeed("second")),
	Effect.andThen("constant value"),
	Effect.andThen(Promise.resolve("from promise"))
);
```

#### 5. `Effect.as`

Replaces the value inside an effect:

```typescript
const program = pipe(Effect.succeed(42), Effect.as("replaced value"));
```

**Complex Pipeline Example**:

```typescript
const processTransaction = (amount: number) =>
	pipe(
		Effect.succeed(amount),
		Effect.map((amt) => amt + 2.5), // Add service charge
		Effect.flatMap((amt) =>
			amt > 100
				? Effect.succeed(amt * 0.9) // 10% discount
				: Effect.succeed(amt)
		),
		Effect.map((finalAmt) => ({
			amount: finalAmt,
			processed: new Date(),
		}))
	);
```

**Best Practices**:

- Ensure all effects contribute meaningfully to the computation
- Use pipeline operators for clear, readable workflows
- Leverage immutability for predictable transformations
- Break complex pipelines into smaller, named functions

---

### 6. Control Flow Operators

**Purpose**: Enable conditional branching, iteration, and complex workflow control in Effect programs.

**Conditional Operators**:

#### 1. `Effect.if`

Executes one of two effects based on a predicate:

```typescript
const conditionalEffect = Effect.if(Math.random() > 0.5, {
	onTrue: () => Effect.succeed("heads"),
	onFalse: () => Effect.succeed("tails"),
});
```

#### 2. `Effect.when`

Conditionally executes an effect:

```typescript
const logWhenDebug = (message: string) =>
	Effect.when(Console.log(`Debug: ${message}`), {
		predicate: () => process.env.DEBUG === "true",
	});
```

#### 3. `Effect.whenEffect`

Uses another effect's result as condition:

```typescript
const conditionalSave = (data: unknown) =>
	Effect.whenEffect(saveData(data), {
		predicate: () => checkPermissions(),
	});
```

#### 4. `Effect.unless` / `Effect.unlessEffect`

Opposite of `when` operators:

```typescript
const skipInProduction = (debugAction: Effect.Effect<void>) =>
	Effect.unless(debugAction, {
		predicate: () => process.env.NODE_ENV === "production",
	});
```

**Combination Operators**:

#### 1. `Effect.zip`

Combines two effects sequentially:

```typescript
const combined = Effect.zip(Effect.succeed("hello"), Effect.succeed(42));
// Result: ["hello", 42]
```

#### 2. `Effect.zipWith`

Combines effects with a custom function:

```typescript
const result = Effect.zipWith(Effect.succeed(10), Effect.succeed(5), (a, b) => a + b);
// Result: 15
```

**Iteration Operators**:

#### 1. `Effect.loop`

Repeatedly updates state until a condition is false:

```typescript
const countdown = Effect.loop(
	10, // initial state
	{
		while: (n) => n > 0,
		body: (n) => pipe(Console.log(`Count: ${n}`), Effect.as(n - 1)),
	}
);
```

**Complex Control Flow Example**:

```typescript
const processItems = (items: string[]) =>
	Effect.loop(
		{ index: 0, processed: [] as string[] },
		{
			while: (state) => state.index < items.length,
			body: (state) =>
				pipe(
					Effect.succeed(items[state.index]),
					Effect.flatMap((item) =>
						Effect.if(item.length > 5, {
							onTrue: () => Effect.succeed(item.toUpperCase()),
							onFalse: () => Effect.succeed(item),
						})
					),
					Effect.map((processedItem) => ({
						index: state.index + 1,
						processed: [...state.processed, processedItem],
					}))
				),
		}
	);
```

**Best Practices**:

- Use conditional operators for explicit control flow
- Combine effects appropriately based on dependency requirements
- Leverage iteration for stateful computations
- Keep control flow logic readable and predictable

---

### 7. Create Effect App

**Purpose**: CLI tool for quickly scaffolding new Effect TypeScript projects with best practices and configurations.

**Key Features**:

- Interactive project setup with guided prompts
- Multiple project templates (basic, CLI, monorepo)
- Optional integrations and tooling
- Support for all major package managers

**Usage Methods**:

#### Interactive Mode (Recommended)

```bash
npx create-effect-app@latest
```

Follow the interactive prompts to:

- Choose project name
- Select template type
- Configure optional integrations
- Set up tooling preferences

#### Non-Interactive Mode

```bash
npx create-effect-app@latest my-app --template basic --eslint --changesets
```

**Available Templates**:

1. **Basic**: Simple Effect application structure
2. **CLI**: Command-line application template
3. **Monorepo**: Multi-package workspace setup

**Optional Integrations**:

- **Changesets**: Version and changelog management
- **Nix Flake**: Reproducible development environments
- **ESLint**: Code linting and formatting
- **GitHub Workflows**: CI/CD automation

**Supported Package Managers**:

- npm
- pnpm
- Yarn
- Bun
- Deno

**Project Structure** (Basic Template):

```
my-effect-app/
├── src/
│   ├── index.ts          # Main application entry
│   └── lib/              # Application modules
├── tests/                # Test files
├── package.json
├── tsconfig.json
├── .gitignore
└── README.md
```

**Getting Started After Creation**:

```bash
cd my-effect-app
npm install          # Install dependencies
npm run dev          # Start development
npm run build        # Build for production
npm test             # Run tests
```

**Configuration Options**:

- TypeScript configuration with strict mode enabled
- Effect-optimized build settings
- Development scripts and tooling
- Testing setup with Effect-compatible patterns

**Best Practices**:

- Use interactive mode for first-time setup
- Choose template based on your project type
- Enable ESLint for code quality
- Consider Changesets for library projects
- Review generated structure before customizing

**Example Usage**:

```bash
# Interactive setup
npx create-effect-app@latest

# Quick CLI app with linting
npx create-effect-app@latest my-cli --template cli --eslint

# Full-featured monorepo
npx create-effect-app@latest my-workspace --template monorepo --changesets --github-workflows
```

The tool provides a seamless onboarding experience, reducing initial setup complexity and ensuring projects follow Effect best practices from the start.

---

## Summary

These Getting Started topics provide the foundation for working with Effect:

1. **Introduction** - Understanding Effect's philosophy and use cases
2. **Installation** - Setting up Effect across different platforms
3. **Importing Effect** - Best practices for module imports and tree-shaking
4. **Creating Effects** - Core methods for handling success, failure, and side effects
5. **Building Pipelines** - Composing and sequencing operations effectively
6. **Control Flow** - Conditional branching and iteration patterns
7. **Create Effect App** - Scaffolding new projects with optimal configurations

Each topic builds upon the previous ones, creating a comprehensive understanding of Effect's core concepts and practical application patterns.

---

## Scheduling

### 1. Introduction

**Purpose**: Effect scheduling enables defining recurring effectful operations with precise control over timing, repetition, and failure handling.

**Core Concepts**:

- Scheduling allows creation of recurring, stateful events
- Uses `Schedule<Out, In, Requirements>` type to describe execution patterns
- Schedules are immutable values that determine when and how effects are executed
- Provides composable building blocks for complex timing requirements

**Schedule Structure**:

- **Output Type**: Tracks what the schedule produces (e.g., execution count)
- **Input Type**: Consumes input values from effect executions
- **Requirements**: Additional service dependencies needed
- **Intervals**: Define potential execution windows and timing

**Key Characteristics**:

- Schedules consume input values and produce output values
- Define intervals for potential effect recurrence
- Highly composable through operators like `Schedule.union` and `Schedule.intersect`
- Support both retry (failure handling) and repetition (success handling) scenarios

**Two Primary Use Cases**:

1. **Retrying**: Handling failures by re-executing an effect
2. **Repetition**: Executing an effect multiple times to achieve a specific outcome

**Unique Attributes**:

- Intervals determine potential execution windows
- Can combine simple schedules into complex recurrence patterns
- Supports flexible scheduling strategies
- Provides type-safe composition of timing logic

**Best Practices**:

- Choose appropriate schedule type based on timing requirements
- Consider execution duration when selecting interval schedules
- Use schedules for predictable, controlled effect repetition
- Leverage composition for complex scheduling needs

---

### 2. Built-In Schedules

**Purpose**: Effect provides pre-built scheduling patterns for common use cases, eliminating the need to implement timing logic from scratch.

**Scheduling Categories**:

#### Infinite and Fixed Repeats

```typescript
// Repeats indefinitely
const foreverSchedule = Schedule.forever;

// Runs only a single time
const onceSchedule = Schedule.once;

// Repeats a specified number of times
const limitedSchedule = Schedule.recurs(5);
```

#### Interval-Based Schedules

```typescript
// Delays each repetition from the end of previous execution
const spacedSchedule = Schedule.spaced("200 millis");

// Ensures repetitions at regular intervals, regardless of execution time
const fixedSchedule = Schedule.fixed("1 second");
```

**Key Schedule Behaviors**:

#### `Schedule.spaced`

- Maintains consistent delay between repetition endpoints
- Waits for specified duration after each execution completes
- Useful when execution time varies and you want consistent gaps

```typescript
const spacedExample = pipe(longRunningTask, Effect.repeat(Schedule.spaced("5 seconds")));
// If task takes 2 seconds, next execution starts after 5 more seconds
```

#### `Schedule.fixed`

- Runs at precise intervals, not accumulating missed executions
- Maintains regular timing regardless of execution duration
- Ideal for time-critical operations

```typescript
const fixedExample = pipe(quickTask, Effect.repeat(Schedule.fixed("10 seconds")));
// Executes every 10 seconds on the clock
```

**Common Use Cases**:

- **Periodic background tasks**: Use `fixed` for regular maintenance
- **Retry mechanisms**: Use `recurs` with exponential backoff
- **Controlled repeated operations**: Use `spaced` for rate-limited operations
- **Implementing polling strategies**: Combine different schedules

**Schedule Output Tracking**:

```typescript
// Schedules can produce outputs tracking execution metadata
const countingSchedule = pipe(
	Schedule.recurs(3),
	Schedule.map((count) => `Execution #${count + 1}`)
);
```

**Composition Examples**:

```typescript
// Combine schedules for complex patterns
const hybridSchedule = pipe(
	Schedule.exponential("100 millis"),
	Schedule.union(Schedule.spaced("5 seconds")),
	Schedule.compose(Schedule.recurs(10))
);
```

**Best Practices**:

- Choose schedule type based on specific timing requirements
- Use `spaced` when you need consistent gaps between operations
- Use `fixed` when you need precise timing intervals
- Combine basic schedules for sophisticated timing patterns
- Consider system load when selecting intervals

---

### 3. Repetition

**Purpose**: Execute effects multiple times based on specific policies, providing fine-grained control over repeated executions.

**Core Repetition Concepts**:

- Allows executing effects multiple times with structured control
- Provides handling for both successful and failed effect repetitions
- Supports dynamic repetition based on runtime conditions
- Integrates seamlessly with Effect's error handling

**Key Repetition Methods**:

#### 1. `Effect.repeat()`

Repeats an effect according to a schedule:

```typescript
const repeatExample = pipe(Effect.succeed("Hello"), Effect.repeat(Schedule.recurs(2)));
// Executes initial action plus 2 additional repetitions (3 total)
// Stops on first failure
```

#### 2. `Effect.repeatN()`

Repeats effect a fixed number of times:

```typescript
const repeatNExample = pipe(Console.log("Processing..."), Effect.repeatN(4));
// Executes 5 times total (initial + 4 repetitions)
// Stops on failure
```

#### 3. `Effect.repeatOrElse()`

Repeats effect with custom failure handling:

```typescript
const repeatWithFallback = pipe(
	riskyOperation,
	Effect.repeatOrElse(Schedule.recurs(3), (error, _) =>
		Console.log(`Failed after retries: ${error.message}`)
	)
);
```

**Conditional Repetition**:

#### Using `until` condition

```typescript
const repeatUntil = pipe(
	fetchData,
	Effect.repeat(Schedule.recurUntil((data) => data.status === "complete"))
);
```

#### Using `while` condition

```typescript
const repeatWhile = pipe(
	processItem,
	Effect.repeat(Schedule.recurWhile((result) => result.hasMore))
);
```

**Advanced Repetition Patterns**:

#### Repetition with Transformation

```typescript
const repeatWithMap = pipe(
	Effect.succeed(1),
	Effect.repeat(
		pipe(
			Schedule.recurs(5),
			Schedule.map((count) => `Iteration: ${count}`)
		)
	)
);
```

#### Repetition with Delays

```typescript
const delayedRepetition = pipe(
	backgroundTask,
	Effect.repeat(pipe(Schedule.spaced("2 seconds"), Schedule.intersect(Schedule.recurs(10))))
);
```

**Error Handling in Repetition**:

```typescript
const resilientRepetition = pipe(
	unreliableTask,
	Effect.retry(Schedule.exponential("100 millis", 2.0)),
	Effect.repeat(Schedule.spaced("30 seconds"))
);
// First retry failures, then repeat successes
```

**Practical Examples**:

#### Health Check Loop

```typescript
const healthCheck = pipe(
	checkServiceHealth,
	Effect.repeat(Schedule.fixed("30 seconds")),
	Effect.forever
);
```

#### Batch Processing

```typescript
const processBatch = (items: Item[]) =>
	pipe(
		processNextBatch(items),
		Effect.repeat(Schedule.recurWhile((result) => result.remainingItems.length > 0))
	);
```

**Best Practices**:

- Choose appropriate schedule based on specific requirements
- Handle potential failures explicitly through the type system
- Use conditional repetition for complex logic
- Consider performance and resource implications
- Combine with retry mechanisms for resilient operations
- Monitor repetition behavior in production environments

---

### 4. Schedule Combinators

**Purpose**: Combine and customize schedules to create sophisticated timing patterns through composition.

**Core Composition Modes**:

#### 1. Union

Combines schedules, recurring if either wants to continue (uses shorter delay):

```typescript
const unionExample = pipe(
	Schedule.exponential("100 millis"),
	Schedule.union(Schedule.spaced("5 seconds"))
);
// Recurrs when either schedule wants to continue
// Uses the shorter of the two delays
```

#### 2. Intersection

Combines schedules, recurring only if both want to continue (uses longer delay):

```typescript
const intersectionExample = pipe(
	Schedule.recurs(10),
	Schedule.intersect(Schedule.spaced("1 second"))
);
// Only continues if both schedules agree
// Uses the longer delay for safety
```

#### 3. Sequencing

Runs schedules sequentially - first completes, then switches to second:

```typescript
const sequentialExample = pipe(
	Schedule.exponential("100 millis", 2.0).pipe(Schedule.recurs(3)),
	Schedule.andThen(Schedule.spaced("10 seconds"))
);
// First: exponential backoff for 3 attempts
// Then: switch to fixed spacing
```

**Advanced Combinators**:

#### Adding Randomness and Jitter

```typescript
const jitteredSchedule = pipe(
	Schedule.exponential("1 second"),
	Schedule.jittered(0.1, 0.3) // 10-30% randomness
);
// Prevents synchronized retries that could overwhelm systems
// Recommended range: 0.0 to 1.0 randomness
```

#### Filtering Schedules

```typescript
// Filter based on input
const inputFilteredSchedule = pipe(
	Schedule.spaced("1 second"),
	Schedule.whileInput((input: string) => input !== "stop")
);

// Filter based on output
const outputFilteredSchedule = pipe(
	Schedule.recurs(10),
	Schedule.whileOutput((count: number) => count < 5)
);
```

**Complex Composition Examples**:

#### Sophisticated Retry Strategy

```typescript
const advancedRetry = pipe(
	// Start with exponential backoff
	Schedule.exponential("100 millis", 2.0),
	// Add jitter to prevent thundering herd
	Schedule.jittered(0.1, 0.3),
	// Limit total attempts
	Schedule.intersect(Schedule.recurs(5)),
	// Cap maximum delay
	Schedule.intersect(Schedule.spaced("30 seconds"))
);
```

#### Multi-Phase Scheduling

```typescript
const multiPhaseSchedule = pipe(
	// Phase 1: Quick retries
	pipe(Schedule.exponential("50 millis", 1.5), Schedule.intersect(Schedule.recurs(3))),
	// Phase 2: Slower, steady retries
	Schedule.andThen(pipe(Schedule.spaced("5 seconds"), Schedule.intersect(Schedule.recurs(10)))),
	// Phase 3: Very slow retries
	Schedule.andThen(Schedule.spaced("1 minute"))
);
```

**Filtering and Conditional Logic**:

#### Environment-Based Scheduling

```typescript
const environmentAwareSchedule = pipe(
	Schedule.spaced("1 second"),
	Schedule.whileOutput((_) => process.env.NODE_ENV !== "test")
);
```

#### Dynamic Schedule Adjustment

```typescript
const adaptiveSchedule = pipe(
	Schedule.exponential("100 millis"),
	Schedule.whileInput((error: Error) => !error.message.includes("permanent"))
);
```

**Practical Use Cases**:

- **API retry mechanisms**: Exponential backoff with jitter and limits
- **Periodic background tasks**: Fixed intervals with conditional execution
- **Resilient distributed system communication**: Multi-phase retry strategies
- **Controlled error recovery strategies**: Adaptive scheduling based on error types

**Best Practices**:

- Use jitter to prevent system overload from synchronized operations
- Combine schedules for complex retry/repeat logic with multiple phases
- Apply filters to control schedule behavior based on runtime conditions
- Choose composition method based on specific requirements (union vs intersection)
- Test scheduling behavior under various load conditions
- Monitor and adjust schedules based on real-world performance

---

### 5. Examples

**Purpose**: Demonstrate practical Effect scheduling patterns for real-world applications.

#### 1. Timeout and Retry Mechanisms

**API Call with Retry**:

```typescript
import { Effect, Schedule, pipe } from "effect";

class NetworkError extends Error {
	constructor(message: string) {
		super(message);
		this.name = "NetworkError";
	}
}

const fetchWithRetry = (url: string) =>
	pipe(
		Effect.tryPromise({
			try: () => fetch(url),
			catch: (error) => new NetworkError(`Failed to fetch: ${error}`),
		}),
		Effect.timeout("5 seconds"), // Set timeout limit
		Effect.retry(
			pipe(
				Schedule.exponential("100 millis", 2.0),
				Schedule.intersect(Schedule.recurs(3)),
				Schedule.jittered(0.1, 0.2) // Add 10-20% jitter
			)
		)
	);
```

**Retry with Dynamic Delays**:

```typescript
const retryWithServerDelay = (operation: Effect.Effect<Response, Error>) => {
	const dynamicSchedule = Schedule.recurWhile((error: Error) => {
		// Check if server provided retry-after header
		if (error.message.includes("rate-limited")) {
			const retryAfter = extractRetryAfter(error.message);
			return retryAfter < 60; // Only retry if less than 60 seconds
		}
		return true;
	});

	return pipe(operation, Effect.retry(dynamicSchedule));
};
```

#### 2. Specific Retry Strategies

**Conditional Retry Based on Error Type**:

```typescript
class AuthenticationError extends Error {
	readonly _tag = "AuthenticationError";
}

class ServerError extends Error {
	readonly _tag = "ServerError";
}

const conditionalRetry = (apiCall: Effect.Effect<Data, AuthenticationError | ServerError>) =>
	pipe(
		apiCall,
		Effect.retry(
			Schedule.recurWhileEquals(
				(error: AuthenticationError | ServerError) => error._tag === "ServerError" // Only retry server errors
			)
		)
	);
```

**Status Code Based Retry**:

```typescript
const retryOn5xx = (httpCall: Effect.Effect<Response, Error>) =>
	pipe(
		httpCall,
		Effect.retry(
			Schedule.recurWhile((error: Error) => {
				const statusCode = extractStatusCode(error.message);
				return statusCode >= 500 && statusCode < 600;
			})
		)
	);
```

#### 3. Periodic Task Execution

**Background Health Check**:

```typescript
const healthCheck = pipe(
	Effect.tryPromise({
		try: () => fetch("/health"),
		catch: (error) => new Error(`Health check failed: ${error}`),
	}),
	Effect.flatMap((response) =>
		response.ok ? Effect.succeed("healthy") : Effect.fail(new Error("Service unhealthy"))
	),
	Effect.repeat(Schedule.fixed("30 seconds"))
);
```

**Data Synchronization**:

```typescript
const syncData = pipe(
	fetchRemoteData,
	Effect.flatMap((data) => updateLocalCache(data)),
	Effect.repeat(
		pipe(
			Schedule.spaced("5 minutes"),
			Schedule.intersect(Schedule.recurs(100)) // Limit total syncs
		)
	)
);
```

#### 4. Concurrent Task Management

**Race Between Task and Timeout**:

```typescript
const taskWithTimeout = <A, E>(task: Effect.Effect<A, E>, timeoutDuration: string) =>
	pipe(
		task,
		Effect.race(
			pipe(
				Effect.sleep(timeoutDuration),
				Effect.flatMap(() => Effect.fail(new Error("Task timed out")))
			)
		)
	);
```

**Periodic Task Until Completion**:

```typescript
const pollUntilComplete = (checkStatus: Effect.Effect<"pending" | "complete", Error>) =>
	pipe(
		checkStatus,
		Effect.repeat(Schedule.recurUntilEffect((status) => Effect.succeed(status === "complete")))
	);
```

#### 5. Resource Management with Scheduling

**Connection Pool Cleanup**:

```typescript
const cleanupConnections = pipe(
	removeStaleConnections,
	Effect.repeat(
		pipe(
			Schedule.spaced("10 minutes"),
			Schedule.whileOutput(() => isServiceRunning())
		)
	)
);
```

**Batch Processing with Backpressure**:

```typescript
const processBatches = (items: Item[]) => {
	const processNextBatch = Effect.succeed(items.splice(0, 10));

	return pipe(
		processNextBatch,
		Effect.flatMap((batch) =>
			batch.length > 0
				? pipe(
						processBatch(batch),
						Effect.andThen(Effect.sleep("500 millis")) // Throttle processing
					)
				: Effect.unit
		),
		Effect.repeat(Schedule.recurWhile(() => items.length > 0))
	);
};
```

**Key Techniques Demonstrated**:

- Error handling with custom error classes
- Dynamic delay calculations based on server responses
- Concurrent task management with timeouts
- Flexible scheduling policies for different scenarios
- Resource cleanup and maintenance patterns

**Best Practices from Examples**:

- Use specific error types for targeted retry logic
- Implement jitter to prevent thundering herd problems
- Set reasonable timeout limits for network operations
- Combine scheduling with resource management
- Monitor and log scheduling behavior for debugging

---

### 6. Cron

**Purpose**: Define schedules using UNIX cron-like expressions for time-based recurring operations.

**Core Capabilities**:

#### 1. Creating Cron Schedules

Define schedules using individual time components:

```typescript
import { Cron } from "effect";

// Every minute
const everyMinute = Cron.make({
	minute: Cron.wildcard,
});

// Every hour at 30 minutes past
const halfPastHour = Cron.make({
	minute: [30],
	hour: Cron.wildcard,
});

// Daily at 9:30 AM
const dailyMorning = Cron.make({
	minute: [30],
	hour: [9],
	day: Cron.wildcard,
});

// Weekly on Monday at 2:00 PM
const weeklyMeeting = Cron.make({
	minute: [0],
	hour: [14],
	weekday: [1], // Monday
});
```

#### 2. Parsing Cron Expressions

```typescript
// Safe parsing (returns Either)
const safeCron = Cron.parse("0 9 * * 1"); // Monday 9 AM
if (Either.isRight(safeCron)) {
	console.log("Valid cron expression");
}

// Unsafe parsing (throws on invalid input)
const unsafeCron = Cron.unsafeParse("0 */2 * * *"); // Every 2 hours
```

**Cron Expression Format**:

```
* * * * * *
│ │ │ │ │ │
│ │ │ │ │ └─── day of week (0-7, Sunday=0 or 7)
│ │ │ │ └───── month (1-12)
│ │ │ └─────── day of month (1-31)
│ │ └───────── hour (0-23)
│ └─────────── minute (0-59)
└───────────── second (0-59) [optional]
```

#### 3. Date Matching and Iteration

**Check if Date Matches Schedule**:

```typescript
const cronSchedule = Cron.unsafeParse("0 9 * * 1-5"); // Weekdays at 9 AM

const isWorkingHour = (date: Date) => Cron.match(cronSchedule, date);

// Check current time
if (isWorkingHour(new Date())) {
	console.log("It's working hours!");
}
```

**Find Next Matching Date**:

```typescript
const backupSchedule = Cron.unsafeParse("0 2 * * *"); // Daily at 2 AM

const nextBackupTime = Cron.next(backupSchedule, new Date());
console.log(`Next backup: ${nextBackupTime}`);
```

**Generate Sequence of Future Dates**:

```typescript
const maintenanceSchedule = Cron.unsafeParse("0 3 1 * *"); // First of month at 3 AM

const nextMaintenanceDates = Array.from(
	Cron.sequence(maintenanceSchedule, new Date()),
	(date, index) => (index < 5 ? date : null) // Get next 5 dates
).filter(Boolean);
```

#### 4. Integration with Effect Schedules

**Convert Cron to Effect Schedule**:

```typescript
const cronToSchedule = (cronExpression: string) => Schedule.cron(Cron.unsafeParse(cronExpression));

// Use in Effect repetition
const dailyReport = pipe(
	generateReport,
	Effect.repeat(cronToSchedule("0 8 * * *")) // Daily at 8 AM
);
```

**Complex Cron-Based Operations**:

```typescript
const weeklyCleanup = pipe(
	cleanupOldLogs,
	Effect.andThen(optimizeDatabase),
	Effect.repeat(
		Schedule.cron(
			Cron.unsafeParse("0 1 * * 0") // Sunday at 1 AM
		)
	)
);
```

#### 5. Time Zone Support

**Time Zone Aware Scheduling**:

```typescript
// Note: Cron expressions are typically interpreted in system timezone
// For explicit timezone handling, combine with date libraries

const utcSchedule = Cron.make({
	minute: [0],
	hour: [12], // 12 PM UTC
	day: Cron.wildcard,
});

// Convert to local timezone for display
const localTime = (utcDate: Date) =>
	new Intl.DateTimeFormat("en-US", {
		timeZone: "America/New_York",
		hour: "2-digit",
		minute: "2-digit",
	}).format(utcDate);
```

#### 6. Practical Examples

**Business Hours Operation**:

```typescript
const businessHours = Cron.unsafeParse("0 9-17 * * 1-5"); // 9 AM to 5 PM, weekdays

const businessTask = pipe(
	processBusinessData,
	Effect.repeat(Schedule.cron(businessHours)),
	Effect.ensuring(Console.log("Business hours task completed"))
);
```

**Monthly Report Generation**:

```typescript
const monthlyReport = pipe(
	generateMonthlyReport,
	Effect.flatMap((report) => sendReportEmail(report)),
	Effect.repeat(
		Schedule.cron(Cron.unsafeParse("0 8 1 * *")) // First day of month at 8 AM
	)
);
```

**Flexible Maintenance Windows**:

```typescript
const maintenanceWindows = [
	"0 2 * * 0", // Sunday 2 AM
	"0 2 * * 3", // Wednesday 2 AM
];

const maintenance = pipe(
	performMaintenance,
	Effect.repeat(
		Schedule.union(...maintenanceWindows.map((cron) => Schedule.cron(Cron.unsafeParse(cron))))
	)
);
```

**Key Strengths**:

- **Flexible scheduling**: Express complex time patterns concisely
- **Time zone awareness**: Handle different timezone requirements
- **Robust error handling**: Safe parsing with Either types
- **Seamless integration**: Works naturally with Effect's ecosystem
- **Industry standard**: Familiar cron syntax for developers

**Best Practices**:

- Use safe parsing (`Cron.parse`) in production code
- Test cron expressions with known dates to verify behavior
- Consider timezone implications for global applications
- Combine with other scheduling patterns for complex requirements
- Monitor cron-based tasks for proper execution timing
- Document cron expressions with human-readable comments

---

## Summary

The Scheduling system in Effect provides comprehensive tools for managing recurring operations:

1. **Introduction** - Core concepts of schedules as immutable, composable timing patterns
2. **Built-In Schedules** - Pre-built patterns for common use cases (forever, recurs, spaced, fixed)
3. **Repetition** - Executing effects multiple times with structured control and error handling
4. **Schedule Combinators** - Combining schedules through union, intersection, and sequencing
5. **Examples** - Practical patterns for API retries, periodic tasks, and resource management
6. **Cron** - UNIX cron-style scheduling for time-based recurring operations

Each scheduling component integrates seamlessly with Effect's type system, providing predictable, composable, and robust timing control for complex applications.

---

## Remaining Schema

### 1. Advanced Usage

**Purpose**: Leverage advanced schema patterns including recursive types, branded types, and schema extensions for complex data modeling.

**Core Advanced Concepts**:

#### 1. Branded Types

Solve structural typing issues by adding unique identifiers to types:

```typescript
type UserId = string & Brand.Brand<"UserId">;
const UserId = Schema.String.pipe(Schema.brand("UserId"));

type ProductId = string & Brand.Brand<"ProductId">;
const ProductId = Schema.String.pipe(Schema.brand("ProductId"));

// Prevents accidental mixing of semantically different string types
const assignProduct = (userId: UserId, productId: ProductId) => {
	// TypeScript ensures correct types are passed
};
```

**Using `Schema.fromBrand`**:

```typescript
const UserId = Schema.fromBrand(
	Brand.refined<string>((s) => s.length > 0),
	(errors) => `Invalid UserId: ${errors.join(", ")}`
);
```

#### 2. Property Signatures

Allow detailed transformations between input and output fields:

```typescript
const Person = Schema.Struct({
	name: Schema.String,
	age: Schema.propertySignature(Schema.NumberFromString).annotations({
		title: "Age",
		description: "Person's age in years",
	}),
});

// Advanced property signature with key mapping
const ApiResponse = Schema.Struct({
	user_id: Schema.propertySignature(Schema.String).pipe(
		Schema.fromKey("userId") // Maps input key to different output key
	),
});
```

#### 3. Optional Fields

Handle missing or undefined values gracefully:

```typescript
const Product = Schema.Struct({
	name: Schema.String,
	quantity: Schema.optional(Schema.NumberFromString), // Can be missing or undefined
	tags: Schema.optionalWith(Schema.Array(Schema.String), {
		default: () => [], // Provides default value when missing
		nullable: true, // Also treats null as None
	}),
});
```

#### 4. Recursive Schemas

Define self-referential or mutually recursive types:

```typescript
interface Category {
	id: string;
	name: string;
	parent?: Category;
	children: Category[];
}

const Category: Schema.Schema<Category> = Schema.Struct({
	id: Schema.String,
	name: Schema.String,
	parent: Schema.optional(Schema.suspend(() => Category)),
	children: Schema.Array(Schema.suspend(() => Category)),
});
```

#### 5. Type Constructors

Define schemas for generic types:

```typescript
const ReadonlySetFromArray = <A>(item: Schema.Schema<A>) =>
	Schema.declare(
		[item],
		{
			decode: (items: A[]) => new Set(items),
			encode: (set: ReadonlySet<A>) => Array.from(set),
		},
		{
			title: "ReadonlySetFromArray",
			description: "Converts array to ReadonlySet and vice versa",
		}
	);

// Usage
const StringSet = ReadonlySetFromArray(Schema.String);
```

**Best Practices**:

- Use branded types to prevent semantic errors between similar base types
- Leverage property signatures for precise field transformations
- Apply recursive schemas for tree-like data structures
- Implement type constructors for reusable generic patterns

---

### 2. Schema Annotations

**Purpose**: Enhance schemas with metadata and customize behavior through flexible annotation system.

**Core Annotation Features**:

- Annotations are attached via `annotations: Record<string | symbol, unknown>`
- Can be managed using `annotations` method or `Schema.annotations` API
- Support both built-in and custom annotations

#### Built-in Annotations

```typescript
const UserSchema = Schema.Struct({
	id: Schema.String.annotations({
		identifier: "UserId",
		title: "User Identifier",
		description: "Unique identifier for the user",
		examples: ["user_123", "usr_456"],
	}),
	email: Schema.String.annotations({
		title: "Email Address",
		message: "Please provide a valid email address",
	}),
	age: Schema.Number.annotations({
		title: "Age",
		default: 18,
		description: "User's age in years",
	}),
});
```

#### Custom Annotations

```typescript
const DeprecatedId = Symbol.for("custom/deprecated");

declare module "effect/Schema" {
	namespace Annotations {
		interface GenericSchema<A> {
			[DeprecatedId]?: boolean;
		}
	}
}

const LegacyUserId = Schema.String.annotations({
	[DeprecatedId]: true,
	message: "This field is deprecated, use 'id' instead",
});
```

#### Annotation Categories

**Validation Annotations**:

```typescript
const Password = Schema.String.annotations({
	message: "Password must be at least 8 characters",
	title: "Password",
	description: "User authentication password",
});
```

**Documentation Annotations**:

```typescript
const ApiKey = Schema.String.annotations({
	identifier: "ApiKey",
	title: "API Key",
	description: "Authentication key for API access",
	examples: ["ak_1234567890", "ak_abcdef123456"],
});
```

**Behavior Annotations**:

```typescript
const ConcurrentValidation = Schema.String.annotations({
	concurrency: "unbounded", // Control validation concurrency
	arbitrary: () => (fc) => fc.string({ minLength: 5 }), // Custom test data generation
});
```

#### Dynamic Annotations

```typescript
const createVersionedSchema = (version: string) =>
	Schema.String.annotations({
		identifier: `Field_v${version}`,
		title: `Field (Version ${version})`,
		description: `Schema field for API version ${version}`,
	});
```

**Annotation Best Practices**:

- Use `identifier` for unique schema naming in complex systems
- Add `title` and `description` for better developer experience
- Provide `examples` for API documentation generation
- Implement custom annotations for domain-specific metadata
- Use `message` annotations for user-friendly error messages

---

### 3. Schema to Arbitrary

**Purpose**: Generate random test data that adheres to schema constraints using fast-check integration.

**Core Capabilities**:

- Automatically applies schema constraints during generation
- Integrates with [fast-check](https://github.com/dubzzz/fast-check) library
- Supports custom generation logic through annotations

#### Basic Usage

```typescript
import { Arbitrary } from "effect";

const PersonSchema = Schema.Struct({
	name: Schema.NonEmptyString,
	age: Schema.Number.pipe(Schema.between(0, 120)),
	email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)),
});

const personArbitrary = Arbitrary.make(PersonSchema);

// Generate test data
const testPerson = fc.sample(personArbitrary, 1)[0];
console.log(testPerson); // { name: "Alice", age: 25, email: "alice@example.com" }
```

#### Filter Considerations

Filters are automatically applied but can impact performance:

```typescript
// ✅ Good - Use Schema.pattern for efficient string constraints
const EfficientEmail = Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/));

// ❌ Less efficient - Multiple filters can conflict
const ConflictingSchema = Schema.String.pipe(Schema.filter((s) => s.length > 5))
	.pipe(Schema.filter((s) => s.includes("@")))
	.pipe(Schema.filter((s) => !s.includes(" ")));
```

#### Custom Generation

```typescript
const CustomName = Schema.NonEmptyString.annotations({
	arbitrary: () => (fc) =>
		fc.constantFrom("Alice Johnson", "Bob Smith", "Carol Davis", "David Wilson"),
});

const RealisticUser = Schema.Struct({
	name: CustomName,
	age: Schema.Number.annotations({
		arbitrary: () => (fc) => fc.integer({ min: 18, max: 65 }), // Working age
	}),
	department: Schema.String.annotations({
		arbitrary: () => (fc) => fc.constantFrom("Engineering", "Marketing", "Sales", "HR"),
	}),
});
```

#### Integration with Faker

```typescript
import { faker } from "@faker-js/faker";

const RealisticPersonSchema = Schema.Struct({
	firstName: Schema.String.annotations({
		arbitrary: () => () => faker.person.firstName(),
	}),
	lastName: Schema.String.annotations({
		arbitrary: () => () => faker.person.lastName(),
	}),
	email: Schema.String.annotations({
		arbitrary: () => () => faker.internet.email(),
	}),
	birthDate: Schema.Date.annotations({
		arbitrary: () => () => faker.date.birthdate({ min: 18, max: 80, mode: "age" }),
	}),
});
```

#### Complex Generation Patterns

```typescript
const ProductSchema = Schema.Struct({
	id: Schema.String.annotations({
		arbitrary: () => (fc) => fc.uuid(),
	}),
	name: Schema.String.annotations({
		arbitrary: () => (fc) =>
			fc.string({ minLength: 3, maxLength: 50 }).filter((s) => /^[A-Za-z0-9\s-]+$/.test(s)),
	}),
	price: Schema.Number.annotations({
		arbitrary: () => (fc) =>
			fc
				.float({ min: 0.01, max: 999.99, noDefaultInfinity: true })
				.map((n) => Math.round(n * 100) / 100), // Round to 2 decimal places
	}),
	category: Schema.String.annotations({
		arbitrary: () => (fc) =>
			fc.oneof(
				fc.constant("Electronics"),
				fc.constant("Clothing"),
				fc.constant("Books"),
				fc.constant("Home & Garden")
			),
	}),
});
```

#### Transformation Handling

```typescript
// Filters applied after transformations are considered
const TransformedSchema = Schema.String.pipe(
	Schema.transform(Schema.String, {
		decode: (s) => s.toUpperCase(),
		encode: (s) => s.toLowerCase(),
	})
).pipe(Schema.filter((s) => s.startsWith("TEST")));
```

**Best Practices**:

- Structure schemas with clear transformation and filter stages
- Use `Schema.pattern` instead of filters for string patterns
- Leverage realistic data generators like Faker for better test coverage
- Consider generation performance when using complex filters
- Provide custom arbitrary functions for domain-specific data

---

### 4. Class APIs

**Purpose**: Create schema-based classes that combine data validation with object-oriented patterns.

**Core Class Features**:

- Classes automatically validate input data during construction
- Provide both safe and unsafe construction methods
- Support custom validation and transformation logic
- Integrate seamlessly with Effect's error handling

#### Basic Class Creation

```typescript
class Person extends Schema.Class<Person>("Person")({
	name: Schema.NonEmptyString,
	age: Schema.Number.pipe(Schema.between(0, 120)),
	email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)),
}) {
	get isAdult() {
		return this.age >= 18;
	}

	greet() {
		return `Hello, I'm ${this.name}`;
	}
}

// Safe construction (returns Either)
const personResult = Person.make({
	name: "Alice",
	age: 25,
	email: "alice@example.com",
});

// Unsafe construction (throws on invalid data)
const person = new Person({
	name: "Bob",
	age: 30,
	email: "bob@example.com",
});
```

#### Class with Custom Methods

```typescript
class BankAccount extends Schema.Class<BankAccount>("BankAccount")({
	accountNumber: Schema.String.pipe(Schema.pattern(/^\d{10}$/)),
	balance: Schema.Number.pipe(Schema.greaterThanOrEqualTo(0)),
	currency: Schema.Literal("USD", "EUR", "GBP"),
}) {
	deposit(amount: number): Effect.Effect<BankAccount, Error> {
		if (amount <= 0) {
			return Effect.fail(new Error("Deposit amount must be positive"));
		}

		return Effect.succeed(
			new BankAccount({
				...this,
				balance: this.balance + amount,
			})
		);
	}

	withdraw(amount: number): Effect.Effect<BankAccount, Error> {
		if (amount <= 0) {
			return Effect.fail(new Error("Withdrawal amount must be positive"));
		}

		if (amount > this.balance) {
			return Effect.fail(new Error("Insufficient funds"));
		}

		return Effect.succeed(
			new BankAccount({
				...this,
				balance: this.balance - amount,
			})
		);
	}

	getFormattedBalance(): string {
		return new Intl.NumberFormat("en-US", {
			style: "currency",
			currency: this.currency,
		}).format(this.balance);
	}
}
```

#### Class with Validation Hooks

```typescript
class Product extends Schema.Class<Product>("Product")({
	id: Schema.String.pipe(Schema.uuid()),
	name: Schema.NonEmptyString,
	price: Schema.Number.pipe(Schema.positive()),
	tags: Schema.Array(Schema.String),
}) {
	static override make = (input: { id?: string; name: string; price: number; tags: string[] }) => {
		const productData = {
			id: input.id || crypto.randomUUID(),
			name: input.name.trim(),
			price: Math.round(input.price * 100) / 100, // Round to 2 decimals
			tags: input.tags.map((tag) => tag.toLowerCase().trim()),
		};

		return super.make(productData);
	};

	addTag(tag: string): Product {
		if (this.tags.includes(tag.toLowerCase())) {
			return this;
		}

		return new Product({
			...this,
			tags: [...this.tags, tag.toLowerCase().trim()],
		});
	}

	removeTag(tag: string): Product {
		return new Product({
			...this,
			tags: this.tags.filter((t) => t !== tag.toLowerCase()),
		});
	}

	hasTag(tag: string): boolean {
		return this.tags.includes(tag.toLowerCase());
	}
}
```

#### Abstract Base Classes

```typescript
abstract class Shape extends Schema.Class<Shape>("Shape")({
	color: Schema.String,
	position: Schema.Struct({
		x: Schema.Number,
		y: Schema.Number,
	}),
}) {
	abstract area(): number;
	abstract perimeter(): number;

	move(deltaX: number, deltaY: number): Shape {
		const newPosition = {
			x: this.position.x + deltaX,
			y: this.position.y + deltaY,
		};

		return Object.assign(Object.create(Object.getPrototypeOf(this)), {
			...this,
			position: newPosition,
		});
	}
}

class Circle extends Schema.Class<Circle>("Circle")({
	...Shape.fields,
	radius: Schema.Number.pipe(Schema.positive()),
}) {
	area(): number {
		return Math.PI * this.radius ** 2;
	}

	perimeter(): number {
		return 2 * Math.PI * this.radius;
	}
}

class Rectangle extends Schema.Class<Rectangle>("Rectangle")({
	...Shape.fields,
	width: Schema.Number.pipe(Schema.positive()),
	height: Schema.Number.pipe(Schema.positive()),
}) {
	area(): number {
		return this.width * this.height;
	}

	perimeter(): number {
		return 2 * (this.width + this.height);
	}
}
```

#### Class Serialization

```typescript
class User extends Schema.Class<User>("User")({
	id: Schema.String.pipe(Schema.uuid()),
	name: Schema.NonEmptyString,
	createdAt: Schema.Date,
	metadata: Schema.Record(Schema.String, Schema.Unknown),
}) {
	toJSON() {
		return {
			id: this.id,
			name: this.name,
			createdAt: this.createdAt.toISOString(),
			metadata: this.metadata,
		};
	}

	static fromJSON(json: string): Effect.Effect<User, Error> {
		try {
			const data = JSON.parse(json);
			return Effect.either(
				User.make({
					...data,
					createdAt: new Date(data.createdAt),
				})
			);
		} catch (error) {
			return Effect.fail(new Error(`Failed to parse JSON: ${error}`));
		}
	}
}
```

**Class API Best Practices**:

- Use classes when you need both validation and behavior encapsulation
- Implement custom `make` methods for data preprocessing
- Leverage inheritance for shared validation and behavior patterns
- Provide both safe and unsafe construction methods
- Consider immutability when designing class methods
- Use Effect types for operations that can fail

---

### 5. Default Constructors

**Purpose**: Create validated values from schemas with default value handling and type-safe construction.

**Core Constructor Concepts**:

- Default constructors operate on the "decoded type" of a schema
- They are "unsafe" by design - throw errors if input doesn't conform
- Provide structured approach to creating validated values
- Support lazy evaluation and portability across schemas

#### Basic Default Constructors

```typescript
const PersonSchema = Schema.Struct({
	name: Schema.NonEmptyString,
	age: Schema.Number.pipe(Schema.between(0, 120)),
	email: Schema.optional(Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/))),
});

// Creates constructor function
const makePerson = Schema.make(PersonSchema);

// Usage
const person = makePerson({
	name: "Alice",
	age: 25,
	email: "alice@example.com",
});
```

#### Default Values with Lazy Evaluation

```typescript
const UserSchema = Schema.Struct({
	id: Schema.String.pipe(Schema.withConstructorDefault(() => crypto.randomUUID())),
	name: Schema.NonEmptyString,
	createdAt: Schema.Date.pipe(Schema.withConstructorDefault(() => new Date())),
	role: Schema.String.pipe(Schema.withConstructorDefault(() => "user")),
});

const makeUser = Schema.make(UserSchema);

// Only name is required; other fields get defaults
const user = makeUser({ name: "Bob" });
// { id: "generated-uuid", name: "Bob", createdAt: Date, role: "user" }
```

#### Conditional Default Values

```typescript
const ProductSchema = Schema.Struct({
	id: Schema.String.pipe(Schema.withConstructorDefault(() => crypto.randomUUID())),
	name: Schema.NonEmptyString,
	category: Schema.String,
	price: Schema.Number.pipe(Schema.positive()),
	salePrice: Schema.optional(
		Schema.Number.pipe(
			Schema.withConstructorDefault(
				(input: { price: number }) => input.price * 0.9 // 10% discount by default
			)
		)
	),
	stock: Schema.Number.pipe(Schema.withConstructorDefault(() => 0)),
});

const makeProduct = Schema.make(ProductSchema);

const product = makeProduct({
	name: "Laptop",
	category: "Electronics",
	price: 999.99,
});
// salePrice automatically set to 899.99, stock to 0
```

#### Branded Type Constructors

```typescript
type UserId = string & Brand.Brand<"UserId">;
type Email = string & Brand.Brand<"Email">;

const UserIdSchema = Schema.String.pipe(
	Schema.uuid(),
	Schema.brand("UserId"),
	Schema.withConstructorDefault(() => crypto.randomUUID() as UserId)
);

const EmailSchema = Schema.String.pipe(
	Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/),
	Schema.brand("Email")
);

const UserProfileSchema = Schema.Struct({
	id: UserIdSchema,
	email: EmailSchema,
	displayName: Schema.String,
	preferences: Schema.Struct({
		theme: Schema.String.pipe(Schema.withConstructorDefault(() => "light")),
		notifications: Schema.Boolean.pipe(Schema.withConstructorDefault(() => true)),
	}),
});

const makeUserProfile = Schema.make(UserProfileSchema);

const profile = makeUserProfile({
	email: "user@example.com" as Email,
	displayName: "John Doe",
});
// id and preferences get default values
```

#### Constructor with Validation

```typescript
const ConfigSchema = Schema.Struct({
	port: Schema.Number.pipe(
		Schema.between(1000, 65535),
		Schema.withConstructorDefault(() => 3000)
	),
	host: Schema.String.pipe(Schema.withConstructorDefault(() => "localhost")),
	database: Schema.Struct({
		url: Schema.String,
		maxConnections: Schema.Number.pipe(
			Schema.positive(),
			Schema.withConstructorDefault(() => 10)
		),
		timeout: Schema.Number.pipe(
			Schema.positive(),
			Schema.withConstructorDefault(() => 5000)
		),
	}),
});

const makeConfig = Schema.make(ConfigSchema);

// Safe constructor with validation
const createConfig = (input: { database: { url: string } }) =>
	Effect.try({
		try: () => makeConfig(input),
		catch: (error) => new Error(`Invalid configuration: ${error}`),
	});
```

#### Nested Default Handling

```typescript
const AddressSchema = Schema.Struct({
	street: Schema.String,
	city: Schema.String,
	country: Schema.String.pipe(Schema.withConstructorDefault(() => "USA")),
	postalCode: Schema.optional(Schema.String),
});

const PersonSchema = Schema.Struct({
	name: Schema.NonEmptyString,
	address: AddressSchema,
	contacts: Schema.Array(Schema.String).pipe(Schema.withConstructorDefault(() => [])),
	metadata: Schema.Record(Schema.String, Schema.Unknown).pipe(
		Schema.withConstructorDefault(() => ({}))
	),
});

const makePerson = Schema.make(PersonSchema);

const person = makePerson({
	name: "Alice",
	address: {
		street: "123 Main St",
		city: "Anytown",
		// country gets default "USA"
	},
	// contacts gets default empty array
	// metadata gets default empty object
});
```

#### Error Handling with Constructors

```typescript
// Safe constructor wrapper
const makeSafely =
	<A, I>(schema: Schema.Schema<A, I>) =>
	(input: I): Effect.Effect<A, Error> =>
		Effect.try({
			try: () => Schema.make(schema)(input),
			catch: (error) => new Error(`Construction failed: ${error}`),
		});

const PersonSchema = Schema.Struct({
	name: Schema.NonEmptyString,
	age: Schema.Number.pipe(Schema.between(0, 120)),
});

const makePerson = makeSafely(PersonSchema);

// Returns Effect that can be handled safely
const personEffect = makePerson({ name: "", age: -5 });
// This will fail with detailed error message
```

**Default Constructor Best Practices**:

- Use lazy evaluation for dynamic defaults (dates, UUIDs)
- Provide sensible defaults that improve developer experience
- Handle nested default values appropriately
- Wrap unsafe constructors with Effect for error handling
- Consider performance implications of default value generation
- Document default behavior clearly for complex schemas

---

### 6. Effect Data Types

**Purpose**: Integrate Effect's data types with schemas for JSON serialization, validation, and type-safe transformations.

**Core Integration Features**:

- Seamless schema transformations for complex Effect data types
- JSON serialization/deserialization support
- Type-safe handling of Option, Either, Exit, and collection types
- Value-based equality through `Schema.Data`

#### Option Schemas

```typescript
import { Schema, Option } from "effect";

// Basic Option schema - converts to/from JSON-like structure
const optionalName = Schema.Option(Schema.String);
// Encodes: Option.some("Alice") -> { _tag: "Some", value: "Alice" }
// Decodes: { _tag: "Some", value: "Alice" } -> Option.some("Alice")

// Option from self - handles Option values directly
const optionFromSelf = Schema.OptionFromSelf(Schema.String);
// Works with Option values directly without transformation

// Option from undefined - treats undefined as None
const optionFromUndefined = Schema.OptionFromUndefinedOr(Schema.String);
// Encodes: Option.some("hello") -> "hello"
// Encodes: Option.none() -> undefined

// Option from null - treats null as None
const optionFromNull = Schema.OptionFromNullOr(Schema.String);
// Encodes: Option.some("hello") -> "hello"
// Encodes: Option.none() -> null
```

#### Either Schemas

```typescript
// Basic Either schema
const stringOrNumber = Schema.Either({
	left: Schema.String,
	right: Schema.Number,
});
// Encodes: Either.left("error") -> { _tag: "Left", left: "error" }
// Encodes: Either.right(42) -> { _tag: "Right", right: 42 }

// Either from self
const eitherFromSelf = Schema.EitherFromSelf({
	left: Schema.String,
	right: Schema.Number,
});

// Union-style Either (more compact JSON)
const eitherFromUnion = Schema.EitherFromUnion({
	left: Schema.String,
	right: Schema.Number,
});
// Encodes: Either.left("error") -> "error"
// Encodes: Either.right(42) -> 42
```

#### Exit Schemas

```typescript
// Exit schema for handling success/failure states
const exitSchema = Schema.Exit({
	failure: Schema.String,
	success: Schema.Number,
	defect: Schema.Unknown,
});

// Usage in API responses
const ApiResponseSchema = Schema.Struct({
	id: Schema.String,
	result: Schema.Exit({
		failure: Schema.Struct({
			code: Schema.String,
			message: Schema.String,
		}),
		success: Schema.Unknown,
		defect: Schema.Unknown,
	}),
});
```

#### Collection Schemas

```typescript
// ReadonlySet from Array
const stringSetSchema = Schema.ReadonlySetFromSelf(Schema.String);
// Handles Set directly

// ReadonlyMap from entries
const userMapSchema = Schema.ReadonlyMapFromSelf({
	key: Schema.String,
	value: Schema.Struct({
		name: Schema.String,
		age: Schema.Number,
	}),
});

// HashSet and HashMap
const hashSetSchema = Schema.HashSetFromSelf(Schema.String);
const hashMapSchema = Schema.HashMapFromSelf({
	key: Schema.String,
	value: Schema.Number,
});
```

#### Data Schema Integration

```typescript
// Value-based equality for data structures
const UserData = Schema.Data(
	Schema.Struct({
		id: Schema.String,
		name: Schema.String,
		email: Schema.String,
	})
);

const user1 = UserData.make({ id: "1", name: "Alice", email: "alice@example.com" });
const user2 = UserData.make({ id: "1", name: "Alice", email: "alice@example.com" });

console.log(Equal.equals(user1, user2)); // true - structural equality

// Tagged data for discriminated unions
const Shape = Schema.TaggedRequest("Shape")({
	Circle: {
		radius: Schema.Number,
	},
	Rectangle: {
		width: Schema.Number,
		height: Schema.Number,
	},
});
```

#### Config Schema

```typescript
// Configuration parsing with detailed errors
const DatabaseConfig = Schema.Config(
	"database",
	Schema.Struct({
		host: Schema.String,
		port: Schema.Number.pipe(Schema.between(1000, 65535)),
		username: Schema.String,
		password: Schema.String,
		ssl: Schema.Boolean.pipe(Schema.withDefault(() => false)),
	})
);

// Usage in application startup
const loadDatabaseConfig = () =>
	Effect.gen(function* () {
		const config = yield* DatabaseConfig;
		console.log(`Connecting to ${config.host}:${config.port}`);
		return config;
	});
```

#### Complex Integration Example

```typescript
// API result with comprehensive error handling
const ApiResult = <A>(successSchema: Schema.Schema<A>) =>
	Schema.Either({
		left: Schema.Struct({
			type: Schema.Literal("ValidationError", "NetworkError", "ServerError"),
			message: Schema.String,
			details: Schema.optional(Schema.Unknown),
		}),
		right: successSchema,
	});

const UserApiResult = ApiResult(
	Schema.Struct({
		id: Schema.String,
		profile: Schema.Option(
			Schema.Struct({
				displayName: Schema.String,
				avatar: Schema.optional(Schema.String),
			})
		),
		preferences: Schema.HashMapFromSelf({
			key: Schema.String,
			value: Schema.Unknown,
		}),
	})
);

// Usage in API client
const fetchUser = (id: string): Effect.Effect<User, ApiError> =>
	pipe(
		Effect.tryPromise({
			try: () => fetch(`/api/users/${id}`),
			catch: (error) => new ApiError(`Network error: ${error}`),
		}),
		Effect.flatMap((response) =>
			Effect.tryPromise({
				try: () => response.json(),
				catch: (error) => new ApiError(`Parse error: ${error}`),
			})
		),
		Effect.flatMap((data) => Schema.decodeUnknown(UserApiResult)(data)),
		Effect.flatMap((result) =>
			Either.match(result, {
				onLeft: (error) => Effect.fail(new ApiError(error.message)),
				onRight: (user) => Effect.succeed(user),
			})
		)
	);
```

#### Streaming Data Integration

```typescript
// Stream schema for handling streaming data
const EventStream = Schema.Struct({
	events: Schema.Array(
		Schema.Struct({
			id: Schema.String,
			type: Schema.String,
			timestamp: Schema.Date,
			data: Schema.Unknown,
		})
	),
	cursor: Schema.Option(Schema.String),
	hasMore: Schema.Boolean,
});

// Chunk processing
const processEventChunk = (chunk: Chunk.Chunk<Event>) =>
	pipe(
		chunk,
		Chunk.map((event) => processEvent(event)),
		Effect.allSuccesses
	);
```

**Effect Data Types Best Practices**:

- Choose appropriate Option schema based on JSON requirements (null vs undefined)
- Use Either schemas for API responses with structured error handling
- Leverage Data schemas for value-based equality in complex structures
- Apply Config schemas for type-safe configuration management
- Consider serialization format when selecting schema transformations
- Combine multiple Effect data types for comprehensive data modeling

---

### 7. Schema to Equivalence

**Purpose**: Generate equivalence functions from schemas to enable structural equality comparisons between complex data structures.

**Core Equivalence Concepts**:

- Equivalence functions determine when two values are structurally equal
- Generated automatically from schema definitions
- Support custom equivalence logic through annotations
- Enable efficient equality comparisons for complex nested structures

#### Basic Equivalence Generation

```typescript
import { Equivalence, Schema } from "effect";

const PersonSchema = Schema.Struct({
	name: Schema.String,
	age: Schema.Number,
	email: Schema.String,
});

const personEquivalence = Equivalence.make(PersonSchema);

const person1 = { name: "Alice", age: 25, email: "alice@example.com" };
const person2 = { name: "Alice", age: 25, email: "alice@example.com" };
const person3 = { name: "Bob", age: 25, email: "alice@example.com" };

console.log(personEquivalence(person1, person2)); // true
console.log(personEquivalence(person1, person3)); // false
```

#### Custom Equivalence Logic

```typescript
// Case-insensitive string comparison
const CaseInsensitiveString = Schema.String.annotations({
	equivalence: () => (a: string, b: string) => a.toLowerCase() === b.toLowerCase(),
});

const UserSchema = Schema.Struct({
	username: CaseInsensitiveString,
	displayName: Schema.String,
	id: Schema.Number,
});

const userEquivalence = Equivalence.make(UserSchema);

const user1 = { username: "Alice", displayName: "Alice Smith", id: 1 };
const user2 = { username: "ALICE", displayName: "Alice Smith", id: 1 };

console.log(userEquivalence(user1, user2)); // true (case-insensitive username)
```

#### Complex Nested Equivalence

```typescript
const AddressSchema = Schema.Struct({
	street: Schema.String,
	city: Schema.String,
	postalCode: Schema.String.annotations({
		equivalence: () => (a: string, b: string) => {
			// Normalize postal codes by removing spaces and dashes
			const normalize = (code: string) => code.replace(/[\s-]/g, "").toUpperCase();
			return normalize(a) === normalize(b);
		},
	}),
});

const CompanySchema = Schema.Struct({
	name: Schema.String,
	address: AddressSchema,
	employees: Schema.Array(
		Schema.Struct({
			id: Schema.Number,
			name: Schema.String,
			role: Schema.String,
		})
	),
});

const companyEquivalence = Equivalence.make(CompanySchema);

const company1 = {
	name: "Tech Corp",
	address: { street: "123 Main St", city: "Tech City", postalCode: "12345" },
	employees: [
		{ id: 1, name: "Alice", role: "Developer" },
		{ id: 2, name: "Bob", role: "Designer" },
	],
};

const company2 = {
	name: "Tech Corp",
	address: { street: "123 Main St", city: "Tech City", postalCode: "123-45" },
	employees: [
		{ id: 1, name: "Alice", role: "Developer" },
		{ id: 2, name: "Bob", role: "Designer" },
	],
};

console.log(companyEquivalence(company1, company2)); // true (normalized postal code)
```

#### Array and Collection Equivalence

```typescript
// Order-insensitive array comparison
const TagSetSchema = Schema.Array(Schema.String).annotations({
	equivalence: () => (a: string[], b: string[]) => {
		if (a.length !== b.length) return false;
		const setA = new Set(a.map((tag) => tag.toLowerCase()));
		const setB = new Set(b.map((tag) => tag.toLowerCase()));
		return setA.size === setB.size && [...setA].every((tag) => setB.has(tag));
	},
});

const ArticleSchema = Schema.Struct({
	title: Schema.String,
	content: Schema.String,
	tags: TagSetSchema,
});

const articleEquivalence = Equivalence.make(ArticleSchema);

const article1 = {
	title: "Effect Guide",
	content: "Learning Effect...",
	tags: ["typescript", "functional", "effect"],
};

const article2 = {
	title: "Effect Guide",
	content: "Learning Effect...",
	tags: ["Effect", "Functional", "TypeScript"], // Different order and case
};

console.log(articleEquivalence(article1, article2)); // true
```

#### Date and Time Equivalence

```typescript
// Date comparison with tolerance
const DateWithTolerance = Schema.Date.annotations({
	equivalence: () => (a: Date, b: Date) => {
		const toleranceMs = 1000; // 1 second tolerance
		return Math.abs(a.getTime() - b.getTime()) <= toleranceMs;
	},
});

const EventSchema = Schema.Struct({
	id: Schema.String,
	name: Schema.String,
	startTime: DateWithTolerance,
	endTime: DateWithTolerance,
});

const eventEquivalence = Equivalence.make(EventSchema);

const event1 = {
	id: "evt1",
	name: "Meeting",
	startTime: new Date("2024-01-01T10:00:00Z"),
	endTime: new Date("2024-01-01T11:00:00Z"),
};

const event2 = {
	id: "evt1",
	name: "Meeting",
	startTime: new Date("2024-01-01T10:00:00.500Z"), // 500ms difference
	endTime: new Date("2024-01-01T11:00:00.800Z"), // 800ms difference
};

console.log(eventEquivalence(event1, event2)); // true (within tolerance)
```

#### Numeric Equivalence with Precision

```typescript
// Floating point comparison with epsilon
const FloatWithEpsilon = Schema.Number.annotations({
	equivalence: () => (a: number, b: number) => {
		const epsilon = 1e-10;
		return Math.abs(a - b) < epsilon;
	},
});

const MeasurementSchema = Schema.Struct({
	id: Schema.String,
	value: FloatWithEpsilon,
	unit: Schema.String,
	precision: Schema.Number,
});

const measurementEquivalence = Equivalence.make(MeasurementSchema);

const measurement1 = { id: "m1", value: 3.14159265359, unit: "radians", precision: 11 };
const measurement2 = { id: "m1", value: 3.14159265358, unit: "radians", precision: 11 };

console.log(measurementEquivalence(measurement1, measurement2)); // true
```

#### Integration with Effect Data Types

```typescript
// Option equivalence
const PersonWithNickname = Schema.Struct({
	name: Schema.String,
	nickname: Schema.Option(Schema.String),
});

const personWithNicknameEquivalence = Equivalence.make(PersonWithNickname);

const person1 = { name: "Alice", nickname: Option.some("Al") };
const person2 = { name: "Alice", nickname: Option.some("Al") };
const person3 = { name: "Alice", nickname: Option.none() };

console.log(personWithNicknameEquivalence(person1, person2)); // true
console.log(personWithNicknameEquivalence(person1, person3)); // false

// Either equivalence
const ResultSchema = Schema.Either({
	left: Schema.String,
	right: Schema.Number,
});

const resultEquivalence = Equivalence.make(ResultSchema);

const result1 = Either.right(42);
const result2 = Either.right(42);
const result3 = Either.left("error");

console.log(resultEquivalence(result1, result2)); // true
console.log(resultEquivalence(result1, result3)); // false
```

#### Performance Considerations

```typescript
// Memoized equivalence for expensive comparisons
const memoizedEquivalence = <A>(schema: Schema.Schema<A>) => {
	const baseEquivalence = Equivalence.make(schema);
	const cache = new WeakMap();

	return (a: A, b: A): boolean => {
		if (a === b) return true;

		let aCache = cache.get(a);
		if (!aCache) {
			aCache = new WeakMap();
			cache.set(a, aCache);
		}

		if (aCache.has(b)) {
			return aCache.get(b);
		}

		const result = baseEquivalence(a, b);
		aCache.set(b, result);
		return result;
	};
};

// Use for expensive schema comparisons
const complexEquivalence = memoizedEquivalence(ComplexSchema);
```

**Equivalence Best Practices**:

- Use custom equivalence annotations for domain-specific equality rules
- Consider performance implications for deeply nested structures
- Implement tolerance-based comparisons for floating-point numbers
- Handle case sensitivity appropriately for string comparisons
- Test equivalence functions thoroughly with edge cases
- Combine with Effect's data types for comprehensive equality handling

---

### 8. Error Formatters

**Purpose**: Customize validation error messages and presentation through flexible formatting systems.

**Core Formatting Features**:

- Two primary formatters: TreeFormatter (default) and ArrayFormatter
- Hierarchical error organization with detailed paths and messages
- Support for custom error titles and annotations
- Integration with form validation libraries

#### TreeFormatter (Default)

```typescript
import { Schema, TreeFormatter } from "effect";

const PersonSchema = Schema.Struct({
	name: Schema.NonEmptyString.annotations({
		title: "Full Name",
		message: "Name cannot be empty",
	}),
	age: Schema.Number.pipe(Schema.between(0, 120)).annotations({
		title: "Age",
		message: "Age must be between 0 and 120",
	}),
	email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)).annotations({
		title: "Email Address",
		message: "Please provide a valid email address",
	}),
});

// Single error display
const result = Schema.decodeUnknownEither(PersonSchema)({
	name: "",
	age: 150,
	email: "invalid-email",
});

if (Either.isLeft(result)) {
	const formatted = TreeFormatter.formatErrorSync(result.left);
	console.log(formatted);
	// Output:
	// ┌─ [Full Name]
	// └─ Name cannot be empty
	// ┌─ [Age]
	// └─ Age must be between 0 and 120
	// ┌─ [Email Address]
	// └─ Please provide a valid email address
}

// Multiple errors display
const allErrors = TreeFormatter.formatErrorSync(result.left, { errors: "all" });
console.log(allErrors);
```

#### ArrayFormatter

```typescript
import { ArrayFormatter } from "effect";

const UserSchema = Schema.Struct({
	profile: Schema.Struct({
		username: Schema.NonEmptyString,
		bio: Schema.optional(Schema.String.pipe(Schema.maxLength(500))),
	}),
	settings: Schema.Struct({
		theme: Schema.Literal("light", "dark"),
		notifications: Schema.Boolean,
	}),
});

const result = Schema.decodeUnknownEither(UserSchema)({
	profile: {
		username: "",
		bio: "Very long bio that exceeds the maximum length limit...",
	},
	settings: {
		theme: "blue", // Invalid literal
		notifications: "yes", // Should be boolean
	},
});

if (Either.isLeft(result)) {
	const errors = ArrayFormatter.formatErrorSync(result.left);
	console.log(errors);
	// Output:
	// [
	//   {
	//     _tag: "Type",
	//     path: ["profile", "username"],
	//     message: "Expected NonEmptyString, actual \"\""
	//   },
	//   {
	//     _tag: "Refinement",
	//     path: ["profile", "bio"],
	//     message: "Expected string with length <= 500, actual string with length 501"
	//   },
	//   {
	//     _tag: "Type",
	//     path: ["settings", "theme"],
	//     message: "Expected \"light\" | \"dark\", actual \"blue\""
	//   },
	//   {
	//     _tag: "Type",
	//     path: ["settings", "notifications"],
	//     message: "Expected boolean, actual \"yes\""
	//   }
	// ]
}
```

#### Custom Error Titles

```typescript
const ProductSchema = Schema.Struct({
	id: Schema.String.pipe(Schema.uuid()).annotations({
		title: "Product ID",
		parseIssueTitle: (issue) => `Invalid Product ID: ${issue.actual}`,
	}),
	name: Schema.NonEmptyString.annotations({
		title: "Product Name",
		parseIssueTitle: (issue) => `Product name validation failed`,
	}),
	price: Schema.Number.pipe(Schema.positive()).annotations({
		title: "Price",
		parseIssueTitle: (issue) => {
			if (issue.actual <= 0) return "Price must be greater than zero";
			return `Invalid price value: ${issue.actual}`;
		},
	}),
});

const result = Schema.decodeUnknownEither(ProductSchema)({
	id: "not-a-uuid",
	name: "",
	price: -10,
});

if (Either.isLeft(result)) {
	const formatted = TreeFormatter.formatErrorSync(result.left);
	console.log(formatted);
	// Uses custom parseIssueTitle functions for more descriptive errors
}
```

#### Form Integration Example

```typescript
// React Hook Form integration
import { zodResolver } from "@hookform/resolvers/zod";

const createEffectResolver = <A>(schema: Schema.Schema<A>) => {
	return (data: unknown) => {
		const result = Schema.decodeUnknownEither(schema)(data);

		if (Either.isRight(result)) {
			return { values: result.right, errors: {} };
		}

		// Convert to form-friendly error format
		const errors = ArrayFormatter.formatErrorSync(result.left);
		const formErrors: Record<string, { message: string }> = {};

		errors.forEach((error) => {
			const path = error.path.join(".");
			formErrors[path] = { message: error.message };
		});

		return { values: {}, errors: formErrors };
	};
};

const UserFormSchema = Schema.Struct({
	email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)).annotations({
		message: "Please enter a valid email address",
	}),
	password: Schema.String.pipe(Schema.minLength(8)).annotations({
		message: "Password must be at least 8 characters long",
	}),
	confirmPassword: Schema.String,
}).pipe(
	Schema.filter((data) => data.password === data.confirmPassword, {
		message: "Passwords do not match",
	})
);

// Usage in React component
const {
	register,
	handleSubmit,
	formState: { errors },
} = useForm({
	resolver: createEffectResolver(UserFormSchema),
});
```

#### Internationalization Support

```typescript
// Localized error messages
const createLocalizedSchema = (locale: string) => {
	const messages = {
		en: {
			required: "This field is required",
			email: "Please enter a valid email address",
			minLength: (min: number) => `Must be at least ${min} characters`,
		},
		es: {
			required: "Este campo es obligatorio",
			email: "Por favor ingrese una dirección de email válida",
			minLength: (min: number) => `Debe tener al menos ${min} caracteres`,
		},
	};

	const msg = messages[locale as keyof typeof messages] || messages.en;

	return Schema.Struct({
		email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)).annotations({
			message: msg.email,
		}),
		name: Schema.NonEmptyString.annotations({
			message: msg.required,
		}),
		password: Schema.String.pipe(Schema.minLength(8)).annotations({
			message: msg.minLength(8),
		}),
	});
};

const englishSchema = createLocalizedSchema("en");
const spanishSchema = createLocalizedSchema("es");
```

#### Advanced Error Context

```typescript
const OrderSchema = Schema.Struct({
	customerId: Schema.String.pipe(Schema.uuid()),
	items: Schema.Array(
		Schema.Struct({
			productId: Schema.String.pipe(Schema.uuid()),
			quantity: Schema.Number.pipe(Schema.positive()),
			price: Schema.Number.pipe(Schema.positive()),
		})
	).pipe(Schema.minItems(1)),
	shippingAddress: Schema.Struct({
		street: Schema.NonEmptyString,
		city: Schema.NonEmptyString,
		postalCode: Schema.String.pipe(Schema.pattern(/^\d{5}(-\d{4})?$/)),
	}),
}).annotations({
	parseIssueTitle: (issue) => {
		const context = issue.path.join(" -> ");
		return `Order validation failed at: ${context}`;
	},
});

// Enhanced error reporting with context
const validateOrder = (data: unknown): Effect.Effect<Order, string> =>
	pipe(
		Schema.decodeUnknown(OrderSchema)(data),
		Effect.mapError((error) => {
			const formatted = TreeFormatter.formatErrorSync(error);
			return `Order validation failed:\n${formatted}`;
		})
	);
```

#### Performance-Optimized Formatting

```typescript
// Lazy error formatting for better performance
const createLazyFormatter = <A>(schema: Schema.Schema<A>) => {
	const formatters = {
		tree: () => TreeFormatter.formatErrorSync,
		array: () => ArrayFormatter.formatErrorSync,
	};

	return {
		validate: (data: unknown) => Schema.decodeUnknownEither(schema)(data),

		formatError: (
			result: Either.Either<A, ParseResult.ParseError>,
			format: keyof typeof formatters = "tree"
		) => {
			if (Either.isRight(result)) return null;
			return formatters[format]()(result.left);
		},
	};
};

const validator = createLazyFormatter(UserSchema);
const result = validator.validate(userData);
const errors = validator.formatError(result, "array");
```

**Error Formatter Best Practices**:

- Use TreeFormatter for human-readable error displays
- Use ArrayFormatter for programmatic error handling
- Add meaningful titles and custom parseIssueTitle functions
- Consider internationalization for user-facing applications
- Optimize error formatting performance for high-frequency validation
- Provide context-rich error messages for complex nested structures

---

### 9. Error Messages

**Purpose**: Provide comprehensive error message customization for schema validation with flexible, context-aware messaging.

**Core Error Message Features**:

- Support for static strings, dynamic Effects, and complex objects
- Hierarchical message precedence and override capabilities
- Context-specific validation feedback
- Integration with Effect's error handling system

#### Basic Message Annotation

```typescript
const PasswordSchema = Schema.String.pipe(
	Schema.minLength(8),
	Schema.pattern(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/)
).annotations({
	message: "Password must be at least 8 characters with uppercase, lowercase, and numbers",
});

const UserSchema = Schema.Struct({
	username: Schema.NonEmptyString.annotations({
		message: "Username is required and cannot be empty",
	}),
	password: PasswordSchema,
	email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)).annotations({
		message: "Please provide a valid email address",
	}),
});
```

#### Dynamic Error Messages

```typescript
const AgeSchema = Schema.Number.pipe(Schema.between(0, 120)).annotations({
	message: (issue) => {
		const value = issue.actual as number;
		if (value < 0) return Effect.succeed("Age cannot be negative");
		if (value > 120) return Effect.succeed("Age cannot exceed 120 years");
		return Effect.succeed("Invalid age value");
	},
});

const ValidationContext = Schema.Struct({
	birthYear: Schema.Number.pipe(Schema.between(1900, new Date().getFullYear())).annotations({
		message: (issue) => {
			const currentYear = new Date().getFullYear();
			const value = issue.actual as number;

			return Effect.succeed(
				`Birth year must be between 1900 and ${currentYear}, received: ${value}`
			);
		},
	}),
});
```

#### Message Override Patterns

```typescript
const StrictEmailSchema = Schema.String.pipe(
	Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/),
	Schema.filter((email) => email.includes(".com"), {
		message: "Only .com email addresses are accepted",
	})
).annotations({
	message: {
		message: "Email validation failed: must be valid format ending in .com",
		override: true, // This message takes precedence over inner messages
	},
});

// Conditional override based on validation context
const ConditionalMessageSchema = Schema.String.pipe(Schema.minLength(5)).annotations({
	message: (issue) => {
		const context = issue.path.length > 0 ? `Field ${issue.path.join(".")}: ` : "";
		const baseMessage = "Must be at least 5 characters long";

		return Effect.succeed({
			message: `${context}${baseMessage}`,
			override: issue.path.includes("password"), // Only override for password fields
		});
	},
});
```

#### Context-Aware Messages

```typescript
const AddressSchema = Schema.Struct({
	street: Schema.NonEmptyString.annotations({
		message: "Street address is required",
	}),
	city: Schema.NonEmptyString.annotations({
		message: "City is required",
	}),
	state: Schema.String.pipe(Schema.length(2)).annotations({
		message: "State must be a 2-letter abbreviation (e.g., CA, NY)",
	}),
	zipCode: Schema.String.pipe(Schema.pattern(/^\d{5}(-\d{4})?$/)).annotations({
		message: "ZIP code must be in format 12345 or 12345-6789",
	}),
});

const OrderSchema = Schema.Struct({
	billingAddress: AddressSchema.annotations({
		message: "Billing address validation failed",
	}),
	shippingAddress: Schema.optional(AddressSchema).annotations({
		message: "Shipping address validation failed",
	}),
	items: Schema.Array(
		Schema.Struct({
			productId: Schema.String.pipe(Schema.uuid()),
			quantity: Schema.Number.pipe(Schema.positive()),
		})
	)
		.pipe(Schema.minItems(1))
		.annotations({
			message: "Order must contain at least one item",
		}),
});
```

#### Error Message Composition

```typescript
const createFieldMessage = (fieldName: string, requirement: string) =>
	`${fieldName} ${requirement}`;

const UserProfileSchema = Schema.Struct({
	firstName: Schema.NonEmptyString.annotations({
		message: createFieldMessage("First name", "is required"),
	}),
	lastName: Schema.NonEmptyString.annotations({
		message: createFieldMessage("Last name", "is required"),
	}),
	bio: Schema.optional(Schema.String.pipe(Schema.maxLength(500))).annotations({
		message: createFieldMessage("Bio", "cannot exceed 500 characters"),
	}),
	website: Schema.optional(Schema.String.pipe(Schema.pattern(/^https?:\/\/.+/))).annotations({
		message: createFieldMessage("Website", "must be a valid URL starting with http:// or https://"),
	}),
});
```

#### Validation State Messages

```typescript
interface ValidationState {
	isUpdate: boolean;
	userId?: string;
	permissions: string[];
}

const createContextualSchema = (state: ValidationState) => {
	const isAdmin = state.permissions.includes("admin");

	return Schema.Struct({
		role: Schema.String.annotations({
			message: (issue) => {
				if (!isAdmin && issue.actual === "admin") {
					return Effect.succeed("You don't have permission to assign admin role");
				}
				return Effect.succeed("Invalid role specified");
			},
		}),
		email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)).annotations({
			message: (issue) => {
				const action = state.isUpdate ? "update" : "create";
				return Effect.succeed(`Cannot ${action} user: invalid email format`);
			},
		}),
		permissions: Schema.Array(Schema.String).annotations({
			message: (issue) => {
				const userContext = state.userId ? ` for user ${state.userId}` : "";
				return Effect.succeed(`Invalid permissions specified${userContext}`);
			},
		}),
	});
};
```

#### Internationalized Messages

```typescript
type Locale = "en" | "es" | "fr";

const createI18nMessages = (locale: Locale) => {
	const messages = {
		en: {
			required: "This field is required",
			email: "Please enter a valid email address",
			password: "Password must be at least 8 characters with mixed case and numbers",
			tooShort: (min: number) => `Must be at least ${min} characters`,
			tooLong: (max: number) => `Cannot exceed ${max} characters`,
		},
		es: {
			required: "Este campo es obligatorio",
			email: "Por favor ingrese una dirección de email válida",
			password:
				"La contraseña debe tener al menos 8 caracteres con mayúsculas, minúsculas y números",
			tooShort: (min: number) => `Debe tener al menos ${min} caracteres`,
			tooLong: (max: number) => `No puede exceder ${max} caracteres`,
		},
		fr: {
			required: "Ce champ est requis",
			email: "Veuillez saisir une adresse email valide",
			password:
				"Le mot de passe doit contenir au moins 8 caractères avec majuscules, minuscules et chiffres",
			tooShort: (min: number) => `Doit contenir au moins ${min} caractères`,
			tooLong: (max: number) => `Ne peut pas dépasser ${max} caractères`,
		},
	};

	return messages[locale];
};

const createLocalizedUserSchema = (locale: Locale) => {
	const msg = createI18nMessages(locale);

	return Schema.Struct({
		email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)).annotations({
			message: msg.email,
		}),
		password: Schema.String.pipe(
			Schema.minLength(8),
			Schema.pattern(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/)
		).annotations({
			message: msg.password,
		}),
		firstName: Schema.NonEmptyString.annotations({
			message: msg.required,
		}),
		bio: Schema.optional(Schema.String.pipe(Schema.maxLength(500))).annotations({
			message: msg.tooLong(500),
		}),
	});
};
```

#### Error Message Testing

```typescript
const testErrorMessages = <A>(
	schema: Schema.Schema<A>,
	testCases: Array<{ input: unknown; expectedMessages: string[] }>
) => {
	return testCases.map(({ input, expectedMessages }) => {
		const result = Schema.decodeUnknownEither(schema)(input);

		if (Either.isRight(result)) {
			return { input, passed: expectedMessages.length === 0 };
		}

		const errors = ArrayFormatter.formatErrorSync(result.left);
		const actualMessages = errors.map((error) => error.message);

		const allExpectedFound = expectedMessages.every((expected) =>
			actualMessages.some((actual) => actual.includes(expected))
		);

		return {
			input,
			passed: allExpectedFound,
			expected: expectedMessages,
			actual: actualMessages,
		};
	});
};

// Usage
const messageTests = testErrorMessages(UserSchema, [
	{
		input: { username: "", email: "invalid", password: "123" },
		expectedMessages: ["Username is required", "valid email address", "at least 8 characters"],
	},
	{
		input: { username: "john", email: "john@example.com", password: "ValidPass123" },
		expectedMessages: [], // Should pass validation
	},
]);
```

**Error Message Best Practices**:

- Provide clear, actionable feedback in error messages
- Use dynamic messages for context-specific validation feedback
- Implement message override strategically to avoid information loss
- Consider internationalization for global applications
- Test error messages as thoroughly as business logic
- Balance message detail with user experience
- Use consistent message formatting across schemas

---

### 10. Filters

**Purpose**: Add custom validation logic beyond basic type checks through flexible predicate functions and constraint enforcement.

**Core Filter Concepts**:

- Filters apply custom validation predicates to schema values
- Support multiple return types for different validation outcomes
- Enable complex business rule enforcement
- Provide detailed error reporting with custom paths and messages

#### Basic Filter Structure

```typescript
import { Schema } from "effect";

// Simple boolean filter
const PositiveNumber = Schema.Number.pipe(
	Schema.filter((n) => n > 0, {
		message: () => "Number must be positive",
	})
);

// Filter with detailed error information
const ValidEmail = Schema.String.pipe(
	Schema.filter((email) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email), {
		message: (actual, filterName) => `"${actual}" is not a valid email address`,
		identifier: "ValidEmail",
	})
);
```

#### Filter Return Types

```typescript
// Different predicate return types
const ComprehensiveValidation = Schema.String.pipe(
	Schema.filter((value: string) => {
		// 1. Return true/undefined for success
		if (value.length >= 3) return true;

		// 2. Return false for generic failure
		if (value.length === 0) return false;

		// 3. Return string for custom error message
		if (value.length < 3) return "Must be at least 3 characters long";

		// 4. Return ParseResult.ParseIssue for detailed error
		return ParseResult.parseError([
			ParseResult.type(Schema.String.ast, value, "Custom validation failed"),
		]);
	})
);
```

#### Built-in Filter Categories

**String Filters**:

```typescript
const StrictString = Schema.String.pipe(
	Schema.minLength(5, { message: () => "Too short" }),
	Schema.maxLength(50, { message: () => "Too long" }),
	Schema.pattern(/^[A-Za-z0-9]+$/, {
		message: () => "Only alphanumeric characters allowed",
	}),
	Schema.filter((s) => !s.includes("banned"), {
		message: () => "Contains prohibited content",
	})
);

const CaseValidation = Schema.String.pipe(
	Schema.filter((s) => s === s.toLowerCase(), {
		message: () => "Must be lowercase",
	})
);
```

**Number Filters**:

```typescript
const BusinessNumber = Schema.Number.pipe(
	Schema.between(1, 1000000, {
		message: () => "Must be between 1 and 1,000,000",
	}),
	Schema.int({ message: () => "Must be an integer" }),
	Schema.filter((n) => n % 100 === 0, {
		message: () => "Must be divisible by 100",
	})
);

const PriceValidation = Schema.Number.pipe(
	Schema.positive({ message: () => "Price must be positive" }),
	Schema.filter(
		(price) => {
			const cents = Math.round(price * 100);
			return cents === price * 100;
		},
		{
			message: () => "Price can only have up to 2 decimal places",
		}
	)
);
```

**Array Filters**:

```typescript
const UniqueStringArray = Schema.Array(Schema.String).pipe(
	Schema.minItems(1, { message: () => "Array cannot be empty" }),
	Schema.maxItems(10, { message: () => "Too many items" }),
	Schema.filter((arr) => new Set(arr).size === arr.length, {
		message: () => "Array must contain unique values",
	})
);

const SortedNumbers = Schema.Array(Schema.Number).pipe(
	Schema.filter(
		(arr) => {
			for (let i = 1; i < arr.length; i++) {
				if (arr[i] < arr[i - 1]) return false;
			}
			return true;
		},
		{
			message: () => "Array must be sorted in ascending order",
		}
	)
);
```

**Date Filters**:

```typescript
const FutureDate = Schema.Date.pipe(
	Schema.filter((date) => date > new Date(), {
		message: () => "Date must be in the future",
	})
);

const BusinessHours = Schema.Date.pipe(
	Schema.filter(
		(date) => {
			const hour = date.getHours();
			const day = date.getDay();
			return day >= 1 && day <= 5 && hour >= 9 && hour <= 17;
		},
		{
			message: () => "Date must be during business hours (Mon-Fri, 9 AM - 5 PM)",
		}
	)
);

const AgeValidation = Schema.Date.pipe(
	Schema.filter(
		(birthDate) => {
			const age = new Date().getFullYear() - birthDate.getFullYear();
			return age >= 13 && age <= 120;
		},
		{
			message: (birthDate) => {
				const age = new Date().getFullYear() - birthDate.getFullYear();
				return `Age ${age} is not valid (must be 13-120)`;
			},
		}
	)
);
```

#### Complex Business Rule Filters

```typescript
// Multi-field validation with context
const OrderValidation = Schema.Struct({
	customerId: Schema.String,
	items: Schema.Array(
		Schema.Struct({
			productId: Schema.String,
			quantity: Schema.Number.pipe(Schema.positive()),
			price: Schema.Number.pipe(Schema.positive()),
		})
	),
	discountCode: Schema.optional(Schema.String),
	total: Schema.Number.pipe(Schema.positive()),
}).pipe(
	Schema.filter(
		(order) => {
			// Validate total matches sum of items
			const calculatedTotal = order.items.reduce(
				(sum, item) => sum + item.quantity * item.price,
				0
			);

			const tolerance = 0.01;
			return Math.abs(order.total - calculatedTotal) <= tolerance;
		},
		{
			message: () => "Order total does not match sum of item prices",
			path: ["total"], // Specify which field the error relates to
		}
	)
);

// Conditional validation based on other fields
const UserRegistration = Schema.Struct({
	email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)),
	password: Schema.String.pipe(Schema.minLength(8)),
	confirmPassword: Schema.String,
	agreeToTerms: Schema.Boolean,
	age: Schema.optional(Schema.Number.pipe(Schema.between(13, 120))),
}).pipe(
	// Password confirmation
	Schema.filter((data) => data.password === data.confirmPassword, {
		message: () => "Passwords do not match",
		path: ["confirmPassword"],
	}),
	// Terms agreement
	Schema.filter((data) => data.agreeToTerms === true, {
		message: () => "You must agree to the terms and conditions",
		path: ["agreeToTerms"],
	}),
	// Age requirement for social media
	Schema.filter(
		(data) => {
			if (data.email.includes("@school.edu") && (!data.age || data.age < 16)) {
				return "School accounts require age 16 or older";
			}
			return true;
		},
		{
			path: ["age"],
		}
	)
);
```

#### Filter Error Paths and Context

```typescript
const AddressWithFilters = Schema.Struct({
	street: Schema.String,
	city: Schema.String,
	state: Schema.String.pipe(Schema.length(2)),
	zipCode: Schema.String,
}).pipe(
	Schema.filter((address) => {
		// ZIP code format validation based on state
		const zipPatterns: Record<string, RegExp> = {
			CA: /^\d{5}$/,
			NY: /^\d{5}(-\d{4})?$/,
			TX: /^\d{5}$/,
		};

		const pattern = zipPatterns[address.state];
		if (pattern && !pattern.test(address.zipCode)) {
			return {
				message: `Invalid ZIP code format for ${address.state}`,
				path: ["zipCode"],
			};
		}

		return true;
	})
);
```

#### Performance-Optimized Filters

```typescript
// Efficient string validation
const EfficientEmailValidation = Schema.String.pipe(
	// Use Schema.pattern instead of filter for regex validation (more efficient)
	Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/),
	Schema.filter(
		(email) => {
			// Only add custom filters for business logic that can't be expressed as patterns
			const domain = email.split("@")[1];
			return !blockedDomains.has(domain.toLowerCase());
		},
		{
			message: (email) => `Email domain ${email.split("@")[1]} is not allowed`,
		}
	)
);

// Memoized expensive validation
const createMemoizedFilter = <T>(validationFn: (value: T) => boolean, errorMessage: string) => {
	const cache = new Map<T, boolean>();

	return Schema.filter(
		(value: T) => {
			if (cache.has(value)) {
				return cache.get(value)!;
			}

			const result = validationFn(value);
			cache.set(value, result);
			return result;
		},
		{ message: () => errorMessage }
	);
};

const ExpensiveValidation = Schema.String.pipe(
	createMemoizedFilter(
		(value: string) => expensiveValidationFunction(value),
		"Failed expensive validation check"
	)
);
```

#### Filter Composition and Reuse

```typescript
// Reusable filter factories
const createLengthFilter = (min: number, max: number) =>
	Schema.filter((s: string) => s.length >= min && s.length <= max, {
		message: () => `Length must be between ${min} and ${max} characters`,
	});

const createNumericRangeFilter = (min: number, max: number) =>
	Schema.filter((n: number) => n >= min && n <= max, {
		message: () => `Value must be between ${min} and ${max}`,
	});

// Composed schema with reusable filters
const ProductCode = Schema.String.pipe(
	createLengthFilter(3, 10),
	Schema.pattern(/^[A-Z0-9-]+$/),
	Schema.filter((code) => !code.startsWith("TEST"), {
		message: () => "Product codes cannot start with 'TEST'",
	})
);

const Quantity = Schema.Number.pipe(
	Schema.int(),
	createNumericRangeFilter(1, 1000),
	Schema.filter((qty) => qty % 1 === 0, {
		message: () => "Quantity must be a whole number",
	})
);
```

**Filter Best Practices**:

- Use `Schema.pattern` instead of filters for regex validation (more efficient)
- Structure filters with clear separation between type validation and business rules
- Provide specific error paths for multi-field validation
- Consider performance implications of complex filters
- Use filter composition for reusable validation patterns
- Test filter logic thoroughly with edge cases
- Cache expensive validation computations when possible

---

### 11. Schema to JSON Schema

**Purpose**: Convert Effect schemas to standard JSON Schema format for API documentation, validation tooling, and interoperability.

**Core JSON Schema Features**:

- Automatically generates JSON Schema from Effect schema definitions
- Handles complex nested structures, arrays, and objects
- Preserves refinements and constraints in the output schema
- Stops transformation at first schema transformation encountered

#### Basic Conversion

```typescript
import { JSONSchema, Schema } from "effect";

const PersonSchema = Schema.Struct({
	name: Schema.String,
	age: Schema.Number,
	email: Schema.optional(Schema.String),
});

const jsonSchema = JSONSchema.make(PersonSchema);
console.log(JSON.stringify(jsonSchema, null, 2));

// Output:
// {
//   "type": "object",
//   "required": ["name", "age"],
//   "properties": {
//     "name": { "type": "string" },
//     "age": { "type": "number" },
//     "email": { "type": "string" }
//   },
//   "additionalProperties": false
// }
```

#### Literal and Enum Handling

```typescript
const ConfigSchema = Schema.Struct({
	environment: Schema.Literal("development", "staging", "production"),
	logLevel: Schema.Union(
		Schema.Literal("debug"),
		Schema.Literal("info"),
		Schema.Literal("warn"),
		Schema.Literal("error")
	),
	database: Schema.Struct({
		type: Schema.Literal("mysql", "postgresql", "sqlite"),
		port: Schema.Number,
	}),
});

const configJsonSchema = JSONSchema.make(ConfigSchema);
// Generates:
// {
//   "type": "object",
//   "required": ["environment", "logLevel", "database"],
//   "properties": {
//     "environment": { "enum": ["development", "staging", "production"] },
//     "logLevel": { "enum": ["debug", "info", "warn", "error"] },
//     "database": {
//       "type": "object",
//       "required": ["type", "port"],
//       "properties": {
//         "type": { "enum": ["mysql", "postgresql", "sqlite"] },
//         "port": { "type": "number" }
//       },
//       "additionalProperties": false
//     }
//   },
//   "additionalProperties": false
// }
```

#### Array and Tuple Schemas

```typescript
const ArraySchema = Schema.Struct({
	tags: Schema.Array(Schema.String),
	coordinates: Schema.Tuple(Schema.Number, Schema.Number),
	matrix: Schema.Array(Schema.Array(Schema.Number)),
	flexibleList: Schema.Union(Schema.Array(Schema.String), Schema.Array(Schema.Number)),
});

const arrayJsonSchema = JSONSchema.make(ArraySchema);
// Generates:
// {
//   "type": "object",
//   "required": ["tags", "coordinates", "matrix", "flexibleList"],
//   "properties": {
//     "tags": {
//       "type": "array",
//       "items": { "type": "string" }
//     },
//     "coordinates": {
//       "type": "array",
//       "items": [
//         { "type": "number" },
//         { "type": "number" }
//       ],
//       "minItems": 2,
//       "maxItems": 2
//     },
//     "matrix": {
//       "type": "array",
//       "items": {
//         "type": "array",
//         "items": { "type": "number" }
//       }
//     },
//     "flexibleList": {
//       "anyOf": [
//         { "type": "array", "items": { "type": "string" } },
//         { "type": "array", "items": { "type": "number" } }
//       ]
//     }
//   },
//   "additionalProperties": false
// }
```

#### Record and Dictionary Schemas

```typescript
const RecordSchema = Schema.Struct({
	metadata: Schema.Record(Schema.String, Schema.Unknown),
	stringMap: Schema.Record(Schema.String, Schema.String),
	numericIndex: Schema.Record(Schema.String, Schema.Number),
});

const recordJsonSchema = JSONSchema.make(RecordSchema);
// Generates:
// {
//   "type": "object",
//   "required": ["metadata", "stringMap", "numericIndex"],
//   "properties": {
//     "metadata": {
//       "type": "object",
//       "additionalProperties": true
//     },
//     "stringMap": {
//       "type": "object",
//       "additionalProperties": { "type": "string" }
//     },
//     "numericIndex": {
//       "type": "object",
//       "additionalProperties": { "type": "number" }
//     }
//   },
//   "additionalProperties": false
// }
```

#### Refinement Preservation

```typescript
const RefinedSchema = Schema.Struct({
	email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)),
	age: Schema.Number.pipe(Schema.between(0, 120)),
	password: Schema.String.pipe(Schema.minLength(8), Schema.maxLength(50)),
	tags: Schema.Array(Schema.String).pipe(Schema.minItems(1), Schema.maxItems(10)),
});

const refinedJsonSchema = JSONSchema.make(RefinedSchema);
// Generates:
// {
//   "type": "object",
//   "required": ["email", "age", "password", "tags"],
//   "properties": {
//     "email": {
//       "type": "string",
//       "pattern": "^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$"
//     },
//     "age": {
//       "type": "number",
//       "minimum": 0,
//       "maximum": 120
//     },
//     "password": {
//       "type": "string",
//       "minLength": 8,
//       "maxLength": 50
//     },
//     "tags": {
//       "type": "array",
//       "items": { "type": "string" },
//       "minItems": 1,
//       "maxItems": 10
//     }
//   },
//   "additionalProperties": false
// }
```

#### Union Schema Handling

```typescript
const FlexibleDataSchema = Schema.Union(
	Schema.String,
	Schema.Number,
	Schema.Struct({
		type: Schema.Literal("object"),
		data: Schema.Unknown,
	}),
	Schema.Array(Schema.String)
);

const unionJsonSchema = JSONSchema.make(FlexibleDataSchema);
// Generates:
// {
//   "anyOf": [
//     { "type": "string" },
//     { "type": "number" },
//     {
//       "type": "object",
//       "required": ["type", "data"],
//       "properties": {
//         "type": { "enum": ["object"] },
//         "data": {}
//       },
//       "additionalProperties": false
//     },
//     {
//       "type": "array",
//       "items": { "type": "string" }
//     }
//   ]
// }
```

#### Integration with API Documentation

```typescript
// OpenAPI integration example
const ApiEndpointSchema = Schema.Struct({
	// Request body schema
	createUser: Schema.Struct({
		name: Schema.NonEmptyString,
		email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)),
		role: Schema.optional(Schema.Literal("user", "admin")),
		preferences: Schema.optional(Schema.Record(Schema.String, Schema.Unknown)),
	}),

	// Response schema
	userResponse: Schema.Struct({
		id: Schema.String,
		name: Schema.String,
		email: Schema.String,
		role: Schema.String,
		createdAt: Schema.String, // ISO date string
		updatedAt: Schema.String, // ISO date string
	}),
});

// Generate schemas for OpenAPI spec
const openApiSchemas = {
	CreateUserRequest: JSONSchema.make(ApiEndpointSchema.fields.createUser),
	UserResponse: JSONSchema.make(ApiEndpointSchema.fields.userResponse),
};

// OpenAPI specification fragment
const openApiSpec = {
	paths: {
		"/users": {
			post: {
				requestBody: {
					content: {
						"application/json": {
							schema: openApiSchemas.CreateUserRequest,
						},
					},
				},
				responses: {
					201: {
						content: {
							"application/json": {
								schema: openApiSchemas.UserResponse,
							},
						},
					},
				},
			},
		},
	},
	components: {
		schemas: openApiSchemas,
	},
};
```

#### Transformation Boundary Handling

```typescript
// Schema with transformations - JSON Schema generation stops at first transformation
const TransformedSchema = Schema.Struct({
	// This will be included in JSON schema (no transformation)
	name: Schema.String,

	// This transformation boundary stops JSON schema generation
	dateOfBirth: Schema.String.pipe(
		Schema.transform(Schema.Date, { decode: (s) => new Date(s), encode: (d) => d.toISOString() })
	),

	// This won't appear in JSON schema (after transformation)
	age: Schema.Number,
});

const transformedJsonSchema = JSONSchema.make(TransformedSchema);
// Only includes fields up to the first transformation:
// {
//   "type": "object",
//   "required": ["name", "dateOfBirth"],
//   "properties": {
//     "name": { "type": "string" },
//     "dateOfBirth": { "type": "string" }
//   },
//   "additionalProperties": false
// }
```

#### Validation Integration

```typescript
// Using generated JSON schema with external validators
import Ajv from "ajv";

const UserSchema = Schema.Struct({
	id: Schema.String.pipe(Schema.uuid()),
	name: Schema.NonEmptyString,
	email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)),
	age: Schema.Number.pipe(Schema.between(13, 120)),
});

const userJsonSchema = JSONSchema.make(UserSchema);

// Create AJV validator
const ajv = new Ajv();
const validateUser = ajv.compile(userJsonSchema);

// Validation function that works with both Effect and AJV
const validateUserData = (data: unknown) => {
	// Use AJV for quick validation
	const ajvValid = validateUser(data);
	if (!ajvValid) {
		console.log("AJV errors:", validateUser.errors);
		return false;
	}

	// Use Effect schema for complete validation with better error messages
	const effectResult = Schema.decodeUnknownEither(UserSchema)(data);
	return Either.isRight(effectResult);
};
```

**JSON Schema Generation Best Practices**:

- Understand that JSON Schema generation stops at schema transformations
- Use JSON Schema output for API documentation and external tool integration
- Combine with validation libraries for performance-critical scenarios
- Preserve refinements and constraints for accurate validation rules
- Consider the target audience when choosing schema complexity
- Test generated schemas with actual JSON data to ensure accuracy

---

### 12. Schema to Pretty Printer

**Purpose**: Generate formatted string representations of values based on schema definitions for debugging, logging, and display purposes.

**Core Pretty Printing Features**:

- Creates human-readable string representations of complex data structures
- Supports custom formatting logic through annotations
- Handles nested objects, arrays, and Effect data types
- Integrates with schema validation for type-safe formatting

#### Basic Pretty Printing

```typescript
import { Pretty, Schema } from "effect";

const PersonSchema = Schema.Struct({
	name: Schema.String,
	age: Schema.Number,
	email: Schema.optional(Schema.String),
});

const personPretty = Pretty.make(PersonSchema);

const person = {
	name: "Alice Johnson",
	age: 30,
	email: "alice@example.com",
};

console.log(personPretty(person));
// Output: { "name": "Alice Johnson", "age": 30, "email": "alice@example.com" }

const personWithoutEmail = {
	name: "Bob Smith",
	age: 25,
};

console.log(personPretty(personWithoutEmail));
// Output: { "name": "Bob Smith", "age": 25 }
```

#### Custom Formatting Annotations

```typescript
const ProductSchema = Schema.Struct({
	id: Schema.String.annotations({
		pretty: () => (id: string) => `ID(${id})`,
	}),
	name: Schema.String.annotations({
		pretty: () => (name: string) => `"${name.toUpperCase()}"`,
	}),
	price: Schema.Number.annotations({
		pretty: () => (price: number) => `$${price.toFixed(2)}`,
	}),
	inStock: Schema.Boolean.annotations({
		pretty: () => (inStock: boolean) => (inStock ? "✓ Available" : "✗ Out of Stock"),
	}),
});

const productPretty = Pretty.make(ProductSchema);

const product = {
	id: "prod-123",
	name: "Wireless Headphones",
	price: 99.99,
	inStock: true,
};

console.log(productPretty(product));
// Output: { "id": ID(prod-123), "name": "WIRELESS HEADPHONES", "price": $99.99, "inStock": ✓ Available }
```

#### Array and Collection Formatting

```typescript
const OrderSchema = Schema.Struct({
	orderId: Schema.String,
	items: Schema.Array(
		Schema.Struct({
			productId: Schema.String,
			name: Schema.String,
			quantity: Schema.Number,
			price: Schema.Number,
		})
	).annotations({
		pretty: () => (items: Array<any>) => {
			if (items.length === 0) return "No items";
			const itemList = items
				.map(
					(item, index) =>
						`  ${index + 1}. ${item.name} (x${item.quantity}) - $${item.price.toFixed(2)}`
				)
				.join("\n");
			return `\n${itemList}`;
		},
	}),
	total: Schema.Number.annotations({
		pretty: () => (total: number) => `$${total.toFixed(2)} USD`,
	}),
});

const orderPretty = Pretty.make(OrderSchema);

const order = {
	orderId: "ORD-001",
	items: [
		{ productId: "p1", name: "Laptop", quantity: 1, price: 999.99 },
		{ productId: "p2", name: "Mouse", quantity: 2, price: 25.5 },
	],
	total: 1050.99,
};

console.log(orderPretty(order));
// Output:
// { "orderId": "ORD-001", "items":
//   1. Laptop (x1) - $999.99
//   2. Mouse (x2) - $25.50, "total": $1050.99 USD }
```

#### Date and Time Formatting

```typescript
const EventSchema = Schema.Struct({
	title: Schema.String,
	startTime: Schema.Date.annotations({
		pretty: () => (date: Date) =>
			date.toLocaleString("en-US", {
				weekday: "long",
				year: "numeric",
				month: "long",
				day: "numeric",
				hour: "2-digit",
				minute: "2-digit",
			}),
	}),
	duration: Schema.Number.annotations({
		pretty: () => (minutes: number) => {
			const hours = Math.floor(minutes / 60);
			const mins = minutes % 60;
			if (hours > 0) {
				return `${hours}h ${mins}m`;
			}
			return `${mins}m`;
		},
	}),
	attendees: Schema.Array(Schema.String).annotations({
		pretty: () => (attendees: string[]) => {
			if (attendees.length === 0) return "No attendees";
			if (attendees.length === 1) return `1 attendee: ${attendees[0]}`;
			return `${attendees.length} attendees: ${attendees.slice(0, 3).join(", ")}${
				attendees.length > 3 ? ` and ${attendees.length - 3} more` : ""
			}`;
		},
	}),
});

const eventPretty = Pretty.make(EventSchema);

const event = {
	title: "Team Standup",
	startTime: new Date("2024-01-15T10:00:00Z"),
	duration: 30,
	attendees: ["Alice", "Bob", "Carol", "David", "Eve"],
};

console.log(eventPretty(event));
// Output: { "title": "Team Standup", "startTime": "Monday, January 15, 2024 at 10:00 AM", "duration": "30m", "attendees": "5 attendees: Alice, Bob, Carol and 2 more" }
```

#### Option and Either Formatting

```typescript
const UserProfileSchema = Schema.Struct({
	username: Schema.String,
	displayName: Schema.Option(Schema.String).annotations({
		pretty: () => (option: Option.Option<string>) =>
			Option.match(option, {
				onNone: () => "Not set",
				onSome: (name) => `"${name}"`,
			}),
	}),
	lastLoginResult: Schema.Either({
		left: Schema.String,
		right: Schema.Date,
	}).annotations({
		pretty: () => (either: Either.Either<string, Date>) =>
			Either.match(either, {
				onLeft: (error) => `Login failed: ${error}`,
				onRight: (date) => `Last login: ${date.toLocaleDateString()}`,
			}),
	}),
	preferences: Schema.Record(Schema.String, Schema.Unknown).annotations({
		pretty: () => (prefs: Record<string, unknown>) => {
			const entries = Object.entries(prefs);
			if (entries.length === 0) return "Default settings";
			return entries.map(([key, value]) => `${key}: ${JSON.stringify(value)}`).join(", ");
		},
	}),
});

const userProfilePretty = Pretty.make(UserProfileSchema);

const userProfile = {
	username: "johndoe",
	displayName: Option.some("John Doe"),
	lastLoginResult: Either.right(new Date("2024-01-10")),
	preferences: { theme: "dark", notifications: true },
};

console.log(userProfilePretty(userProfile));
// Output: { "username": "johndoe", "displayName": "John Doe", "lastLoginResult": "Last login: 1/10/2024", "preferences": "theme: \"dark\", notifications: true" }
```

#### Debugging and Development Formatting

```typescript
const DebugSchema = Schema.Struct({
	id: Schema.String.annotations({
		pretty: () => (id: string) => `🔍 ${id}`,
	}),
	status: Schema.Literal("pending", "processing", "completed", "failed").annotations({
		pretty: () => (status: string) => {
			const statusEmoji = {
				pending: "⏳",
				processing: "⚙️",
				completed: "✅",
				failed: "❌",
			};
			return `${statusEmoji[status as keyof typeof statusEmoji]} ${status.toUpperCase()}`;
		},
	}),
	metadata: Schema.Record(Schema.String, Schema.Unknown).annotations({
		pretty: () => (metadata: Record<string, unknown>) => {
			const entries = Object.entries(metadata);
			if (entries.length === 0) return "∅";

			const formatted = entries
				.map(([key, value]) => {
					const valueStr =
						typeof value === "object"
							? JSON.stringify(value, null, 2).split("\n").join("\n      ")
							: String(value);
					return `    ${key}: ${valueStr}`;
				})
				.join("\n");

			return `\n${formatted}`;
		},
	}),
	errors: Schema.Array(Schema.String).annotations({
		pretty: () => (errors: string[]) => {
			if (errors.length === 0) return "✓ No errors";
			return `\n${errors.map((error, i) => `    ${i + 1}. ❌ ${error}`).join("\n")}`;
		},
	}),
});

const debugPretty = Pretty.make(DebugSchema);

const debugInfo = {
	id: "task-456",
	status: "failed" as const,
	metadata: {
		attempts: 3,
		lastError: "Connection timeout",
		config: { timeout: 5000, retries: 3 },
	},
	errors: ["Network unreachable", "Timeout after 5000ms", "Max retries exceeded"],
};

console.log(debugPretty(debugInfo));
// Output with formatted structure showing emojis, indentation, and organized error display
```

#### Performance and Caching

```typescript
// Memoized pretty printer for expensive formatting
const createMemoizedPretty = <A>(schema: Schema.Schema<A>) => {
	const basePretty = Pretty.make(schema);
	const cache = new WeakMap<A, string>();

	return (value: A): string => {
		if (cache.has(value)) {
			return cache.get(value)!;
		}

		const result = basePretty(value);
		cache.set(value, result);
		return result;
	};
};

// Conditional formatting based on context
const createContextualPretty = <A>(
	schema: Schema.Schema<A>,
	options: { verbose?: boolean; colors?: boolean } = {}
) => {
	const basePretty = Pretty.make(schema);

	return (value: A): string => {
		let result = basePretty(value);

		if (options.verbose) {
			result = `[VERBOSE] ${result}`;
		}

		if (options.colors && typeof process !== "undefined" && process.stdout?.isTTY) {
			// Add ANSI color codes for terminal output
			result = result.replace(/"([^"]+)":/g, '\x1b[34m"$1"\x1b[0m:'); // Blue keys
			result = result.replace(/: "([^"]+)"/g, ': \x1b[32m"$1"\x1b[0m'); // Green strings
			result = result.replace(/: (\d+)/g, ": \x1b[33m$1\x1b[0m"); // Yellow numbers
		}

		return result;
	};
};

const contextualPretty = createContextualPretty(PersonSchema, {
	verbose: true,
	colors: true,
});
```

#### Integration with Logging

```typescript
// Logger integration with pretty printing
const LogEntrySchema = Schema.Struct({
	timestamp: Schema.Date.annotations({
		pretty: () => (date: Date) => date.toISOString(),
	}),
	level: Schema.Literal("debug", "info", "warn", "error").annotations({
		pretty: () => (level: string) => level.toUpperCase().padEnd(5),
	}),
	message: Schema.String,
	context: Schema.optional(Schema.Record(Schema.String, Schema.Unknown)).annotations({
		pretty: () => (context?: Record<string, unknown>) => {
			if (!context || Object.keys(context).length === 0) return "";
			return `\n  Context: ${JSON.stringify(context, null, 2).split("\n").join("\n  ")}`;
		},
	}),
});

const logPretty = Pretty.make(LogEntrySchema);

const createLogger = () => ({
	log: (entry: any) => {
		console.log(logPretty(entry));
	},
});

const logger = createLogger();
logger.log({
	timestamp: new Date(),
	level: "info" as const,
	message: "User authentication successful",
	context: { userId: "user-123", ip: "192.168.1.1" },
});
```

**Pretty Printer Best Practices**:

- Use custom pretty annotations for domain-specific formatting needs
- Consider readability vs. information density in formatting choices
- Implement memoization for expensive formatting operations
- Provide contextual formatting options (verbose, colors, etc.)
- Test pretty printer output with various data structures
- Integrate with logging and debugging workflows for better developer experience

---

### 13. Schema Projections

**Purpose**: Extract specific aspects of schemas to create focused, simplified schema representations for different use cases.

**Core Projection Functions**:

- `typeSchema`: Extracts the `Type` portion, removing encoding/transformation logic
- `encodedSchema`: Extracts the `Encoded` portion, omitting transformations and refinements
- `encodedBoundSchema`: Preserves refinements up to the first transformation point

#### Understanding Schema Anatomy

```typescript
import { Schema } from "effect";

// Complex schema with multiple layers
const ComplexUserSchema = Schema.String.pipe(
	Schema.pattern(/^[a-zA-Z0-9]+$/), // Refinement 1
	Schema.minLength(3), // Refinement 2
	Schema.transform(
		// Transformation boundary
		Schema.Struct({
			username: Schema.String,
			id: Schema.Number,
		}),
		{
			decode: (username) => ({ username, id: Math.random() }),
			encode: (user) => user.username,
		}
	),
	Schema.filter((user) => user.id > 0) // Post-transformation refinement
);

// Different projections show different aspects
console.log(Schema.format(Schema.typeSchema(ComplexUserSchema)));
// Shows: { username: string, id: number } (final type)

console.log(Schema.format(Schema.encodedSchema(ComplexUserSchema)));
// Shows: string (input type, no refinements)

console.log(Schema.format(Schema.encodedBoundSchema(ComplexUserSchema)));
// Shows: string with pattern and minLength refinements
```

#### Type Schema Projections

```typescript
// Extract the decoded/output type schema
const PersonInputSchema = Schema.Struct({
	name: Schema.String,
	birthYear: Schema.NumberFromString, // Transformation from string to number
	email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)),
}).pipe(
	Schema.transform(
		Schema.Struct({
			name: Schema.String,
			age: Schema.Number,
			email: Schema.String,
			isAdult: Schema.Boolean,
		}),
		{
			decode: ({ name, birthYear, email }) => ({
				name,
				age: new Date().getFullYear() - birthYear,
				email,
				isAdult: new Date().getFullYear() - birthYear >= 18,
			}),
			encode: ({ name, age, email }) => ({
				name,
				birthYear: new Date().getFullYear() - age,
				email,
			}),
		}
	)
);

// Extract type schema (what you get after decoding)
const PersonTypeSchema = Schema.typeSchema(PersonInputSchema);
// Type: { name: string, age: number, email: string, isAdult: boolean }

// Use type schema for validation of processed data
const validateProcessedPerson = (person: unknown) => Schema.decodeUnknown(PersonTypeSchema)(person);
```

#### Encoded Schema Projections

```typescript
// API endpoint that accepts raw input
const ProductCreateSchema = Schema.Struct({
	name: Schema.NonEmptyString,
	price: Schema.NumberFromString.pipe(Schema.positive()),
	category: Schema.String.pipe(
		Schema.transform(Schema.Literal("electronics", "clothing", "books"), {
			decode: (input) => {
				const normalized = input.toLowerCase();
				if (["electronics", "clothing", "books"].includes(normalized)) {
					return normalized as any;
				}
				throw new Error(`Invalid category: ${input}`);
			},
			encode: (category) => category,
		})
	),
});

// Extract encoded schema for API documentation
const ProductCreateInputSchema = Schema.encodedSchema(ProductCreateSchema);
// Type: { name: string, price: string, category: string }
// Shows raw input format without transformations

// Use for OpenAPI/JSON Schema generation
const apiSchema = JSONSchema.make(ProductCreateInputSchema);
// Generates JSON schema for the raw input structure
```

#### Encoded Bound Schema Projections

```typescript
// Schema with refinements before and after transformation
const UserRegistrationSchema = Schema.String.pipe(
	Schema.pattern(/^[a-zA-Z0-9_]+$/), // Pre-transformation refinement
	Schema.minLength(3), // Pre-transformation refinement
	Schema.maxLength(20), // Pre-transformation refinement
	Schema.transform(
		// Transformation boundary
		Schema.Struct({
			username: Schema.String,
			slug: Schema.String,
			displayName: Schema.String,
		}),
		{
			decode: (username) => ({
				username,
				slug: username.toLowerCase(),
				displayName: username.charAt(0).toUpperCase() + username.slice(1),
			}),
			encode: (user) => user.username,
		}
	),
	Schema.filter((user) => user.slug !== "admin") // Post-transformation refinement
);

// Different projection results
const typeProjection = Schema.typeSchema(UserRegistrationSchema);
// Type: { username: string, slug: string, displayName: string }

const encodedProjection = Schema.encodedSchema(UserRegistrationSchema);
// Type: string (no refinements)

const encodedBoundProjection = Schema.encodedBoundSchema(UserRegistrationSchema);
// Type: string with pattern, minLength, maxLength refinements preserved
```

#### Practical Use Cases

**API Layer Separation**:

```typescript
// Internal domain schema with transformations
const InternalOrderSchema = Schema.Struct({
	customerId: Schema.String.pipe(Schema.uuid()),
	items: Schema.Array(Schema.String).pipe(
		Schema.transform(
			Schema.Array(
				Schema.Struct({
					productId: Schema.String,
					quantity: Schema.Number,
					price: Schema.Number,
				})
			),
			{
				decode: (itemIds) => itemIds.map((id) => ({ productId: id, quantity: 1, price: 0 })),
				encode: (items) => items.map((item) => item.productId),
			}
		)
	),
	total: Schema.NumberFromString,
});

// Extract schemas for different API layers
const ApiInputSchema = Schema.encodedSchema(InternalOrderSchema);
// For validating incoming API requests

const DatabaseSchema = Schema.typeSchema(InternalOrderSchema);
// For validating data before database operations

const ValidationSchema = Schema.encodedBoundSchema(InternalOrderSchema);
// For client-side validation with refinements but no transformations
```

**Form Validation**:

```typescript
const FormSchema = Schema.Struct({
	email: Schema.String.pipe(
		Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/),
		Schema.transform(Schema.String.pipe(Schema.brand("Email")), {
			decode: (email) => email.toLowerCase() as any,
			encode: (email) => email,
		})
	),
	age: Schema.NumberFromString.pipe(
		Schema.between(13, 120),
		Schema.transform(
			Schema.Struct({
				age: Schema.Number,
				isMinor: Schema.Boolean,
			}),
			{
				decode: (age) => ({ age, isMinor: age < 18 }),
				encode: (ageInfo) => ageInfo.age,
			}
		)
	),
});

// Client-side validation (with refinements, no transformations)
const ClientValidationSchema = Schema.encodedBoundSchema(FormSchema);

// Server-side processing (after validation and transformation)
const ProcessedDataSchema = Schema.typeSchema(FormSchema);

// Raw input schema (for initial form setup)
const RawInputSchema = Schema.encodedSchema(FormSchema);
```

**Database Migration Helpers**:

```typescript
// Schema evolution example
const UserSchemaV1 = Schema.Struct({
	name: Schema.String,
	email: Schema.String,
});

const UserSchemaV2 = UserSchemaV1.pipe(
	Schema.transform(
		Schema.Struct({
			firstName: Schema.String,
			lastName: Schema.String,
			email: Schema.String,
			fullName: Schema.String,
		}),
		{
			decode: ({ name, email }) => {
				const [firstName, ...lastNameParts] = name.split(" ");
				const lastName = lastNameParts.join(" ") || "";
				return {
					firstName,
					lastName,
					email,
					fullName: name,
				};
			},
			encode: ({ firstName, lastName, email }) => ({
				name: `${firstName} ${lastName}`.trim(),
				email,
			}),
		}
	)
);

// Migration schemas
const OldDatabaseSchema = Schema.encodedSchema(UserSchemaV2); // V1 structure
const NewDatabaseSchema = Schema.typeSchema(UserSchemaV2); // V2 structure

// Migration function
const migrateUser = (oldUser: unknown) =>
	pipe(
		Schema.decodeUnknown(OldDatabaseSchema)(oldUser),
		Effect.flatMap((validated) => Schema.encodeUnknown(NewDatabaseSchema)(validated))
	);
```

#### Composition with Projections

```typescript
// Combine projections for complex workflows
const createApiEndpoint = <I, A>(schema: Schema.Schema<A, I>) => {
	const inputSchema = Schema.encodedBoundSchema(schema);
	const outputSchema = Schema.typeSchema(schema);

	return {
		// Validate raw input with refinements
		validateInput: (data: unknown) => Schema.decodeUnknown(inputSchema)(data),

		// Process with full transformation
		process: (data: unknown) => Schema.decodeUnknown(schema)(data),

		// Validate processed output
		validateOutput: (data: unknown) => Schema.decodeUnknown(outputSchema)(data),

		// Generate documentation schemas
		getInputSchema: () => JSONSchema.make(inputSchema),
		getOutputSchema: () => JSONSchema.make(outputSchema),
	};
};

// Usage
const userEndpoint = createApiEndpoint(ComplexUserSchema);

const apiHandler = async (rawInput: unknown) => {
	// Validate input with refinements
	const inputResult = await Effect.runPromise(userEndpoint.validateInput(rawInput));

	// Process with transformations
	const processedResult = await Effect.runPromise(userEndpoint.process(rawInput));

	return processedResult;
};
```

**Schema Projection Best Practices**:

- Use `typeSchema` for validating processed/output data
- Use `encodedSchema` for raw input validation and API documentation
- Use `encodedBoundSchema` for client-side validation with constraints
- Understand transformation boundaries when choosing projections
- Combine projections for comprehensive API endpoint design
- Test each projection independently to ensure correct behavior

---

### 14. Schema to Standard Schema

**Purpose**: Generate Standard Schema V1 compliant schemas from Effect schemas for interoperability with other validation libraries and tools.

**Core Standard Schema Features**:

- Converts Effect schemas to Standard Schema V1 format
- Enables interoperability with validation ecosystems
- Maintains type safety across different schema libraries
- Provides consistent validation interface

#### Basic Standard Schema Generation

```typescript
import { Schema, StandardSchema } from "effect";

const PersonSchema = Schema.Struct({
	name: Schema.NonEmptyString,
	age: Schema.Number.pipe(Schema.between(0, 120)),
	email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)),
});

// Convert to Standard Schema V1
const personStandardSchema = StandardSchema.make(PersonSchema);

// Standard Schema interface provides consistent validation methods
const validationResult = personStandardSchema.validate({
	name: "Alice",
	age: 25,
	email: "alice@example.com",
});

if (validationResult.success) {
	console.log("Valid person:", validationResult.data);
} else {
	console.log("Validation errors:", validationResult.issues);
}
```

#### Interoperability Example

```typescript
// Effect schema
const ProductSchema = Schema.Struct({
	id: Schema.String.pipe(Schema.uuid()),
	name: Schema.NonEmptyString,
	price: Schema.Number.pipe(Schema.positive()),
	categories: Schema.Array(Schema.String).pipe(Schema.minItems(1), Schema.maxItems(5)),
});

// Convert to Standard Schema
const productStandardSchema = StandardSchema.make(ProductSchema);

// Use with different validation libraries that support Standard Schema
const validateWithMultipleLibraries = (data: unknown) => {
	// Effect validation
	const effectResult = Schema.decodeUnknownEither(ProductSchema)(data);

	// Standard Schema validation (can be used with other libraries)
	const standardResult = productStandardSchema.validate(data);

	return {
		effect: Either.isRight(effectResult),
		standard: standardResult.success,
		// Both should agree on validation outcome
		consistent: Either.isRight(effectResult) === standardResult.success,
	};
};
```

#### Complex Schema Conversion

```typescript
const OrderSchema = Schema.Struct({
	orderId: Schema.String,
	customer: Schema.Struct({
		id: Schema.String.pipe(Schema.uuid()),
		name: Schema.NonEmptyString,
		email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)),
	}),
	items: Schema.Array(
		Schema.Struct({
			productId: Schema.String.pipe(Schema.uuid()),
			quantity: Schema.Number.pipe(Schema.int(), Schema.positive()),
			unitPrice: Schema.Number.pipe(Schema.positive()),
		})
	).pipe(Schema.minItems(1)),
	status: Schema.Literal("pending", "processing", "shipped", "delivered"),
	totalAmount: Schema.Number.pipe(Schema.positive()),
	createdAt: Schema.Date,
});

const orderStandardSchema = StandardSchema.make(OrderSchema);

// Validate complex nested structure
const sampleOrder = {
	orderId: "ORD-001",
	customer: {
		id: "550e8400-e29b-41d4-a716-446655440000",
		name: "John Doe",
		email: "john@example.com",
	},
	items: [
		{
			productId: "550e8400-e29b-41d4-a716-446655440001",
			quantity: 2,
			unitPrice: 29.99,
		},
	],
	status: "pending",
	totalAmount: 59.98,
	createdAt: new Date(),
};

const result = orderStandardSchema.validate(sampleOrder);
console.log("Order validation:", result.success);
```

#### Integration with Form Libraries

```typescript
// Form validation using Standard Schema
const UserRegistrationSchema = Schema.Struct({
	username: Schema.String.pipe(
		Schema.minLength(3),
		Schema.maxLength(20),
		Schema.pattern(/^[a-zA-Z0-9_]+$/)
	),
	email: Schema.String.pipe(Schema.pattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)),
	password: Schema.String.pipe(
		Schema.minLength(8),
		Schema.pattern(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/)
	),
	confirmPassword: Schema.String,
	acceptTerms: Schema.Boolean.pipe(
		Schema.filter((accepted) => accepted === true, {
			message: () => "You must accept the terms and conditions",
		})
	),
}).pipe(
	Schema.filter((data) => data.password === data.confirmPassword, {
		message: () => "Passwords do not match",
	})
);

const registrationStandardSchema = StandardSchema.make(UserRegistrationSchema);

// Generic form validation function that works with Standard Schema
const createFormValidator = (standardSchema: any) => {
	return {
		validate: (formData: Record<string, any>) => {
			const result = standardSchema.validate(formData);

			if (result.success) {
				return { isValid: true, data: result.data, errors: {} };
			}

			// Convert Standard Schema issues to form-friendly format
			const errors: Record<string, string> = {};
			result.issues.forEach((issue: any) => {
				const path = issue.path?.join(".") || "root";
				errors[path] = issue.message;
			});

			return { isValid: false, data: null, errors };
		},
	};
};

const formValidator = createFormValidator(registrationStandardSchema);
```

#### API Integration Example

```typescript
// REST API endpoint with Standard Schema validation
const ApiResponseSchema = Schema.Struct({
	success: Schema.Boolean,
	data: Schema.optional(Schema.Unknown),
	error: Schema.optional(
		Schema.Struct({
			code: Schema.String,
			message: Schema.String,
			details: Schema.optional(Schema.Record(Schema.String, Schema.Unknown)),
		})
	),
	metadata: Schema.optional(
		Schema.Struct({
			timestamp: Schema.Date,
			requestId: Schema.String,
			version: Schema.String,
		})
	),
});

const apiResponseStandardSchema = StandardSchema.make(ApiResponseSchema);

// API client that validates responses
class ApiClient {
	private validateResponse(data: unknown) {
		const result = apiResponseStandardSchema.validate(data);
		if (!result.success) {
			throw new Error(`Invalid API response: ${JSON.stringify(result.issues)}`);
		}
		return result.data;
	}

	async fetchUser(id: string) {
		const response = await fetch(`/api/users/${id}`);
		const rawData = await response.json();

		// Standard Schema validation ensures response structure
		const validatedData = this.validateResponse(rawData);

		if (!validatedData.success) {
			throw new Error(validatedData.error?.message || "API request failed");
		}

		return validatedData.data;
	}
}
```

#### Testing and Development Tools

```typescript
// Test utility using Standard Schema for cross-library validation
const createSchemaTestSuite = <T>(
	effectSchema: Schema.Schema<T>,
	testCases: Array<{ input: unknown; shouldPass: boolean; description: string }>
) => {
	const standardSchema = StandardSchema.make(effectSchema);

	return testCases.map((testCase) => {
		const effectResult = Schema.decodeUnknownEither(effectSchema)(testCase.input);
		const standardResult = standardSchema.validate(testCase.input);

		const effectPassed = Either.isRight(effectResult);
		const standardPassed = standardResult.success;

		return {
			description: testCase.description,
			input: testCase.input,
			expected: testCase.shouldPass,
			effectResult: effectPassed,
			standardResult: standardPassed,
			consistent: effectPassed === standardPassed,
			passed: effectPassed === testCase.shouldPass && standardPassed === testCase.shouldPass,
		};
	});
};

// Usage
const userTestSuite = createSchemaTestSuite(PersonSchema, [
	{
		input: { name: "Alice", age: 25, email: "alice@example.com" },
		shouldPass: true,
		description: "Valid person data",
	},
	{
		input: { name: "", age: 25, email: "alice@example.com" },
		shouldPass: false,
		description: "Empty name should fail",
	},
	{
		input: { name: "Bob", age: -5, email: "bob@example.com" },
		shouldPass: false,
		description: "Negative age should fail",
	},
]);

userTestSuite.forEach((result) => {
	console.log(`${result.passed ? "✓" : "✗"} ${result.description}`);
	if (!result.consistent) {
		console.warn("  Warning: Effect and Standard Schema results differ!");
	}
});
```

#### Configuration and Environment Management

```typescript
// Configuration schema that works across different environments
const ConfigSchema = Schema.Struct({
	server: Schema.Struct({
		port: Schema.Number.pipe(Schema.between(1000, 65535)),
		host: Schema.String,
		ssl: Schema.Boolean,
	}),
	database: Schema.Struct({
		url: Schema.String,
		maxConnections: Schema.Number.pipe(Schema.positive()),
		timeout: Schema.Number.pipe(Schema.positive()),
	}),
	features: Schema.Record(Schema.String, Schema.Boolean),
	logging: Schema.Struct({
		level: Schema.Literal("debug", "info", "warn", "error"),
		format: Schema.Literal("json", "text"),
	}),
});

const configStandardSchema = StandardSchema.make(ConfigSchema);

// Environment-agnostic configuration loader
const loadConfiguration = (source: "env" | "file" | "remote", data: unknown) => {
	const result = configStandardSchema.validate(data);

	if (!result.success) {
		const errors = result.issues
			.map((issue) => `${issue.path?.join(".") || "root"}: ${issue.message}`)
			.join("\n");

		throw new Error(`Configuration validation failed (source: ${source}):\n${errors}`);
	}

	console.log(`✓ Configuration loaded successfully from ${source}`);
	return result.data;
};
```

**Standard Schema Best Practices**:

- Use Standard Schema for interoperability with multiple validation libraries
- Maintain consistency between Effect and Standard Schema validation results
- Leverage Standard Schema for form validation and API integration
- Test schemas across both Effect and Standard Schema interfaces
- Use Standard Schema for configuration validation in diverse environments
- Consider Standard Schema when building libraries that need validation flexibility

---

## Summary

The remaining Schema topics provide advanced capabilities for sophisticated data modeling and validation:

1. **Advanced Usage** - Recursive types, branded types, property signatures, and type constructors for complex data modeling
2. **Schema Annotations** - Flexible metadata system with built-in and custom annotations for enhanced documentation and behavior control
3. **Schema to Arbitrary** - Test data generation with fast-check integration and custom arbitrary logic
4. **Class APIs** - Schema-based classes combining validation with object-oriented patterns
5. **Default Constructors** - Type-safe value creation with lazy evaluation and structured default handling
6. **Effect Data Types** - Integration with Option, Either, Exit, and collection types for comprehensive data modeling
7. **Schema to Equivalence** - Structural equality comparisons with custom equivalence logic
8. **Error Formatters** - Flexible error presentation through TreeFormatter and ArrayFormatter with custom messaging
9. **Error Messages** - Comprehensive error message customization with static, dynamic, and contextual messaging
10. **Filters** - Custom validation logic beyond type checks with detailed error reporting
11. **Schema to JSON Schema** - Standard JSON Schema generation for API documentation and interoperability
12. **Schema to Pretty Printer** - Human-readable string representations with custom formatting logic
13. **Schema Projections** - Extract specific schema aspects (type, encoded, encoded-bound) for focused validation
14. **Schema to Standard Schema** - Standard Schema V1 generation for cross-library compatibility

Each topic builds upon Effect's core schema system to provide specialized functionality for different aspects of data validation, transformation, documentation, and interoperability. Together, they form a comprehensive toolkit for handling complex data requirements in TypeScript applications.

---

## Sink

Sinks are specialized constructs in Effect's streaming system designed to consume elements from streams in a controlled and flexible manner. They provide the foundation for stream processing operations, allowing you to define how stream data should be consumed, transformed, and finalized.

### Introduction - Core Concepts and Purpose

A **Sink** in Effect is a specialized function-like construct that consumes elements from a Stream. It represents the "destination" or "consumer" side of stream processing operations.

#### Type Signature

```typescript
Sink<A, In, L, E, R>;
```

Where:

- `A`: The result type produced by the sink
- `In`: The type of input elements consumed from the stream
- `L`: The type of leftover elements not consumed by the sink
- `E`: The type of errors that may occur during processing
- `R`: The type of environment/dependencies required by the sink

#### Core Characteristics

1. **Variable Consumption**: Sinks can consume zero, one, or multiple elements from a stream
2. **Error Handling**: Can encounter and handle processing errors
3. **Result Production**: Always produces a final result value
4. **Leftover Management**: Can handle remaining unconsumed elements
5. **Environment Dependencies**: May require specific environment/context to operate

#### Basic Usage Pattern

```typescript
import { Stream, Sink } from "effect";

// Create a stream
const stream = Stream.make(1, 2, 3, 4, 5);

// Create a sink that takes first 3 elements
const sink = Sink.take<number>(3);

// Run the stream through the sink
const result = Stream.run(stream, sink);
// Result: Chunk([1, 2, 3])
// Leftovers: [4, 5] (not included in result)
```

### Creating Sinks - Construction Methods and Patterns

Effect provides various methods for creating sinks, from simple constructors to complex custom implementations.

#### Basic Sink Constructors

**Element Collection Sinks**:

```typescript
// Collect first element
const headSink = Sink.head<number>();
// Type: Sink<Option<number>, number, number, never, never>

// Collect last element
const lastSink = Sink.last<number>();
// Type: Sink<Option<number>, number, never, never, never>

// Take specific number of elements
const takeSink = Sink.take<number>(3);
// Type: Sink<Chunk<number>, number, number, never, never>

// Collect all elements
const collectAllSink = Sink.collectAll<number>();
// Type: Sink<Chunk<number>, number, never, never, never>
```

**Aggregation Sinks**:

```typescript
// Count all elements
const countSink = Sink.count();
// Type: Sink<number, unknown, never, never, never>

// Sum numeric values
const sumSink = Sink.sum();
// Type: Sink<number, number, never, never, never>

// Find maximum value
const maxSink = Sink.max<number>();
// Type: Sink<Option<number>, number, never, never, never>

// Find minimum value
const minSink = Sink.min<number>();
// Type: Sink<Option<number>, number, never, never, never>
```

**Processing Sinks**:

```typescript
// Execute effect for each element
const forEachSink = Sink.forEach<number, never, never>((n) => Console.log(`Processing: ${n}`));

// Drain all elements (discard)
const drainSink = Sink.drain();
// Type: Sink<void, unknown, never, never, never>

// Measure execution time
const timedSink = Sink.timed();
// Type: Sink<Duration, unknown, never, never, never>
```

#### Special Purpose Sinks

**Immediate Result Sinks**:

```typescript
// Sink that immediately succeeds
const succeedSink = Sink.succeed(42);
// Type: Sink<42, unknown, unknown, never, never>

// Sink that immediately fails
const failSink = Sink.fail("error occurred");
// Type: Sink<never, unknown, unknown, string, never>

// Sink that runs an effect and returns result
const fromEffectSink = Sink.fromEffect(Effect.succeed("computed value"));
```

**Collection-Specific Sinks**:

```typescript
// Collect into HashSet (removes duplicates)
const setCollectorSink = Sink.collectAllToSet<number>();

// Collect into HashMap with key function
const mapCollectorSink = Sink.collectAllToMap<string, number>(
	(str) => str.length // key function
);

// Collect into custom data structure
const customCollectorSink = Sink.collectAllWith<number, number[]>(
	() => [], // initial value
	(acc, elem) => [...acc, elem * 2] // accumulator function
);
```

#### Custom Sink Creation

**Fold-based Sinks**:

```typescript
// Create custom aggregation sink
const productSink = Sink.fold<number, number>(
	1, // initial state
	(acc, curr) => acc * curr // combine function
);

// Conditional folding
const conditionalSumSink = Sink.fold<number, number>(
	0,
	(acc, curr) => (curr > 0 ? acc + curr : acc) // only sum positive numbers
);
```

### Sink Operations - Transforming and Adapting Sinks

Sink operations allow you to transform, combine, and adapt sinks to work with different data types and processing requirements.

#### Input Transformation Operations

**Mapping Input Types** (`Sink.mapInput`):

```typescript
// Transform string inputs to numbers for numeric sink
const stringSumSink = Sink.sum().pipe(Sink.mapInput((str: string) => parseInt(str, 10)));

// Usage
const stringStream = Stream.make("1", "2", "3", "4");
const result = Stream.run(stringStream, stringSumSink);
// Result: 10
```

**Bidirectional Mapping** (`Sink.dimap`):

```typescript
// Transform both input and output
const stringLengthSink = Sink.collectAll<number>().pipe(
	Sink.dimap(
		(str: string) => str.length, // input transformation
		(chunks) => chunks.reduce((a, b) => a + b, 0) // output transformation
	)
);

// Usage
const words = Stream.make("hello", "world", "effect");
const totalLength = Stream.run(words, stringLengthSink);
// Result: 16 (5 + 5 + 6)
```

**Input Filtering** (`Sink.filterInput`):

```typescript
// Only process positive numbers
const positiveSumSink = Sink.sum().pipe(Sink.filterInput((n: number) => n > 0));

const mixedNumbers = Stream.make(-1, 2, -3, 4, 5);
const positiveSum = Stream.run(mixedNumbers, positiveSumSink);
// Result: 11 (2 + 4 + 5)
```

#### Output Transformation Operations

**Mapping Results** (`Sink.map`):

```typescript
// Transform sink result
const countAsStringSink = Sink.count().pipe(Sink.map((count) => `Total items: ${count}`));

const items = Stream.make(1, 2, 3, 4, 5);
const message = Stream.run(items, countAsStringSink);
// Result: "Total items: 5"
```

**Chaining Operations** (`Sink.flatMap`):

```typescript
// Chain sink operations based on intermediate results
const conditionalProcessingSink = Sink.head<number>().pipe(
	Sink.flatMap((firstOpt) =>
		firstOpt._tag === "Some" && firstOpt.value > 0 ? Sink.sum() : Sink.succeed(0)
	)
);
```

#### Sink Combination Operations

**Alternative Sinks** (`Sink.orElse`):

```typescript
// Try first sink, fallback to second if it fails
const primarySink = Sink.head<number>().pipe(Sink.filterInput((n: number) => n > 10));

const fallbackSink = Sink.succeed(0);

const combinedSink = primarySink.pipe(Sink.orElse(() => fallbackSink));
```

**Parallel Sink Execution** (`Sink.zip`):

```typescript
// Run multiple sinks concurrently
const statsSink = Sink.zip(Sink.count(), Sink.sum(), Sink.max<number>());

const numbers = Stream.make(1, 2, 3, 4, 5);
const stats = Stream.run(numbers, statsSink);
// Result: [5, 15, Option.some(5)]
```

### Sink Concurrency - Parallel Processing Patterns

Effect's Sink system provides several patterns for concurrent and parallel processing, leveraging the fiber-based concurrency model.

#### Concurrent Sink Operations

**Parallel Sink Execution**:

```typescript
import { Stream, Sink, Effect, Fiber } from "effect";

// Process stream with multiple sinks concurrently
const concurrentAnalysis = (stream: Stream.Stream<number>) => {
	return Effect.all(
		[
			Stream.run(stream, Sink.sum()),
			Stream.run(stream, Sink.count()),
			Stream.run(stream, Sink.max<number>()),
			Stream.run(stream, Sink.min<number>()),
		],
		{ concurrency: "unbounded" }
	);
};

// Usage
const dataStream = Stream.make(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
const analysis = concurrentAnalysis(dataStream);
// Result: [55, 10, Some(10), Some(1)]
```

**Racing Sinks**:

```typescript
// First sink to complete wins
const racingSinks = Effect.race(
	Stream.run(stream, Sink.take(3)),
	Stream.run(
		stream,
		Sink.takeWhile((n: number) => n < 5)
	)
);

// Whichever completes first will be the result
```

#### Fiber-Based Concurrent Processing

**Custom Concurrent Sink**:

```typescript
const concurrentProcessingSink = <A>(
	processingEffect: (a: A) => Effect.Effect<void, never, never>
) =>
	Sink.forEach<A, never, never>((element) =>
		Effect.fork(processingEffect(element)).pipe(Effect.flatMap((fiber) => Fiber.join(fiber)))
	);

// Usage
const heavyProcessingSink = concurrentProcessingSink((n: number) =>
	Effect.delay(
		Console.log(`Processing ${n} on fiber`),
		`${n * 100}ms` // Simulate varying processing time
	)
);
```

**Bounded Concurrency Processing**:

```typescript
const boundedConcurrentSink = <A, E, R>(
	maxConcurrency: number,
	processElement: (a: A) => Effect.Effect<void, E, R>
) =>
	Sink.foldEffect<A, Chunk.Chunk<Fiber.Fiber<void, E>>>(Chunk.empty(), (fibers, element) =>
		Effect.gen(function* (_) {
			// Wait if we've reached max concurrency
			if (Chunk.size(fibers) >= maxConcurrency) {
				yield* _(Fiber.joinAll(fibers));
				return Chunk.empty();
			}

			const newFiber = yield* _(Effect.fork(processElement(element)));
			return Chunk.append(fibers, newFiber);
		})
	).pipe(
		Sink.flatMap((finalFibers) =>
			Effect.flatMap(Fiber.joinAll(finalFibers), () => Sink.succeed(void 0))
		)
	);
```

#### Stream Partitioning with Concurrent Sinks

**Partition and Process Concurrently**:

```typescript
const partitionedProcessing = <A>(
	stream: Stream.Stream<A>,
	predicate: (a: A) => boolean,
	leftSink: Sink.Sink<any, A, A, never, never>,
	rightSink: Sink.Sink<any, A, A, never, never>
) =>
	Effect.gen(function* (_) {
		const [leftStream, rightStream] = yield* _(Stream.partition(stream, predicate));

		return yield* _(
			Effect.all([Stream.run(leftStream, leftSink), Stream.run(rightStream, rightSink)], {
				concurrency: "unbounded",
			})
		);
	});

// Usage: Process even and odd numbers concurrently
const numbers = Stream.range(1, 100);
const results = partitionedProcessing(
	numbers,
	(n) => n % 2 === 0,
	Sink.sum(), // Sum even numbers
	Sink.count() // Count odd numbers
);
```

### Leftover Management - Handling Remaining Elements

Sinks can handle unconsumed elements in different ways, providing flexibility in stream processing scenarios.

#### Collecting Leftovers

**Basic Leftover Collection** (`Sink.collectLeftover`):

```typescript
// Collect both result and leftovers
const takeThreeWithLeftovers = Sink.take<number>(3).pipe(Sink.collectLeftover);

const stream = Stream.make(1, 2, 3, 4, 5, 6);
const [result, leftovers] = Stream.run(stream, takeThreeWithLeftovers);
// result: Chunk([1, 2, 3])
// leftovers: Chunk([4, 5, 6])
```

**Processing Leftovers**:

```typescript
// Process main elements and leftovers differently
const processWithLeftovers = <A>(
	mainProcessor: Sink.Sink<any, A, A, never, never>,
	leftoverProcessor: Sink.Sink<any, A, never, never, never>
) =>
	mainProcessor.pipe(
		Sink.collectLeftover,
		Sink.flatMap(([mainResult, leftovers]) =>
			Stream.run(Stream.fromChunk(leftovers), leftoverProcessor).pipe(
				Effect.map((leftoverResult) => ({ mainResult, leftoverResult }))
			)
		)
	);

// Usage
const processor = processWithLeftovers(Sink.take<number>(3), Sink.sum());

const stream = Stream.make(1, 2, 3, 4, 5);
const result = Stream.run(stream, processor);
// Result: { mainResult: [1, 2, 3], leftoverResult: 9 }
```

#### Ignoring Leftovers

**Discarding Leftovers** (`Sink.ignoreLeftover`):

```typescript
// Focus only on the sink's primary operation
const takeThreeIgnoreRest = Sink.take<number>(3).pipe(Sink.ignoreLeftover);

const stream = Stream.make(1, 2, 3, 4, 5, 6);
const result = Stream.run(stream, takeThreeIgnoreRest);
// Result: Chunk([1, 2, 3])
// Leftovers [4, 5, 6] are discarded
```

#### Conditional Leftover Handling

**Dynamic Leftover Processing**:

```typescript
const conditionalLeftoverSink = <A>(
	condition: (leftovers: Chunk.Chunk<A>) => boolean,
	leftoverSink: Sink.Sink<any, A, never, never, never>
) =>
	Sink.collectLeftover.pipe(
		Sink.flatMap(([result, leftovers]) =>
			condition(leftovers)
				? Stream.run(Stream.fromChunk(leftovers), leftoverSink).pipe(
						Effect.map((leftoverResult) => ({ result, leftoverResult }))
					)
				: Effect.succeed({ result, leftoverResult: null })
		)
	);

// Only process leftovers if there are more than 2
const smartProcessor = conditionalLeftoverSink(
	(leftovers) => Chunk.size(leftovers) > 2,
	Sink.sum()
);
```

### Common Patterns and Use Cases

#### Data Analysis Pipelines

**Statistical Analysis Sink**:

```typescript
const statisticalAnalysis = <A extends number>() =>
	Sink.fold<A, { count: number; sum: number; min: number; max: number }>(
		{ count: 0, sum: 0, min: Infinity, max: -Infinity },
		(stats, value) => ({
			count: stats.count + 1,
			sum: stats.sum + value,
			min: Math.min(stats.min, value),
			max: Math.max(stats.max, value),
		})
	).pipe(
		Sink.map((stats) => ({
			...stats,
			average: stats.count > 0 ? stats.sum / stats.count : 0,
		}))
	);

// Usage
const numbers = Stream.make(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
const stats = Stream.run(numbers, statisticalAnalysis());
// Result: { count: 10, sum: 55, min: 1, max: 10, average: 5.5 }
```

#### Batch Processing

**Batched Processing Sink**:

```typescript
const batchProcessor = <A, B, E, R>(
	batchSize: number,
	processor: (batch: Chunk.Chunk<A>) => Effect.Effect<B, E, R>
) =>
	Sink.foldChunks<A, B[]>([], batchSize, (acc, chunk) =>
		Effect.flatMap(processor(chunk), (result) => Effect.succeed([...acc, result]))
	);

// Usage: Process data in batches of 3
const batchedSum = batchProcessor(3, (batch: Chunk.Chunk<number>) =>
	Effect.succeed(Chunk.reduce(batch, 0, (a, b) => a + b))
);

const stream = Stream.make(1, 2, 3, 4, 5, 6, 7, 8, 9);
const batchResults = Stream.run(stream, batchedSum);
// Result: [6, 15, 24] (1+2+3, 4+5+6, 7+8+9)
```

#### Error Recovery

**Resilient Processing Sink**:

```typescript
const resilientSink = <A, B, E, R>(
	processor: (a: A) => Effect.Effect<B, E, R>,
	errorHandler: (error: E, element: A) => Effect.Effect<B, never, R>
) =>
	Sink.forEach<A, never, R>((element) =>
		processor(element).pipe(Effect.catchAll((error) => errorHandler(error, element)))
	);

// Usage
const safeDivisionSink = resilientSink(
	(n: number) => (n === 0 ? Effect.fail("Division by zero") : Effect.succeed(100 / n)),
	(error, element) =>
		Effect.succeed(0).pipe(Effect.tap(() => Console.log(`Error processing ${element}: ${error}`)))
);
```

### Best Practices

#### Performance Optimization

1. **Use Appropriate Sink Types**: Choose the most specific sink type for your use case
2. **Leverage Concurrency**: Use fiber-based concurrency for I/O-heavy operations
3. **Batch Processing**: Process elements in batches when dealing with large streams
4. **Resource Management**: Ensure proper cleanup in custom sinks

#### Error Handling

1. **Explicit Error Types**: Always specify error types in sink signatures
2. **Graceful Degradation**: Provide fallback behavior for failed operations
3. **Resource Cleanup**: Use `Effect.ensuring` for guaranteed cleanup
4. **Error Recovery**: Implement retry logic for transient failures

#### Type Safety

1. **Precise Type Annotations**: Use specific types rather than `any` or `unknown`
2. **Branded Types**: Use branded types for domain-specific values
3. **Effect Composition**: Compose effects properly to maintain type safety
4. **Environment Dependencies**: Explicitly declare environment requirements

#### Testing

1. **Unit Testing**: Test sinks with known input streams
2. **Property Testing**: Use Effect's testing utilities for property-based testing
3. **Error Scenarios**: Test error conditions and recovery mechanisms
4. **Performance Testing**: Benchmark concurrent vs sequential processing

---

## Stream

### Introduction - Core Concepts and Purpose

#### What is a Stream?

A `Stream<A, E, R>` is a program description that, when executed, can:

- Emit zero or more values of type `A`
- Handle potential errors of type `E`
- Operate within a context of type `R`

#### Stream vs Effect Relationship

```typescript
// Effect: Always produces exactly one result
Effect<A, E, R>; // Produces single value A

// Stream: Can produce zero to multiple results
Stream<A, E, R>; // Produces 0..∞ values of type A
```

#### Core Characteristics

- **Extension of Effect**: Streams build upon Effect's error handling and context management
- **Pull-based**: Inherent laziness and backpressure without manual buffer management
- **Chunked Processing**: Emits arrays of values for performance optimization
- **Resource Safe**: Automatic cleanup and resource management
- **Composable**: Rich set of combinators for transformation and processing

#### Stream Varieties

```typescript
import { Stream } from "effect";

// Empty Stream: No values
const emptyStream = Stream.empty;

// Single Value Stream
const oneNumberStream = Stream.succeed(3);

// Finite Stream: Limited number of values
const finiteStream = Stream.range(1, 10);

// Infinite Stream: Continuous value generation
const infiniteStream = Stream.iterate(1, (n) => n + 1);
```

#### Use Cases

Streams are ideal for:

- Processing sequences of values over time
- Replacing observables in reactive programming
- Handling node streams and AsyncIterables
- Data pipelines and ETL operations
- Real-time event processing
- Batch processing with backpressure

### Creating Streams - Construction Methods and Patterns

#### Basic Constructors

```typescript
import { Stream, Chunk, Effect, Random } from "effect";

// Create pure stream with specific values
const basicStream = Stream.make(1, 2, 3, 4, 5);

// Empty stream
const empty = Stream.empty;

// Single void value
const voidStream = Stream.void;

// Range of integers
const range = Stream.range(1, 100);

// Infinite iteration
const infinite = Stream.iterate(0, (n) => n + 1);
```

#### Success and Failure Constructors

```typescript
// Single successful value
const success = Stream.succeed(42);

// Stream that fails immediately
const failure = Stream.fail("Something went wrong");

// Stream with multiple failures
const failingStream = Stream.make(1, 2, 3).pipe(Stream.concat(Stream.fail("Error occurred")));
```

#### From Chunks and Collections

```typescript
// From single Chunk
const fromChunk = Stream.fromChunk(Chunk.make(1, 2, 3, 4));

// From multiple Chunks
const fromChunks = Stream.fromChunks(Chunk.make(1, 2, 3), Chunk.make(4, 5, 6), Chunk.make(7, 8, 9));

// From iterable
const fromIterable = Stream.fromIterable([1, 2, 3, 4, 5]);

// From async iterable
const fromAsyncIterable = Stream.fromAsyncIterable(
	(async function* () {
		yield 1;
		yield 2;
		yield 3;
	})()
);
```

#### From Effects

```typescript
// Single value from Effect
const fromEffect = Stream.fromEffect(Random.nextInt);

// Multiple values from repeated Effect
const repeated = Stream.repeatEffect(Random.nextInt);

// Effect that produces a stream
const effectToStream = Effect.succeed(Stream.make(1, 2, 3)).pipe(Stream.unwrap);
```

#### Async and Callback-Based Streams

```typescript
// From async callback (can be called multiple times)
const asyncStream = Stream.async<number, never, never>((emit) => {
	const interval = setInterval(() => {
		emit.single(Math.random());
	}, 1000);

	return Effect.sync(() => clearInterval(interval));
});

// Async with scoped resource management
const asyncScoped = Stream.asyncScoped<string, Error, never>((emit) =>
	Effect.acquireRelease(
		Effect.sync(() => {
			const ws = new WebSocket("ws://localhost:8080");
			ws.onmessage = (msg) => emit.single(msg.data);
			return ws;
		}),
		(ws) => Effect.sync(() => ws.close())
	)
);
```

#### Resourceful Stream Creation

```typescript
// Single-valued stream from scoped resource
const scoped = Stream.scoped(
	Effect.acquireRelease(Console.log("Acquiring resource"), () => Console.log("Releasing resource"))
);

// Stream with explicit acquire/release
const acquireRelease = Stream.acquireRelease(
	Effect.sync(() => new FileHandle("data.txt")),
	(handle) => Effect.sync(() => handle.close())
);

// Stream with finalizer
const withFinalizer = Stream.finalizer(Effect.sync(() => console.log("Stream completed")));
```

#### Time-Based Streams

```typescript
// Emit values at fixed intervals
const ticks = Stream.repeatWithSchedule(Effect.succeed("tick"), Schedule.fixed("1 second"));

// Emit values with delays
const delayed = Stream.make(1, 2, 3).pipe(Stream.schedule(Schedule.spaced("500 millis")));
```

### Consuming Streams - Processing and Collection Methods

#### Basic Collection Operations

```typescript
import { Stream, Effect, Console } from "effect";

const stream = Stream.make(1, 2, 3, 4, 5);

// Collect all elements into a Chunk
const collectAll = Stream.runCollect(stream);
// Result: Chunk(1, 2, 3, 4, 5)

// Process each element with side effects
const forEach = stream.pipe(Stream.runForEach((n) => Console.log(`Processing: ${n}`)));

// Collect first N elements
const takeFirst = stream.pipe(Stream.take(3), Stream.runCollect);
// Result: Chunk(1, 2, 3)
```

#### Fold Operations - Aggregation and Reduction

```typescript
// Basic fold - reduce to single value
const sum = stream.pipe(Stream.runFold(0, (acc, n) => acc + n));
// Result: 15

// Fold while condition is met
const sumUntilBig = stream.pipe(
	Stream.runFoldWhile(
		0,
		(acc) => acc < 10,
		(acc, n) => acc + n
	)
);
// Result: 10 (stops when acc >= 10)

// Fold with Effect-based accumulator
const effectfulFold = stream.pipe(Stream.runFoldEffect(0, (acc, n) => Effect.succeed(acc + n * 2)));
```

#### Sink-Based Consumption

```typescript
import { Sink } from "effect";

// Use specialized sinks
const withSink = stream.pipe(Stream.run(Sink.sum()));

// Custom sink processing
const customSink = stream.pipe(
	Stream.run(Sink.foldLeft([] as number[], (acc, n: number) => [...acc, n * 2]))
);

// Sink with leftovers handling
const sinkWithLeftovers = stream.pipe(Stream.run(Sink.take(3)));
```

#### Advanced Consumption Patterns

```typescript
// Drain stream (consume without collecting)
const drain = stream.pipe(
	Stream.tap((n) => Console.log(`Processing ${n}`)),
	Stream.runDrain
);

// Run and get last element
const lastElement = stream.pipe(Stream.runLast);
// Result: Option.some(5)

// Check if stream is empty
const isEmpty = Stream.empty.pipe(
	Stream.runCollect,
	Effect.map((chunk) => chunk.length === 0)
);

// Count elements
const count = stream.pipe(Stream.runCount);
// Result: 5
```

#### Concurrent Consumption

```typescript
// Process elements concurrently
const concurrent = stream.pipe(
	Stream.mapEffect((n) => Effect.delay(Console.log(`Processing ${n}`), "100 millis"), {
		concurrency: "unbounded",
	}),
	Stream.runDrain
);

// Parallel processing with controlled concurrency
const parallelProcessing = stream.pipe(
	Stream.mapEffect(
		(n) =>
			Effect.delay(
				Effect.sync(() => n * 2),
				`${n * 100} millis`
			),
		{ concurrency: 3 }
	),
	Stream.runCollect
);
```

### Operations - Stream Transformation and Manipulation

#### Basic Transformations

```typescript
import { Stream, Effect, Console } from "effect";

const stream = Stream.make(1, 2, 3, 4, 5);

// Map - transform each element
const doubled = stream.pipe(Stream.map((n) => n * 2));
// Result: Stream(2, 4, 6, 8, 10)

// Map to constant value
const constants = stream.pipe(Stream.as("constant"));
// Result: Stream("constant", "constant", ...)

// Effectful mapping
const effectfulMap = stream.pipe(
	Stream.mapEffect((n) => Effect.delay(Effect.succeed(n * 2), "100 millis"))
);
```

#### Filtering Operations

```typescript
// Basic filter
const evens = stream.pipe(Stream.filter((n) => n % 2 === 0));
// Result: Stream(2, 4)

// Filter with Effect
const asyncFilter = stream.pipe(Stream.filterEffect((n) => Effect.succeed(n > 2)));

// Filter map combination
const filterMap = stream.pipe(
	Stream.filterMap((n) => (n % 2 === 0 ? Option.some(n * 2) : Option.none()))
);
```

#### Taking and Dropping Elements

```typescript
// Take first N elements
const firstThree = stream.pipe(Stream.take(3));
// Result: Stream(1, 2, 3)

// Take while condition is true
const takeWhileSmall = stream.pipe(Stream.takeWhile((n) => n < 4));
// Result: Stream(1, 2, 3)

// Take until condition is true
const takeUntilBig = stream.pipe(Stream.takeUntil((n) => n > 3));
// Result: Stream(1, 2, 3, 4)

// Take from the right (last N elements)
const lastTwo = stream.pipe(Stream.takeRight(2));
// Result: Stream(4, 5)

// Drop first N elements
const skipFirst = stream.pipe(Stream.drop(2));
// Result: Stream(3, 4, 5)

// Drop while condition is true
const dropWhileSmall = stream.pipe(Stream.dropWhile((n) => n < 3));
// Result: Stream(3, 4, 5)
```

#### Tapping and Side Effects

```typescript
// Tap - run effect without changing stream
const tapped = stream.pipe(
	Stream.tap((n) => Console.log(`Processing: ${n}`)),
	Stream.map((n) => n * 2)
);

// Tap errors
const tappedErrors = stream.pipe(
	Stream.mapEffect((n) => (n === 3 ? Effect.fail("Error!") : Effect.succeed(n))),
	Stream.tapError((error) => Console.log(`Error occurred: ${error}`))
);

// Tap both values and errors
const tappedBoth = stream.pipe(
	Stream.tapBoth({
		onFailure: (error) => Console.log(`Error: ${error}`),
		onSuccess: (value) => Console.log(`Success: ${value}`),
	})
);
```

#### Stream Combination Operations

```typescript
const stream1 = Stream.make(1, 2, 3);
const stream2 = Stream.make(4, 5, 6);

// Concatenation
const concatenated = stream1.pipe(Stream.concat(stream2));
// Result: Stream(1, 2, 3, 4, 5, 6)

// Zip - combine corresponding elements
const zipped = stream1.pipe(Stream.zip(stream2));
// Result: Stream([1,4], [2,5], [3,6])

// Zip with custom combiner
const zippedWith = stream1.pipe(Stream.zipWith(stream2, (a, b) => a + b));
// Result: Stream(5, 7, 9)

// Merge - interleave elements
const merged = stream1.pipe(Stream.merge(stream2));
// Result: Stream elements from both, interleaved

// Interleave - alternate between streams
const interleaved = stream1.pipe(Stream.interleave(stream2));
// Result: Stream(1, 4, 2, 5, 3, 6)
```

#### Grouping and Partitioning

```typescript
// Group by key
const grouped = Stream.make("apple", "ant", "banana", "cherry").pipe(
	Stream.groupBy((word) => Effect.succeed(word[0]))
);

// Partition by predicate
const partitioned = stream.pipe(Stream.partition((n) => Effect.succeed(n % 2 === 0)));

// Group within time windows
const windowed = stream.pipe(Stream.groupedWithin(3, "1 second"));
```

#### Advanced Transformations

```typescript
// Scan - emit intermediate fold results
const scanned = stream.pipe(Stream.scan(0, (acc, n) => acc + n));
// Result: Stream(0, 1, 3, 6, 10, 15)

// Scan with Effect
const scanEffect = stream.pipe(Stream.scanEffect(0, (acc, n) => Effect.succeed(acc + n)));

// Changes - only emit when value changes
const changes = Stream.make(1, 1, 2, 2, 2, 3, 3).pipe(Stream.changes);
// Result: Stream(1, 2, 3)

// Distinct - remove duplicates
const distinct = Stream.make(1, 2, 2, 3, 1, 3).pipe(Stream.distinct);
// Result: Stream(1, 2, 3)
```

#### Buffering and Timing

```typescript
// Buffer elements
const buffered = stream.pipe(Stream.buffer(100));

// Debounce - emit only after quiet period
const debounced = stream.pipe(Stream.debounce("500 millis"));

// Throttle - limit emission rate
const throttled = stream.pipe(Stream.throttle(1, "1 second"));

// Add delays between elements
const delayed = stream.pipe(Stream.schedule(Schedule.spaced("100 millis")));
```

### Error Handling in Streams - Managing Failures and Recovery

#### Basic Error Recovery

```typescript
import { Stream, Effect, Option } from "effect";

const failingStream = Stream.make(1, 2, 3).pipe(
	Stream.concat(Stream.fail("Oops!")),
	Stream.concat(Stream.make(4, 5))
);

// Recover with alternative stream
const recovered = failingStream.pipe(Stream.orElse(() => Stream.make(99, 100)));
// Result: Stream(1, 2, 3, 99, 100)

// Recover with Either to distinguish sources
const recoveredEither = failingStream.pipe(
	Stream.orElseEither(() => Stream.make("backup1", "backup2"))
);
// Result: Stream(Left(1), Left(2), Left(3), Right("backup1"), Right("backup2"))
```

#### Advanced Error Handling

```typescript
// Catch all errors with detailed handling
const catchAll = failingStream.pipe(
	Stream.catchAll((error) => {
		console.log(`Caught error: ${error}`);
		return Stream.make(-1, -2);
	})
);

// Catch specific errors only
const catchSome = failingStream.pipe(
	Stream.catchSome((error) => {
		if (error === "Oops!") {
			return Option.some(Stream.make(0));
		}
		return Option.none();
	})
);

// Handle both errors and defects
const catchAllCause = failingStream.pipe(
	Stream.catchAllCause((cause) => {
		console.log(`Handling cause: ${cause}`);
		return Stream.make(-999);
	})
);
```

#### Error Cleanup and Finalization

```typescript
// Perform cleanup on error
const withCleanup = failingStream.pipe(
	Stream.onError((error) => Console.log(`Cleaning up after error: ${error}`))
);

// Ensure finalization regardless of success/failure
const withFinalization = Stream.make(1, 2, 3).pipe(
	Stream.ensuring(Console.log("Stream processing completed"))
);

// Bracket pattern for resource safety
const bracketed = Stream.bracket(
	Effect.sync(() => new FileHandle("data.txt")), // acquire
	(handle) => Stream.fromEffect(Effect.sync(() => handle.read())), // use
	(handle) => Effect.sync(() => handle.close()) // release
);
```

#### Retry Mechanisms

```typescript
// Retry with simple schedule
const retried = failingStream.pipe(Stream.retry(Schedule.recurs(3)));

// Retry with exponential backoff
const retriedWithBackoff = failingStream.pipe(
	Stream.retry(Schedule.exponential("100 millis").pipe(Schedule.compose(Schedule.recurs(5))))
);

// Retry individual elements
const elementRetry = Stream.make(1, 2, 3).pipe(
	Stream.mapEffect((n) => (n === 2 ? Effect.fail("Error on 2") : Effect.succeed(n))),
	Stream.retry(Schedule.recurs(2))
);
```

#### Timeout and Circuit Breaking

```typescript
// Timeout entire stream
const timedOut = stream.pipe(Stream.timeout("5 seconds"));

// Timeout individual elements
const elementTimeout = stream.pipe(
	Stream.mapEffect((n) => Effect.delay(Effect.succeed(n), `${n * 1000} millis`)),
	Stream.timeoutFail("2 seconds", () => "Element took too long")
);

// Circuit breaker pattern
const circuitBreaker = stream.pipe(
	Stream.mapEffect((n) =>
		Math.random() > 0.5 ? Effect.succeed(n) : Effect.fail("Random failure")
	),
	Stream.retry(Schedule.recurs(3)),
	Stream.catchAll(() => Stream.empty) // Open circuit
);
```

#### Error Transformation and Refinement

```typescript
// Map errors to different types
const mappedErrors = failingStream.pipe(Stream.mapError((error) => `Processed error: ${error}`));

// Refine error types
const refinedErrors = stream.pipe(
	Stream.mapEffect((n) => (n > 3 ? Effect.fail({ type: "TooBig", value: n }) : Effect.succeed(n))),
	Stream.catchSome((error) =>
		error.type === "TooBig" ? Option.some(Stream.succeed(3)) : Option.none()
	)
);
```

#### Supervised Error Handling

```typescript
// Handle errors at different levels
const supervized = stream.pipe(
	Stream.mapEffect((n) =>
		Effect.supervised(n === 3 ? Effect.fail("Supervised error") : Effect.succeed(n * 2))
	),
	Stream.catchAll((error) => {
		console.log(`Supervisor caught: ${error}`);
		return Stream.succeed(0);
	})
);
```

### Resourceful Streams - Resource Management and Lifecycle

#### Scoped Resource Streams

```typescript
import { Stream, Effect, Console } from "effect";

// Basic scoped resource stream
const scopedStream = Stream.scoped(
	Effect.acquireRelease(
		Console.log("Acquiring database connection").pipe(Effect.as(new DatabaseConnection())),
		(connection) =>
			Console.log("Releasing database connection").pipe(
				Effect.andThen(Effect.sync(() => connection.close()))
			)
	)
);

// Stream from scoped resource with data
const dataStream = Stream.scoped(
	Effect.acquireRelease(
		Effect.sync(() => new FileReader("large-data.txt")),
		(reader) => Effect.sync(() => reader.close())
	)
).pipe(Stream.flatMap((reader) => Stream.fromEffect(Effect.sync(() => reader.readChunk()))));
```

#### Acquire-Release Pattern

```typescript
// Explicit acquire-release for streams
const fileStream = Stream.acquireRelease(
	Effect.sync(() => {
		console.log("Opening file");
		return new FileHandle("data.txt");
	}),
	(handle) =>
		Effect.sync(() => {
			console.log("Closing file");
			handle.close();
		})
).pipe(
	Stream.flatMap((handle) =>
		Stream.repeatEffect(Effect.sync(() => handle.readLine())).pipe(
			Stream.takeUntil((line) => line === null)
		)
	)
);

// Multiple resource management
const multiResourceStream = Stream.acquireRelease(
	Effect.all([
		Effect.sync(() => new DatabaseConnection()),
		Effect.sync(() => new CacheConnection()),
		Effect.sync(() => new LoggerService()),
	]),
	([db, cache, logger]) =>
		Effect.all([
			Effect.sync(() => db.close()),
			Effect.sync(() => cache.disconnect()),
			Effect.sync(() => logger.flush()),
		])
).pipe(
	Stream.flatMap(([db, cache, logger]) =>
		Stream.make("data1", "data2", "data3").pipe(
			Stream.mapEffect((data) =>
				Effect.all([db.save(data), cache.set(data.id, data), logger.log(`Processed ${data}`)])
			)
		)
	)
);
```

#### Finalizer-Based Cleanup

```typescript
// Stream with finalizer
const streamWithFinalizer = Stream.finalizer(
	Console.log("Stream processing completed - cleaning up")
).pipe(Stream.concat(Stream.make(1, 2, 3, 4, 5)));

// Multiple finalizers
const multiFinalizerStream = Stream.make(1, 2, 3).pipe(
	Stream.concat(Stream.finalizer(Console.log("First cleanup"))),
	Stream.mapEffect((n) =>
		Effect.succeed(n * 2).pipe(Effect.tap(() => Console.log(`Processing ${n}`)))
	),
	Stream.concat(Stream.finalizer(Console.log("Second cleanup")))
);
```

#### Async Resource Streams

```typescript
// Async callback with resource management
const webSocketStream = Stream.asyncScoped<string, Error, never>((emit) =>
	Effect.acquireRelease(
		Effect.sync(() => {
			const ws = new WebSocket("ws://localhost:8080");

			ws.onopen = () => {
				console.log("WebSocket connected");
				emit.single("connected");
			};

			ws.onmessage = (event) => {
				emit.single(event.data);
			};

			ws.onerror = (error) => {
				emit.fail(new Error("WebSocket error"));
			};

			ws.onclose = () => {
				emit.end();
			};

			return ws;
		}),
		(ws) =>
			Effect.sync(() => {
				console.log("Closing WebSocket");
				ws.close();
			})
	)
);

// HTTP Server stream with resource management
const serverStream = Stream.asyncScoped<Request, Error, never>((emit) =>
	Effect.acquireRelease(
		Effect.sync(() => {
			const server = createServer((req, res) => {
				emit.single(req);
				res.end("OK");
			});

			server.listen(3000);
			console.log("Server started on port 3000");
			return server;
		}),
		(server) =>
			Effect.sync(() => {
				console.log("Shutting down server");
				server.close();
			})
	)
);
```

#### Resource Pool Management

```typescript
// Connection pool stream
const pooledStream = <A>(
	createConnection: Effect.Effect<Connection, Error, never>,
	maxConnections: number
) =>
	Stream.scoped(
		Effect.acquireRelease(
			Effect.sync(() => new ConnectionPool(createConnection, maxConnections)),
			(pool) => Effect.sync(() => pool.closeAll())
		)
	).pipe(
		Stream.flatMap((pool) =>
			Stream.repeatEffect(
				pool.withConnection((connection) =>
					Effect.sync(() => connection.query("SELECT * FROM data"))
				)
			)
		)
	);

// Usage
const databaseStream = pooledStream(
	Effect.sync(() => new DatabaseConnection("postgresql://...")),
	10
);
```

#### Supervised Resource Management

```typescript
// Supervision for resource streams
const supervisedResourceStream = Stream.supervised(
	Stream.scoped(
		Effect.acquireRelease(
			Effect.sync(() => new CriticalResource()),
			(resource) => Effect.sync(() => resource.cleanup())
		)
	).pipe(
		Stream.flatMap((resource) =>
			Stream.make(1, 2, 3, 4, 5).pipe(
				Stream.mapEffect((n) => Effect.sync(() => resource.process(n)))
			)
		)
	)
);
```

#### Layered Resource Architecture

```typescript
// Layered resource dependencies
const applicationStream = Stream.scoped(
	// Bottom layer - Infrastructure
	Effect.acquireRelease(
		Effect.sync(() => new DatabaseLayer()),
		(db) => Effect.sync(() => db.close())
	)
).pipe(
	Stream.flatMap((database) =>
		Stream.scoped(
			// Middle layer - Services
			Effect.acquireRelease(
				Effect.sync(() => new ServiceLayer(database)),
				(service) => Effect.sync(() => service.shutdown())
			)
		).pipe(
			Stream.flatMap((service) =>
				Stream.scoped(
					// Top layer - Application
					Effect.acquireRelease(
						Effect.sync(() => new ApplicationLayer(service)),
						(app) => Effect.sync(() => app.stop())
					)
				).pipe(Stream.flatMap((app) => Stream.repeatEffect(app.processNextRequest())))
			)
		)
	)
);
```

#### Error Recovery with Resource Safety

```typescript
// Resource-safe error recovery
const resilientStream = Stream.acquireRelease(
	Effect.sync(() => new ResilientResource()),
	(resource) => Effect.sync(() => resource.cleanup())
).pipe(
	Stream.flatMap((resource) =>
		Stream.make(1, 2, 3, 4, 5).pipe(
			Stream.mapEffect((n) =>
				resource.process(n).pipe(Effect.retry(Schedule.exponential("100 millis")))
			),
			Stream.catchAll((error) => {
				console.log(`Resource error: ${error}`);
				return Stream.fromEffect(resource.recover());
			})
		)
	),
	Stream.ensuring(Console.log("Ensuring resource cleanup completed"))
);
```

### Best Practices and Common Patterns

#### Performance Optimization

```typescript
// Chunked processing for better performance
const chunkedProcessing = Stream.range(1, 1000000).pipe(
	Stream.rechunk(1000), // Process in chunks of 1000
	Stream.mapEffect((chunk) => Effect.sync(() => chunk.map((n) => n * 2)))
);

// Bounded queues for backpressure
const boundedStream = Stream.fromQueue(Queue.bounded<number>(100));

// Concurrent processing with controlled resources
const controlledConcurrency = stream.pipe(
	Stream.mapEffect(
		processElement,
		{ concurrency: 5 } // Limit concurrent operations
	)
);
```

#### Error Handling Patterns

```typescript
// Comprehensive error handling strategy
const robustStream = stream.pipe(
	// 1. Retry transient failures
	Stream.retry(Schedule.exponential("100 millis").pipe(Schedule.compose(Schedule.recurs(3)))),
	// 2. Catch and log specific errors
	Stream.catchSome((error) => {
		if (error.recoverable) {
			console.log(`Recovering from: ${error}`);
			return Option.some(Stream.empty);
		}
		return Option.none();
	}),
	// 3. Final fallback
	Stream.orElse(() => Stream.succeed("fallback-value")),
	// 4. Ensure cleanup
	Stream.ensuring(Console.log("Cleanup completed"))
);
```

#### Testing Streams

```typescript
// Test stream behavior
const testStream = Stream.make(1, 2, 3, 4, 5);

// Collect and assert
const testResult = testStream.pipe(
	Stream.map((n) => n * 2),
	Stream.filter((n) => n > 4),
	Stream.runCollect
);

// Test error handling
const testError = Stream.fail("test-error").pipe(
	Stream.catchAll((error) => Stream.succeed(`caught-${error}`)),
	Stream.runCollect
);

// Test resource cleanup
const testCleanup = Stream.finalizer(
	Effect.sync(() => {
		cleanupCalled = true;
	})
).pipe(Stream.runDrain);
```

#### Integration Patterns

```typescript
// Stream to Effect conversion
const streamToEffect = stream.pipe(
	Stream.runCollect,
	Effect.map((chunk) => chunk.toReadonlyArray())
);

// Effect to Stream conversion
const effectToStream = Effect.succeed([1, 2, 3]).pipe(
	Effect.map(Stream.fromIterable),
	Stream.unwrap
);

// Sink integration
const sinkIntegration = stream.pipe(
	Stream.run(Sink.foldLeft(0, (acc: number, n: number) => acc + n))
);
```

## Summary

The Sink module in Effect provides a comprehensive system for stream processing with the following key capabilities:

1. **Introduction** - Sinks consume stream elements with typed error handling, result production, and leftover management
2. **Creating Sinks** - Rich collection of constructors from simple element collection to complex custom aggregations
3. **Sink Operations** - Powerful transformation and combination operations for input/output mapping and sink composition
4. **Sink Concurrency** - Fiber-based concurrent processing with parallel execution, racing, and bounded concurrency patterns

Together, these capabilities enable sophisticated stream processing pipelines with type safety, error handling, and high-performance concurrent execution. The sink system integrates seamlessly with Effect's broader ecosystem of fibers, effects, and functional programming patterns.
