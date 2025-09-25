# Effect Quick Reference

## Most Common Patterns

### Creating Effects

```typescript
// Success
Effect.succeed(42);

// Failure
Effect.fail("error");

// From sync code
Effect.sync(() => console.log("hello"));

// From async code
Effect.promise(() => fetch("/api"));
Effect.tryPromise(() => fetch("/api"));

// Try/catch
Effect.try(() => JSON.parse(str));
```

### Running Effects

```typescript
// Most common
Effect.runPromise(effect); // Returns Promise
Effect.runFork(effect); // Returns Fiber

// Others
Effect.runSync(effect); // Sync only
Effect.runPromiseExit(effect); // Promise<Exit>
```

### Generators (async/await style)

```typescript
const program = Effect.gen(function* () {
	const user = yield* getUser(id);
	const posts = yield* getPosts(user.id);
	return { user, posts };
});
```

### Error Handling

```typescript
// Catch all errors
effect.pipe(Effect.catchAll((error) => Effect.succeed(fallback)));

// Catch specific tag
effect.pipe(Effect.catchTag("NetworkError", () => Effect.succeed("offline")));

// Retry
Effect.retry(effect, { times: 3 });

// Fallback
effect.pipe(Effect.orElse(() => backupEffect));
```

### Services & Layers

```typescript
// Define service
class Database extends Context.Tag("Database")<
	Database,
	{
		readonly query: (sql: string) => Effect.Effect<any[], DbError>;
	}
>() {}

// Create layer
const DatabaseLive = Layer.effect(
	Database,
	Effect.succeed({
		query: (sql) =>
			Effect.tryPromise({
				try: () => db.query(sql),
				catch: (e) => new DbError(e),
			}),
	})
);

// Use service
const program = Effect.gen(function* () {
	const db = yield* Database;
	return yield* db.query("SELECT * FROM users");
});

// Provide layer
Effect.runPromise(Effect.provide(program, DatabaseLive));
```

### Schema Validation

```typescript
import * as S from "@effect/schema/Schema";

// Define schema
const User = S.Struct({
	id: S.Number,
	name: S.String,
	email: S.String.pipe(S.pattern(/.+@.+/)),
});

// Parse data
const parseUser = S.decodeUnknown(User);
const user = parseUser({ id: 1, name: "John", email: "john@example.com" });

// Extract type
type User = S.Schema.Type<typeof User>;
```

### Concurrency

```typescript
// Run in parallel
Effect.all([task1, task2, task3], {
	concurrency: "unbounded",
});

// Race
Effect.race(task1, task2);

// Fork fiber
const fiber = yield * Effect.fork(longTask);
const result = yield * Fiber.join(fiber);
```

### Option & Either

```typescript
// Option
Option.some(42);
Option.none();
Option.fromNullable(value);
Option.getOrElse(option, () => 0);

// Either
Either.right(42);
Either.left("error");
Either.match(either, {
	onLeft: (e) => `Error: ${e}`,
	onRight: (v) => `Success: ${v}`,
});
```

### HttpClient (@effect/platform)

```typescript
import { FetchHttpClient, HttpClient } from "@effect/platform";

const client = HttpClient.HttpClient.pipe(
	HttpClient.mapRequest((req) => HttpClientRequest.prependUrl(req, "/api"))
);

const program = Effect.gen(function* () {
	const response = yield* client.get("/users");
	return yield* HttpClientResponse.json(response);
});

// Provide FetchHttpClient layer
Effect.provide(program, FetchHttpClient.layer);
```

### Common Error Types

```typescript
import { Data } from "effect";

// Tagged error
class NetworkError extends Data.TaggedError("NetworkError")<{
	status: number;
	message: string;
}> {}

// Use in effect
Effect.fail(
	new NetworkError({
		status: 500,
		message: "Server error",
	})
);
```

### Config

```typescript
// Read config
const program = Effect.gen(function* () {
	const port = yield* Config.number("PORT").pipe(Config.withDefault(3000));
	const apiKey = yield* Config.redacted("API_KEY");
	return { port, apiKey };
});
```

### Ref (Mutable State)

```typescript
const program = Effect.gen(function* () {
	const count = yield* Ref.make(0);
	yield* Ref.update(count, (n) => n + 1);
	return yield* Ref.get(count);
});
```

## Common Conversions

```typescript
// Promise -> Effect
Effect.tryPromise(() => fetch("/api"));

// Option -> Effect
Option.match(option, {
	onNone: () => Effect.fail("not found"),
	onSome: (value) => Effect.succeed(value),
});

// Either -> Effect
Either.match(either, {
	onLeft: (e) => Effect.fail(e),
	onRight: (v) => Effect.succeed(v),
});

// Effect -> Promise
Effect.runPromise(effect);
```

## tsconfig.json Settings

```json
{
	"compilerOptions": {
		"target": "ES2022",
		"downlevelIteration": true,
		"esModuleInterop": true,
		"strict": true
	}
}
```
