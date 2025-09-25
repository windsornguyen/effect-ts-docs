# Caching

The Cache module provides a mechanism to prevent redundant work and improve performance by caching computed values.

## Key Concepts

1. **Purpose**: Prevents redundant computations for overlapping tasks
2. **Thread-Safe**: Handles concurrent access safely
3. **Composable**: Native integration with Effect ecosystem

## Creating a Cache

```typescript
import { Cache, Duration } from "effect";

const makeCache = Cache.make({
	capacity: 100, // Maximum entries
	timeToLive: Duration.minutes(5), // Optional TTL
	lookup: (
		key: string // Function to compute value
	) =>
		Effect.gen(function* () {
			// Expensive computation
			yield* Effect.sleep("2 seconds");
			return key.length;
		}),
});
```

## Core Operations

```typescript
const program = Effect.gen(function* () {
	const cache = yield* makeCache;

	// Get (compute if missing)
	const value = yield* cache.get("hello");

	// Refresh (recompute without removing old)
	yield* cache.refresh("hello");

	// Invalidate specific entry
	yield* cache.invalidate("hello");

	// Clear entire cache
	yield* cache.invalidateAll();
});
```

## Concurrent Access

- Multiple requests for same key: computes only once
- Errors propagate to all waiting fibers
- Interrupted computations allow retry

## Performance Features

- **LRU Eviction**: Least recently used entries removed first
- **Error Caching**: Failed computations also cached
- **Metrics**: Tracks hits, misses, and size

## Caching Effects

Different strategies for memoizing Effect computations.

### Memoization Methods

1. **cachedFunction**: Memoize function results by input

```typescript
const fibonacci = (n: number): Effect.Effect<number> =>
	n <= 1 ? Effect.succeed(n) : Effect.zipWith(fibonacci(n - 1), fibonacci(n - 2), (a, b) => a + b);

// Create cached version
const cachedFib = yield * Effect.cachedFunction(fibonacci);

// Use cached function
const result = yield * cachedFib(10); // Computed
const result2 = yield * cachedFib(10); // From cache
```

2. **cached**: Cache effect result indefinitely

```typescript
const expensiveConfig = Effect.gen(function* () {
	console.log("Loading configuration...");
	yield* Effect.sleep("2 seconds");
	return { apiUrl: "https://api.example.com" };
});

// Cache the result
const cachedConfig = yield * Effect.cached(expensiveConfig);

// First call computes, subsequent calls use cache
const config1 = yield * cachedConfig;
const config2 = yield * cachedConfig; // No recomputation
```

3. **cachedWithTTL**: Cache with time-to-live

```typescript
const fetchUserData = Effect.promise(() => {
	console.log("Fetching user data...");
	return fetch("/api/user").then((r) => r.json());
});

// Cache for 5 minutes
const cachedUser = yield * Effect.cachedWithTTL(fetchUserData, Duration.minutes(5));

// Use within TTL
const user1 = yield * cachedUser; // Fetches
const user2 = yield * cachedUser; // From cache

// After TTL expires
yield * TestClock.adjust(Duration.minutes(6));
const user3 = yield * cachedUser; // Fetches again
```

4. **once**: Execute effect only once

```typescript
const initialize = Effect.sync(() => {
	console.log("Initializing...");
	// One-time setup
});

const onceInit = yield * Effect.once(initialize);

// Multiple calls, single execution
yield * onceInit; // Prints "Initializing..."
yield * onceInit; // No output
yield * onceInit; // No output
```

### Invalidation Patterns

```typescript
// Manual invalidation for cachedWithTTL
const [cached, invalidate] =
	yield * Effect.cachedInvalidateWithTTL(fetchData, Duration.minutes(10));

// Use cached value
const data = yield * cached;

// Invalidate when needed
yield * invalidate;
```

## Best Practices

1. **Use `cachedFunction` for**:

   - Pure functions with repeated inputs
   - Recursive algorithms (fibonacci, factorial)
   - Database lookups by ID

2. **Use `cached` for**:

   - Application configuration
   - One-time expensive computations
   - Singleton resources

3. **Use `cachedWithTTL` for**:

   - API responses
   - Database queries with freshness requirements
   - External service data

4. **Use `once` for**:
   - Initialization tasks
   - Side effects that should run exactly once
   - Resource setup
