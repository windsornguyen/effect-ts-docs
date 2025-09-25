# SynchronizedRef

**Purpose**: Ref with support for effectful updates in concurrent environments.

**Key Difference**: Update functions can perform effects.

## Effectful Updates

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

## Real-World Pattern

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
