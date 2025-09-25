# PubSub

PubSub is an asynchronous message hub that broadcasts messages to all subscribers, implementing the publish-subscribe pattern.

## Core Concepts

- **Publishers**: Send messages to the hub
- **Subscribers**: Receive all published messages
- **Broadcasting**: Every subscriber gets every message
- **Back-pressure**: Handles slow consumers

## Creating PubSubs

```typescript
import { PubSub, Queue } from "effect";

// Bounded PubSub (applies back-pressure)
const bounded = yield * PubSub.bounded<string>(10);

// Dropping PubSub (drops new messages when full)
const dropping = yield * PubSub.dropping<string>(10);

// Sliding PubSub (drops old messages when full)
const sliding = yield * PubSub.sliding<string>(10);

// Unbounded PubSub (no capacity limit)
const unbounded = yield * PubSub.unbounded<string>();
```

## Publishing and Subscribing

```typescript
const pubSubExample = Effect.gen(function* () {
	// Create a PubSub
	const pubsub = yield* PubSub.bounded<number>(5);

	// Create subscribers
	const sub1 = yield* PubSub.subscribe(pubsub);
	const sub2 = yield* PubSub.subscribe(pubsub);

	// Publisher fiber
	const publisher = yield* Effect.gen(function* () {
		for (let i = 0; i < 5; i++) {
			yield* PubSub.publish(pubsub, i);
			yield* Effect.sleep("100 millis");
		}
	}).pipe(Effect.fork);

	// Consumer fibers
	const consumer1 = yield* Effect.gen(function* () {
		while (true) {
			const msg = yield* Queue.take(sub1);
			yield* Console.log(`Sub1: ${msg}`);
		}
	}).pipe(Effect.fork);

	const consumer2 = yield* Effect.gen(function* () {
		while (true) {
			const msg = yield* Queue.take(sub2);
			yield* Console.log(`Sub2: ${msg}`);
		}
	}).pipe(Effect.fork);

	// Wait for publisher
	yield* Fiber.join(publisher);
});
```

## Advanced PubSub Patterns

```typescript
// Event bus implementation
class EventBus extends Context.Tag("EventBus")<
	EventBus,
	{
		readonly publish: <T>(event: Event<T>) => Effect.Effect<void>;
		readonly subscribe: <T>(eventType: string) => Effect.Effect<Queue.Dequeue<T>, never, Scope>;
	}
>() {}

const EventBusLive = Layer.effect(
	EventBus,
	Effect.gen(function* () {
		const pubsub = yield* PubSub.unbounded<Event<unknown>>();

		return {
			publish: (event) => PubSub.publish(pubsub, event),

			subscribe: (eventType) =>
				Effect.gen(function* () {
					const subscription = yield* PubSub.subscribe(pubsub);
					const filtered = yield* Queue.unbounded<any>();

					// Filter events by type
					yield* subscription.pipe(
						Queue.takeAll,
						Effect.map((chunk) => chunk.filter((e) => e.type === eventType)),
						Effect.flatMap((events) => Queue.offerAll(filtered, events)),
						Effect.forever,
						Effect.fork
					);

					return filtered;
				}),
		};
	})
);
```

## PubSub Strategies

```typescript
// Sliding window for real-time data
const realTimeData = yield * PubSub.sliding<MarketData>(100);

// Dropping for lossy streaming
const videoStream = yield * PubSub.dropping<VideoFrame>(30);

// Bounded for reliable messaging
const messageQueue = yield * PubSub.bounded<Message>(1000);

// Custom strategy
const customPubSub =
	yield * PubSub.make<string>(Queue.bounded(10), (queue) => Queue.sliding(queue, 5));
```
