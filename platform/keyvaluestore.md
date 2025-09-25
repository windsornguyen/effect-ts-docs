# KeyValueStore

The KeyValueStore provides a type-safe, effectful abstraction for key-value storage operations with multiple backend implementations and schema-based validation.

## Core Concepts

- **Unified Interface**: Consistent API across different storage backends
- **Type Safety**: Schema-based validation for complex data structures
- **Multiple Implementations**: In-memory, file system, and custom backends
- **Effect Integration**: All operations return Effects for composability

## Basic Operations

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

## Working with Binary Data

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

## Atomic Operations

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

## Schema-Based Type Safety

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

## Built-in Implementations

### In-Memory Store

```typescript
import { KeyValueStore } from "@effect/platform";

const memoryStoreProgram = program.pipe(Effect.provide(KeyValueStore.layerMemory));
```

### File System Store

```typescript
import { KeyValueStore } from "@effect/platform";

const fileStoreProgram = program.pipe(
	Effect.provide(KeyValueStore.layerFileSystem("/path/to/storage/directory"))
);
```

## Custom Key-Value Store Implementation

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

## Practical Examples

### User Session Management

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
};
```

### Configuration Cache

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

### Distributed Locking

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

## Best Practices

- Use schema-based stores for complex data structures
- Choose appropriate storage backend based on persistence needs
- Implement proper error handling for storage operations
- Use atomic operations for race-condition-sensitive updates
- Consider TTL/expiration for cache-like use cases
- Test with in-memory store for unit tests
- Handle `Option` return types appropriately
- Use binary operations for performance-critical scenarios
