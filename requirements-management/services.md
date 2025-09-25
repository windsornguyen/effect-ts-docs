# Services

**Purpose**: Define reusable components that provide specific functionality with type-safe dependency injection.

## Core Concepts

- Services are declared in Effect's `Requirements` type parameter
- Each service has a unique "tag" for identification
- Services must be provided before effect execution

## Defining Services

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

## Using Services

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

## Providing Services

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

## Real-World Example

```typescript
// Define services
class Database extends Context.Tag("Database")<
	Database,
	{
		readonly query: <T>(sql: string) => Effect.Effect<T[], DbError>;
		readonly transaction: <T>(
			fn: (tx: Transaction) => Effect.Effect<T, DbError>
		) => Effect.Effect<T, DbError>;
	}
>() {}

// Use in program
const program = Effect.gen(function* () {
	const db = yield* Database;
	const users = yield* db.query("SELECT * FROM users");
	return users;
});
```
