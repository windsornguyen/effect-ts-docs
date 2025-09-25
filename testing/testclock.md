# TestClock

TestClock is Effect's powerful testing utility that allows precise control over time during tests without waiting for actual time to pass.

## Core Concepts

**Purpose**: Enable testing of time-dependent effects by manually controlling clock progression.

**Key Characteristics**:

- Clock time doesn't progress automatically
- Manual time advancement triggers scheduled effects
- Eliminates real-time delays in unit tests

## Basic Usage

```typescript
import { TestClock, Effect, TestServices } from "effect";

const testProgram = Effect.gen(function* () {
	// Fork a time-dependent effect
	const fiber = yield* Effect.delay("5 minutes")(Console.log("5 minutes passed!")).pipe(
		Effect.fork
	);

	// Advance time manually
	yield* TestClock.adjust("5 minutes");

	// Wait for effect to complete
	yield* Fiber.join(fiber);
}).pipe(Effect.provide(TestServices.TestServices));
```

## Key APIs

### Time Adjustment

```typescript
// Advance time by duration
yield * TestClock.adjust("10 seconds");
yield * TestClock.adjust(Duration.minutes(5));

// Set absolute time
yield * TestClock.setTime(new Date("2024-01-01"));

// Get current test time
const currentTime = yield * TestClock.currentTimeMillis;
```

## Common Testing Patterns

### Timeout Testing

```typescript
const timeoutTest = Effect.gen(function* () {
	const result = yield* Effect.sleep("2 minutes").pipe(
		Effect.timeoutTo({
			duration: "1 minute",
			onSuccess: () => "completed",
			onTimeout: () => "timed out",
		}),
		Effect.fork
	);

	// Don't advance time enough to complete
	yield* TestClock.adjust("30 seconds");
	const intermediate = yield* Fiber.poll(result);
	// Should still be running

	// Advance past timeout
	yield* TestClock.adjust("45 seconds");
	const final = yield* Fiber.join(result);
	// Should be "timed out"

	return final;
}).pipe(Effect.provide(TestServices.TestServices));
```

### Recurring Effects

```typescript
const recurringTest = Effect.gen(function* () {
	const counter = yield* Ref.make(0);

	// Start recurring effect
	const fiber = yield* Effect.gen(function* () {
		yield* Ref.update(counter, (n) => n + 1);
	}).pipe(Effect.delay("1 hour"), Effect.forever, Effect.fork);

	// Test multiple cycles
	for (let i = 0; i < 5; i++) {
		yield* TestClock.adjust("1 hour");
		const count = yield* Ref.get(counter);
		yield* Effect.sync(() => expect(count).toBe(i + 1));
	}

	yield* Fiber.interrupt(fiber);
}).pipe(Effect.provide(TestServices.TestServices));
```

### Deferred Execution

```typescript
const deferredTest = Effect.gen(function* () {
	const deferred = yield* Deferred.make<string, never>();

	// Schedule completion after delay
	const completionFiber = yield* Effect.gen(function* () {
		yield* Effect.sleep("10 seconds");
		yield* Deferred.succeed(deferred, "completed");
	}).pipe(Effect.fork);

	// Test that it's not completed yet
	const immediate = yield* Deferred.poll(deferred);
	yield* Effect.sync(() => expect(immediate).toBeNone());

	// Advance time and test completion
	yield* TestClock.adjust("10 seconds");
	const result = yield* Deferred.await(deferred);
	yield* Effect.sync(() => expect(result).toBe("completed"));
}).pipe(Effect.provide(TestServices.TestServices));
```

## Advanced Patterns

### Racing with Time

```typescript
const raceTest = Effect.gen(function* () {
	const slowTask = Effect.sleep("5 minutes").pipe(Effect.as("slow"));

	const timeout = Effect.sleep("2 minutes").pipe(Effect.as("timeout"));

	const raceFiber = yield* Effect.race(slowTask, timeout).pipe(Effect.fork);

	// Fast-forward to timeout
	yield* TestClock.adjust("2 minutes");
	const result = yield* Fiber.join(raceFiber);

	yield* Effect.sync(() => expect(result).toBe("timeout"));
}).pipe(Effect.provide(TestServices.TestServices));
```

### Schedule Testing

```typescript
const scheduleTest = Effect.gen(function* () {
	const attempts = yield* Ref.make(0);

	const retryingEffect = Effect.gen(function* () {
		yield* Ref.update(attempts, (n) => n + 1);
		const count = yield* Ref.get(attempts);
		if (count < 3) {
			return yield* Effect.fail("not ready");
		}
		return "success";
	}).pipe(Effect.retry(Schedule.spaced("1 minute")));

	const fiber = yield* Effect.fork(retryingEffect);

	// Advance through retry schedule
	yield* TestClock.adjust("1 minute"); // First retry
	yield* TestClock.adjust("1 minute"); // Second retry
	yield* TestClock.adjust("1 minute"); // Success

	const result = yield* Fiber.join(fiber);
	yield* Effect.sync(() => expect(result).toBe("success"));
}).pipe(Effect.provide(TestServices.TestServices));
```

## Best Practices

1. **Always Provide TestServices**: Include `TestServices.TestServices` layer
2. **Fork Time-Dependent Effects**: Use `Effect.fork` for concurrent time effects
3. **Strategic Time Advancement**: Advance time precisely to test exact timing
4. **Test Edge Cases**: Verify behavior at timeout boundaries
5. **Clean Up Resources**: Interrupt fibers and clean up state between tests
