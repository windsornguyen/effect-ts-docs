# Ref

**Purpose**: Mutable reference for managing state in concurrent applications.

## Core Concepts

- Thread-safe mutable state container
- All operations are effectful
- Safe for concurrent access
- Immutable update patterns

## Basic Operations

```typescript
import { Ref } from "effect"

// Create
const counterRef = yield* Ref.make(0)

// Read
const value = yield* Ref.get(counterRef)

// Write
yield* Ref.set(counterRef, 10)

// Update
yield* Ref.update(counterRef, n => n + 1)

// Update and get old value
const old = yield* Ref.getAndUpdate(counterRef, n => n * 2)

// Update and get new value
const new = yield* Ref.updateAndGet(counterRef, n => n * 2)

// Modify with computation
const [oldVal, result] = yield* Ref.modify(counterRef, n => [n * 2, n])
```

## Service Pattern

```typescript
// Define state as service
class CounterState extends Context.Tag("CounterState")<CounterState, Ref.Ref<number>>() {}

// Create layer
const CounterStateLive = Layer.effect(CounterState, Ref.make(0));

// Use in program
const increment = Effect.gen(function* () {
	const counter = yield* CounterState;
	yield* Ref.update(counter, (n) => n + 1);
});
```

## Concurrent Example

```typescript
const sharedCounter = Effect.gen(function* () {
	const ref = yield* Ref.make(0);

	// Launch 100 concurrent increments
	yield* Effect.all(
		Array.from({ length: 100 }, () => Ref.update(ref, (n) => n + 1)),
		{ concurrency: "unbounded" }
	);

	return yield* Ref.get(ref); // Always 100
});
```
