# Introduction to Effect

Effect is a powerful TypeScript library for building robust, composable applications with advanced error handling, dependency injection, and concurrency primitives.

## What is Effect?

Effect represents a paradigm shift in how we handle complexity in TypeScript applications. Instead of dealing with scattered try-catch blocks, callback hell, and implicit dependencies, Effect provides a structured, type-safe approach to building reliable software.

## Core Philosophy

### Immutability and Purity

- **Immutable data structures** prevent accidental state mutations
- **Pure functions** make code predictable and testable
- **Side effects are explicit** and managed through the Effect system

### Type Safety

- **Compile-time guarantees** about what can succeed, fail, or require dependencies
- **Rich type system** captures errors and requirements at the type level
- **No hidden exceptions** - all errors are tracked in the type system

### Composability

- **Small, focused building blocks** that combine into complex workflows
- **Consistent APIs** across all Effect modules
- **Reusable patterns** for common application concerns

## Key Benefits

### 1. Better Error Handling

```typescript
// Traditional approach - errors can be missed
async function fetchUser(id: string): Promise<User> {
	const response = await fetch(`/api/users/${id}`);
	if (!response.ok) throw new Error("Failed"); // Easy to forget
	return response.json(); // Can also throw
}

// Effect approach - errors are explicit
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

### 2. Dependency Injection Made Simple

```typescript
// Define what your code needs
class Logger extends Context.Tag("Logger")<
	Logger,
	{ readonly log: (message: string) => Effect.Effect<void> }
>() {}

class Database extends Context.Tag("Database")<
	Database,
	{ readonly query: (sql: string) => Effect.Effect<unknown[]> }
>() {}

// Use dependencies without worrying about how they're provided
const getUsers = Effect.gen(function* () {
	const db = yield* Database;
	const logger = yield* Logger;

	yield* logger.log("Fetching users...");
	const users = yield* db.query("SELECT * FROM users");
	yield* logger.log(`Found ${users.length} users`);

	return users;
});
```

### 3. Powerful Concurrency Primitives

```typescript
// Safe concurrent execution with built-in error handling
const processItems = Effect.gen(function* () {
	const results = yield* Effect.all(
		items.map((item) => processItem(item)),
		{ concurrency: 5 } // Process 5 items at once
	);
	return results;
});

// Interruption-safe background tasks
const backgroundTask = Effect.gen(function* () {
	const fiber = yield* Effect.fork(longRunningTask);

	// Task will be interrupted if parent is interrupted
	yield* Effect.sleep("10 seconds");
	yield* Fiber.interrupt(fiber);
});
```

## Why Choose Effect?

### Compared to Raw Promises

- **Type-safe errors**: Know exactly what can fail
- **Repeatable execution**: Run effects multiple times
- **Rich composition**: Extensive set of operators
- **Resource management**: Automatic cleanup
- **Structured concurrency**: Safe parallel execution

### Compared to Other Libraries

- **Built-in runtime**: No need for external runners
- **Comprehensive ecosystem**: Everything you need in one place
- **Performance**: Optimized for production use
- **TypeScript-first**: Designed for modern TypeScript

## Common Use Cases

### 1. API Development

- Type-safe request/response handling
- Comprehensive error management
- Database connection pooling
- Authentication and authorization

### 2. Data Processing

- Stream processing pipelines
- Batch operations with error recovery
- ETL workflows
- Real-time data transformations

### 3. Microservices

- Service-to-service communication
- Circuit breakers and retries
- Distributed tracing
- Configuration management

### 4. CLI Applications

- Command execution with proper error handling
- File system operations
- Progress reporting
- Graceful shutdown

## Getting Started

The recommended learning path:

1. **Understand the Effect Type** - Learn about `Effect<Success, Error, Requirements>`
2. **Master Error Handling** - Expected vs unexpected errors, retries, fallbacks
3. **Learn Dependency Injection** - Services and layers for clean architecture
4. **Explore Concurrency** - Fibers, queues, and safe parallel execution
5. **Build Real Applications** - Put it all together with platform abstractions

## Core Concepts You'll Learn

- **Effect Type**: The foundation of all Effect programs
- **Services & Layers**: Dependency injection and application architecture
- **Error Management**: Comprehensive error handling strategies
- **Resource Management**: Safe resource acquisition and cleanup
- **Concurrency**: Fibers, queues, and parallel execution
- **Observability**: Logging, metrics, and tracing

## Effect vs fp-ts

Effect can be considered the spiritual successor to fp-ts, providing:

- Built-in runtime system
- Integrated services (Clock, Random, Tracer)
- Fiber-based concurrency
- Resource management
- Better developer experience

## Next Steps

Start with understanding [The Effect Type](effect-type.md) to grasp the fundamental building block of all Effect programs.
