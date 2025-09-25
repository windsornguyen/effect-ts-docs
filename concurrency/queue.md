# Queue

**Purpose**: Type-safe in-memory queues with back-pressure.

## Queue Types

```typescript
// Bounded - blocks when full
const bounded = yield * Queue.bounded<string>(10);

// Dropping - discards new items when full
const dropping = yield * Queue.dropping<string>(10);

// Sliding - removes old items for new
const sliding = yield * Queue.sliding<string>(10);

// Unbounded - no limit
const unbounded = yield * Queue.unbounded<string>();
```

## Core Operations

```typescript
// Add items
yield * Queue.offer(queue, item);
yield * Queue.offerAll(queue, [item1, item2]);

// Take items (blocking)
const item = yield * Queue.take(queue);
const items = yield * Queue.takeN(queue, 5);
const upTo = yield * Queue.takeUpTo(queue, 5);

// Non-blocking
const maybe = yield * Queue.poll(queue);

// Inspection
const size = yield * Queue.size(queue);
const isEmpty = yield * Queue.isEmpty(queue);
```

## Producer-Consumer Pattern

```typescript
const program = Effect.gen(function* () {
	const queue = yield* Queue.bounded<number>(100);

	// Producer
	const producer = yield* Effect.fork(
		Effect.repeat(Queue.offer(queue, Math.random()), Schedule.fixed("100 millis"))
	);

	// Consumer
	const consumer = yield* Effect.fork(
		Effect.forever(
			Effect.gen(function* () {
				const value = yield* Queue.take(queue);
				yield* processValue(value);
			})
		)
	);

	yield* Fiber.join(Effect.zip(producer, consumer));
});
```
