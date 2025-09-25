# Semaphore

A Semaphore manages concurrent access to shared resources by controlling the number of permits available.

## Core Concept

```typescript
// Semaphore with n permits = n concurrent operations allowed
const semaphore = yield * Effect.makeSemaphore(3);
```

## Basic Usage

```typescript
const semaphoreExample = Effect.gen(function* () {
	// Create semaphore with 2 permits
	const semaphore = yield* Effect.makeSemaphore(2);

	// Task that requires 1 permit
	const task = (id: number) =>
		semaphore.withPermits(1)(
			Effect.gen(function* () {
				yield* Console.log(`Task ${id} started`);
				yield* Effect.sleep("2 seconds");
				yield* Console.log(`Task ${id} completed`);
			})
		);

	// Run 5 tasks (only 2 concurrent)
	yield* Effect.all([1, 2, 3, 4, 5].map(task), { concurrency: "unbounded" });
});
```

## Variable Permits

```typescript
// Tasks requiring different permits
const resourceManager = Effect.gen(function* () {
	const semaphore = yield* Effect.makeSemaphore(10);

	// Light task (1 permit)
	const lightTask = semaphore.withPermits(1)(performLightOperation());

	// Medium task (3 permits)
	const mediumTask = semaphore.withPermits(3)(performMediumOperation());

	// Heavy task (7 permits)
	const heavyTask = semaphore.withPermits(7)(performHeavyOperation());
});
```

## Advanced Patterns

### Connection Pool

```typescript
class ConnectionPool extends Context.Tag("ConnectionPool")<
	ConnectionPool,
	{
		readonly withConnection: <A, E, R>(
			use: (conn: Connection) => Effect.Effect<A, E, R>
		) => Effect.Effect<A, E, R>;
	}
>() {}

const ConnectionPoolLive = Layer.effect(
	ConnectionPool,
	Effect.gen(function* () {
		const connections = yield* createConnections(10);
		const semaphore = yield* Effect.makeSemaphore(10);

		return {
			withConnection: (use) =>
				semaphore.withPermits(1)(
					Effect.gen(function* () {
						const conn = yield* Queue.take(connections);
						try {
							return yield* use(conn);
						} finally {
							yield* Queue.offer(connections, conn);
						}
					})
				),
		};
	})
);
```

### Rate Limiting

```typescript
const rateLimiter = Effect.gen(function* () {
	const semaphore = yield* Effect.makeSemaphore(5); // 5 requests
	const refill = yield* Effect.repeat(semaphore.releaseN(5), Schedule.fixed("1 second")).pipe(
		Effect.fork
	);

	return {
		withRateLimit: <A, E, R>(effect: Effect.Effect<A, E, R>) => semaphore.withPermits(1)(effect),
	};
});
```

## Semaphore Operations

```typescript
// Manual permit management
const manualSemaphore = Effect.gen(function* () {
	const sem = yield* Effect.makeSemaphore(3);

	// Acquire permits manually
	yield* sem.take(2);

	try {
		// Do work with 2 permits
		yield* performWork();
	} finally {
		// Release permits
		yield* sem.release(2);
	}

	// Try to acquire (non-blocking)
	const acquired = yield* sem.tryTake(1);
	if (acquired) {
		yield* Console.log("Got permit!");
		yield* sem.release(1);
	}
});
```

## Best Practices

1. **Use `withPermits`**: Automatically handles permit release
2. **Right-size permits**: Match permits to actual resource constraints
3. **Consider fairness**: First-come-first-served by default
4. **Monitor usage**: Track permit utilization for optimization
5. **Combine with metrics**: Monitor wait times and throughput
