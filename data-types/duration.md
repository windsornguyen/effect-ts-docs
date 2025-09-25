# Duration

Duration represents non-negative time spans with support for various time units and operations.

## Creating Durations

```typescript
import { Duration } from "effect";

// Different time units
const milliseconds = Duration.millis(500);
const seconds = Duration.seconds(30);
const minutes = Duration.minutes(5);
const hours = Duration.hours(2);
const days = Duration.days(7);
const weeks = Duration.weeks(2);

// Infinite duration
const infinite = Duration.infinity;

// Zero duration
const zero = Duration.zero;

// From nanoseconds
const nanos = Duration.nanos(1000000n); // 1 millisecond
```

## Duration Operations

```typescript
const duration1 = Duration.minutes(30);
const duration2 = Duration.seconds(45);

// Arithmetic
const sum = Duration.sum(duration1, duration2); // 30m 45s
const times = Duration.times(duration1, 2); // 1h

// Comparisons
Duration.lessThan(duration1, duration2); // false
Duration.greaterThan(duration1, duration2); // true
Duration.lessThanOrEqualTo(duration1, duration1); // true
Duration.equals(duration1, Duration.minutes(30)); // true

// Min/max
const min = Duration.min(duration1, duration2); // 45s
const max = Duration.max(duration1, duration2); // 30m
```

## Value Retrieval and Conversion

```typescript
const duration = Duration.sum(Duration.hours(1), Duration.minutes(30), Duration.seconds(45));

// Get total in different units
const totalMillis = Duration.toMillis(duration); // 5445000
const totalSeconds = Duration.toSeconds(duration); // 5445
const totalMinutes = Duration.toMinutes(duration); // 90.75

// Safe nanoseconds (returns Option for large values)
const nanos = Duration.toNanos(duration);

// Human-readable format
const formatted = Duration.format(duration); // "1h 30m 45s"

// Components
const { hours, minutes, seconds } = Duration.decode(duration);
```

## Practical Use Cases

```typescript
// Timeout handling
const withTimeout = <A, E, R>(effect: Effect.Effect<A, E, R>, timeout: Duration.Duration) =>
	Effect.timeout(effect, timeout).pipe(
		Effect.catchTag("TimeoutException", () =>
			Effect.fail(new Error(`Operation timed out after ${Duration.format(timeout)}`))
		)
	);

// Retry with exponential backoff
const exponentialRetry = <A, E, R>(effect: Effect.Effect<A, E, R>, maxAttempts: number) =>
	effect.pipe(
		Effect.retry(
			Schedule.exponential(Duration.millis(100)).pipe(
				Schedule.compose(Schedule.recurs(maxAttempts))
			)
		)
	);

// Rate limiting
const rateLimited = <A, E, R>(effect: Effect.Effect<A, E, R>, interval: Duration.Duration) =>
	Effect.gen(function* () {
		const result = yield* effect;
		yield* Effect.sleep(interval);
		return result;
	});

// Performance measurement
const measurePerformance = <A, E, R>(effect: Effect.Effect<A, E, R>) =>
	Effect.gen(function* () {
		const start = yield* Clock.currentTimeMillis;
		const result = yield* effect;
		const end = yield* Clock.currentTimeMillis;
		const duration = Duration.millis(end - start);

		yield* Console.log(`Operation took ${Duration.format(duration)}`);
		return result;
	});
```
