# Effect vs Other Libraries

## Effect vs Promise

### Key Differences

| Aspect      | Promise                      | Effect                            |
| ----------- | ---------------------------- | --------------------------------- |
| Evaluation  | Eager (runs immediately)     | Lazy (runs when executed)         |
| Execution   | One-shot                     | Multi-shot (repeatable)           |
| Type Safety | No error/dependency tracking | Explicit error & dependency types |
| Concurrency | Basic                        | Structured with interruption      |
| Synchronous | Always async                 | Sync until async needed           |

### Why Effect

- **Type-safe errors**: Know exactly what can fail
- **Dependency injection**: Track required services
- **Better composition**: Rich set of operators
- **Repeatable**: Run effects multiple times

### Migration from Promises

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

## Effect vs fp-ts

**Evolution**: fp-ts is merging with Effect (considered "fp-ts v3")

### What Effect Adds

- Built-in runtime with services (Clock, Random, Tracer)
- Fiber-based concurrency
- Resource management
- Interruption support
- Logging, metrics, tracing
- Configuration management
- Stream processing
- Dual APIs for better DX

### Key Improvements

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

## Common Myths About Effect

### Performance Myths

- ❌ "Generators are slow" - Performance similar to async/await
- ❌ "Too much overhead" - Designed for app coordination, not micro-optimizations
- ✅ Reality: Reasonable performance for production applications

### Learning Curve Myths

- ❌ "Too complex to learn" - Productive with 10-20 core functions
- ❌ "Like RxJS complexity" - Different goals, Effect focuses on type safety
- ✅ Reality: Gradual learning path, start simple

### Bundle Size Myths

- ❌ "Too large for production" - Tree-shaking friendly
- ❌ "Adds too much code" - Can reduce overall code size
- ✅ Reality: ~25k gzipped minimum, scales well

## Core Functions to Start With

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

## When to Use Effect

- Complex error handling requirements
- Need for dependency injection
- Concurrent/async coordination
- Type-safe service architectures
- Testable business logic

## When Not to Use Effect

- Simple scripts
- Performance-critical hot paths
- Teams resistant to FP concepts
