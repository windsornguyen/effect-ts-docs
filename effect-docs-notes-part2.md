# Effect Documentation Notes - Part 2

This document continues the comprehensive notes on Effect's features and patterns.

## Table of Contents

### Remaining Topics

- [Caching](#caching)
- [Scheduling](#scheduling)
- [Streams](#streams)
- [Testing](#testing)
- [Behavior (Equivalence & Order)](#behavior)
- [Remaining Concurrency](#remaining-concurrency)
- [Remaining Data Types](#remaining-data-types)
- [Remaining Error Management](#remaining-error-management)
- [Platform](#platform)
- [Remaining Schema](#remaining-schema)

---

## Notes by Topic

## Caching

### Cache

The Cache module provides a mechanism to prevent redundant work and improve performance by caching computed values.

#### Key Concepts

1. **Purpose**: Prevents redundant computations for overlapping tasks
2. **Thread-Safe**: Handles concurrent access safely
3. **Composable**: Native integration with Effect ecosystem

#### Creating a Cache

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

#### Core Operations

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

#### Concurrent Access

- Multiple requests for same key: computes only once
- Errors propagate to all waiting fibers
- Interrupted computations allow retry

#### Performance Features

- **LRU Eviction**: Least recently used entries removed first
- **Error Caching**: Failed computations also cached
- **Metrics**: Tracks hits, misses, and size

### Caching Effects

Different strategies for memoizing Effect computations.

#### Memoization Methods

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

#### Invalidation Patterns

```typescript
// Manual invalidation for cachedWithTTL
const [cached, invalidate] =
	yield * Effect.cachedInvalidateWithTTL(fetchData, Duration.minutes(10));

// Use cached value
const data = yield * cached;

// Invalidate when needed
yield * invalidate;
```

#### Best Practices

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

---

## AI Integration

### Introduction to Effect AI

Effect AI is an experimental set of libraries for integrating Large Language Models (LLMs) with the Effect ecosystem.

#### Core Philosophy

- **Provider-Agnostic**: Write business logic without provider-specific concerns
- **Testable**: AI workflows that can be tested like any Effect program
- **Composable**: Build complex AI interactions from simple building blocks
- **Observable**: Built-in tracing and monitoring

#### Package Structure

```typescript
// Core abstractions
import { AiLanguageModel, AiEmbeddingModel } from "@effect/ai";

// Provider implementations
import { OpenAiLanguageModel } from "@effect/ai-openai";
import { AnthropicLanguageModel } from "@effect/ai-anthropic";
```

#### Key Features

1. **Text Generation**: Generate text from prompts
2. **Embeddings**: Create vector embeddings
3. **Tool Calling**: Integrate external tools
4. **Streaming**: Stream responses in real-time
5. **Structured Output**: Type-safe response parsing

### Getting Started

#### Installation

```bash
npm install @effect/ai @effect/ai-openai effect
# or
pnpm add @effect/ai @effect/ai-openai effect
```

#### Basic Setup

```typescript
import { AiLanguageModel } from "@effect/ai";
import { OpenAiLanguageModel } from "@effect/ai-openai";
import { Effect } from "effect";

// Define AI interaction
const generateJoke = Effect.gen(function* () {
	const response = yield* AiLanguageModel.generateText({
		prompt: "Generate a dad joke about programming",
	});
	return response.text;
});

// Configure model
const Gpt4o = OpenAiLanguageModel.model("gpt-4o");

// Run with model provided
const main = generateJoke.pipe(Effect.provide(Gpt4o));

Effect.runPromise(main).then(console.log);
```

#### Provider Configuration

```typescript
// OpenAI with custom settings
const OpenAiLayer = OpenAiLanguageModel.layer({
	model: "gpt-4o",
	apiKey: process.env.OPENAI_API_KEY,
	temperature: 0.7,
	maxTokens: 1000,
});

// Anthropic configuration
const ClaudeLayer = AnthropicLanguageModel.layer({
	model: "claude-3-5-sonnet-20241022",
	apiKey: process.env.ANTHROPIC_API_KEY,
});
```

#### Service Pattern

```typescript
// Define AI service
class JokeGenerator extends Context.Tag("JokeGenerator")<
	JokeGenerator,
	{
		readonly generate: (topic: string) => Effect.Effect<string>;
	}
>() {}

// Implement service
const JokeGeneratorLive = Layer.effect(
	JokeGenerator,
	Effect.gen(function* () {
		const ai = yield* AiLanguageModel;

		return {
			generate: (topic) =>
				Effect.gen(function* () {
					const response = yield* ai.generateText({
						prompt: `Generate a funny joke about ${topic}`,
					});
					return response.text;
				}),
		};
	})
);

// Use service
const program = Effect.gen(function* () {
	const jokes = yield* JokeGenerator;
	return yield* jokes.generate("databases");
});
```

### Execution Planning

Execution planning provides resilient strategies for LLM interactions with automatic retries and fallbacks.

#### Creating Execution Plans

```typescript
import { ExecutionPlan } from "@effect/ai";

// Single model with retry
const SimplePlan = ExecutionPlan.make({
	provide: OpenAiLanguageModel.model("gpt-4o"),
	attempts: 3,
	schedule: Schedule.exponential("100 millis", 1.5),
});

// Multi-model fallback
const RobustPlan = ExecutionPlan.make(
	{
		// Try GPT-4 first
		provide: OpenAiLanguageModel.model("gpt-4o"),
		attempts: 2,
		schedule: Schedule.exponential("100 millis"),
		while: (error) => error._tag === "NetworkError",
	},
	{
		// Fallback to Claude
		provide: AnthropicLanguageModel.model("claude-3-5-sonnet"),
		attempts: 3,
		schedule: Schedule.exponential("200 millis"),
	}
);
```

#### Conditional Retry Logic

```typescript
const ConditionalPlan = ExecutionPlan.make({
	provide: modelLayer,
	attempts: 5,
	schedule: Schedule.exponential("100 millis"),
	while: (error) => {
		// Retry on specific errors
		switch (error._tag) {
			case "NetworkError":
			case "RateLimitError":
				return true;
			case "InvalidRequestError":
				return false; // Don't retry
			default:
				return true;
		}
	},
});
```

#### Using Execution Plans

```typescript
const reliableAI = Effect.gen(function* () {
	const response = yield* AiLanguageModel.generateText({
		prompt: "Complex task requiring reliability",
	}).pipe(Effect.provide(RobustPlan));
	return response.text;
});
```

### Tool Use

Tools allow LLMs to interact with external systems and perform actions.

#### Defining Tools

```typescript
import { AiTool, AiToolkit } from "@effect/ai";
import * as S from "@effect/schema/Schema";

// Define a weather tool
const GetWeather = AiTool.make("GetWeather", {
	description: "Get current weather for a location",
	parameters: {
		location: S.String.annotations({
			description: "City name or coordinates",
		}),
		units: S.optional(S.Literal("celsius", "fahrenheit"), { default: () => "celsius" }),
	},
	failure: S.Struct({
		error: S.String,
	}),
});

// Define a calculation tool
const Calculate = AiTool.make("Calculate", {
	description: "Perform mathematical calculations",
	parameters: {
		expression: S.String.annotations({
			description: "Mathematical expression to evaluate",
		}),
	},
	failure: S.Struct({
		error: S.String,
	}),
});
```

#### Implementing Tool Handlers

```typescript
// Weather service
class WeatherService extends Context.Tag("WeatherService")<
	WeatherService,
	{
		readonly getWeather: (
			location: string,
			units: string
		) => Effect.Effect<{ temp: number; description: string }>;
	}
>() {}

// Tool handlers layer
const ToolHandlers = Layer.effect(
	AiToolkit.Handlers,
	Effect.gen(function* () {
		const weather = yield* WeatherService;

		return AiToolkit.makeHandlers(
			AiTool.handler(GetWeather, (input) =>
				weather
					.getWeather(input.location, input.units)
					.pipe(Effect.mapError((e) => ({ error: String(e) })))
			),

			AiTool.handler(Calculate, (input) =>
				Effect.try({
					try: () => eval(input.expression),
					catch: (e) => ({ error: String(e) }),
				})
			)
		);
	})
);
```

#### Using Tools with LLM

```typescript
// Create toolkit
const toolkit = AiToolkit.make(GetWeather, Calculate);

// Use tools in generation
const assistantWithTools = Effect.gen(function* () {
	const response = yield* AiLanguageModel.generateText({
		prompt: "What's the weather in Paris? Also calculate 25 * 4 + 10",
		tools: toolkit,
	});

	return response.text;
}).pipe(Effect.provide(ToolHandlers), Effect.provide(OpenAiLayer));
```

#### Advanced Tool Patterns

```typescript
// Tool with Effect dependencies
const DatabaseQuery = AiTool.make("DatabaseQuery", {
	description: "Query the database",
	parameters: {
		query: S.String,
		limit: S.optional(S.Number, { default: () => 10 }),
	},
});

// Handler with database dependency
const DbToolHandler = Layer.effect(
	AiToolkit.Handlers,
	Effect.gen(function* () {
		const db = yield* Database;

		return AiToolkit.makeHandlers(
			AiTool.handler(DatabaseQuery, ({ query, limit }) =>
				db.query(query, limit).pipe(Effect.mapError((e) => ({ error: e.message })))
			)
		);
	})
).pipe(Layer.provide(DatabaseLive));
```

#### Best Practices

1. **Tool Design**:

   - Clear, specific descriptions
   - Well-documented parameters
   - Meaningful error messages
   - Single responsibility per tool

2. **Error Handling**:

   - Map domain errors to tool failures
   - Provide helpful error context
   - Consider retry strategies

3. **Security**:

   - Validate tool inputs
   - Limit tool capabilities
   - Audit tool usage
   - Implement rate limiting

4. **Testing**:
   - Mock tool handlers for tests
   - Test error scenarios
   - Verify tool selection logic

---

## Behaviour

### Equivalence

Equivalence provides a flexible way to define when two values should be considered equivalent, going beyond simple equality checks.

#### Core Concept

```typescript
import { Equivalence } from "effect";

// An Equivalence<A> is essentially:
type Equivalence<A> = (self: A, that: A) => boolean;
```

#### Built-in Equivalences

```typescript
// Primitive types
Equivalence.string("hello", "hello"); // true
Equivalence.number(42, 42); // true
Equivalence.boolean(true, true); // true

// Date comparison (by timestamp)
const date1 = new Date(2024, 0, 1);
const date2 = new Date(2024, 0, 1);
Equivalence.Date(date1, date2); // true
```

#### Creating Custom Equivalences

```typescript
interface User {
	id: number;
	name: string;
	email: string;
}

// Compare users by ID
const userById = Equivalence.mapInput(Equivalence.number, (user: User) => user.id);

// Compare users by email (case-insensitive)
const userByEmail = Equivalence.mapInput(Equivalence.string, (user: User) =>
	user.email.toLowerCase()
);

// Usage
const user1: User = { id: 1, name: "Alice", email: "alice@example.com" };
const user2: User = { id: 1, name: "Alice Smith", email: "ALICE@example.com" };

userById(user1, user2); // true (same ID)
userByEmail(user1, user2); // true (same email, case-insensitive)
```

#### Combining Equivalences

```typescript
import { Data } from "effect";

// Using Data.struct for structural equivalence
const PersonEquivalence = Equivalence.struct({
	name: Equivalence.string,
	age: Equivalence.number,
});

// Array equivalence
const numbersEquivalence = Equivalence.array(Equivalence.number);
numbersEquivalence([1, 2, 3], [1, 2, 3]); // true

// Tuple equivalence
const tupleEquivalence = Equivalence.tuple(Equivalence.string, Equivalence.number);
tupleEquivalence(["hello", 42], ["hello", 42]); // true
```

#### Advanced Patterns

```typescript
// Custom equivalence for complex objects
interface Product {
	id: string;
	price: number;
	discount?: number;
}

const productEquivalence = Equivalence.make<Product>((a, b) => {
	// Same ID
	if (a.id !== b.id) return false;

	// Compare effective price
	const priceA = a.price * (1 - (a.discount ?? 0));
	const priceB = b.price * (1 - (b.discount ?? 0));

	// Consider equivalent if prices are within 0.01
	return Math.abs(priceA - priceB) < 0.01;
});
```

#### Using with Data Structures

```typescript
import { HashSet, HashMap } from "effect";

// Create a HashSet with custom equivalence
const userSet = HashSet.empty<User>().pipe(
	HashSet.add({ id: 1, name: "Alice", email: "alice@example.com" }),
	HashSet.add({ id: 1, name: "Alice Updated", email: "alice@example.com" })
);

// Create HashMap with custom equivalence
const userMap = HashMap.empty<User, string>().pipe(
	HashMap.set({ id: 1, name: "Alice", email: "alice@example.com" }, "active")
);
```

### Order

Order provides a standardized way to compare and sort values, returning -1 (less than), 0 (equal), or 1 (greater than).

#### Core Concept

```typescript
import { Order } from "effect";

// An Order<A> is essentially:
type Order<A> = (self: A, that: A) => -1 | 0 | 1;
```

#### Built-in Orders

```typescript
// Primitive orders
Order.string("a", "b"); // -1
Order.number(5, 10); // -1
Order.bigint(10n, 10n); // 0
Order.Date(new Date(2024, 0, 1), new Date(2024, 0, 2)); // -1
```

#### Creating Custom Orders

```typescript
interface Person {
	name: string;
	age: number;
}

// Order by name
const byName = Order.mapInput(Order.string, (person: Person) => person.name);

// Order by age
const byAge = Order.mapInput(Order.number, (person: Person) => person.age);

// Usage
const people: Person[] = [
	{ name: "Charlie", age: 30 },
	{ name: "Alice", age: 25 },
	{ name: "Bob", age: 35 },
];

// Sort by name
const sortedByName = Order.array(byName)(people);
// [{ name: "Alice", age: 25 }, { name: "Bob", age: 35 }, { name: "Charlie", age: 30 }]
```

#### Combining Orders

```typescript
// Primary sort by age, secondary by name
const byAgeThenName = Order.combine(byAge, byName);

// Alternative syntax using Product
const byAgeThenNameAlt = Order.Product(byAge, byName);

// Multiple field ordering
const complexOrder = Order.struct({
	department: Order.string,
	level: Order.number,
	name: Order.string,
});
```

#### Order Operations

```typescript
const order = Order.number;

// Comparison operations
Order.lessThan(order)(5, 10); // true
Order.greaterThan(order)(10, 5); // true
Order.lessThanOrEqualTo(order)(5, 5); // true
Order.greaterThanOrEqualTo(order)(10, 10); // true

// Range checking
Order.between(order)({ minimum: 0, maximum: 10 })(5); // true
Order.between(order)({ minimum: 0, maximum: 10 })(15); // false

// Clamping values
Order.clamp(order)({ minimum: 0, maximum: 10 })(15); // 10
Order.clamp(order)({ minimum: 0, maximum: 10 })(-5); // 0

// Min/Max operations
Order.min(order)(5, 10); // 5
Order.max(order)(5, 10); // 10
```

#### Reversing Orders

```typescript
// Reverse any order
const descending = Order.reverse(Order.number);
descending(5, 10); // 1 (reversed)

// Sort in descending order
const sortDescending = Order.array(descending);
sortDescending([3, 1, 4, 1, 5]); // [5, 4, 3, 1, 1]
```

#### Advanced Sorting

```typescript
interface Employee {
	name: string;
	department: string;
	salary: number;
	startDate: Date;
}

// Complex multi-level sort
const employeeOrder = Order.combine(
	// First by department
	Order.mapInput(Order.string, (e: Employee) => e.department),
	// Then by salary (descending)
	Order.reverse(Order.mapInput(Order.number, (e: Employee) => e.salary)),
	// Finally by start date
	Order.mapInput(Order.Date, (e: Employee) => e.startDate)
);

// Sort employees
const employees: Employee[] = [
	/* ... */
];
const sorted = Order.array(employeeOrder)(employees);
```

#### Integration with Collections

```typescript
import { SortedSet } from "effect";

// Create a sorted set with custom order
const personSet = SortedSet.empty(byAge).pipe(
	SortedSet.add({ name: "Alice", age: 25 }),
	SortedSet.add({ name: "Bob", age: 30 }),
	SortedSet.add({ name: "Charlie", age: 20 })
);

// Automatically sorted by age
Array.from(personSet); // Charlie (20), Alice (25), Bob (30)
```

#### Best Practices

1. **Use mapInput for simple projections**: Extract comparison values cleanly
2. **Combine orders for multi-level sorting**: Primary, secondary, tertiary criteria
3. **Consider performance**: Complex orders may impact sorting performance
4. **Leverage built-in orders**: Reuse primitive orders when possible
5. **Document ordering logic**: Make sort criteria clear in complex cases

---

## Remaining Concurrency

### Latch

A Latch is a synchronization primitive that acts as a one-time gate for controlling fiber execution flow.

#### Core Concept

- **Closed State**: Fibers wait until the latch opens
- **Open State**: Fibers proceed immediately
- **One-Time Use**: Unlike semaphores, latches typically represent one-time events

#### Creating and Using Latches

```typescript
import { Effect, Console } from "effect";

const program = Effect.gen(function* () {
	// Create a latch (starts closed)
	const latch = yield* Effect.makeLatch();

	// Fork a fiber that waits for latch
	const fiber = yield* Console.log("Latch opened!").pipe(latch.whenOpen, Effect.fork);

	// Do some setup work
	yield* Console.log("Performing setup...");
	yield* Effect.sleep("2 seconds");

	// Open the latch
	yield* latch.open;
	yield* Console.log("Latch is now open");

	// Wait for fiber to complete
	yield* fiber.join;
});
```

#### Common Patterns

```typescript
// Configuration loading pattern
const configProgram = Effect.gen(function* () {
	const configLatch = yield* Effect.makeLatch();

	// Load configuration in background
	const configFiber = yield* Effect.gen(function* () {
		const config = yield* loadConfiguration();
		yield* ConfigService.set(config);
		yield* configLatch.open;
	}).pipe(Effect.fork);

	// Multiple services wait for config
	const server = yield* startServer().pipe(configLatch.whenOpen, Effect.fork);

	const database = yield* connectDatabase().pipe(configLatch.whenOpen, Effect.fork);

	// Wait for all services
	yield* Fiber.joinAll([configFiber, server, database]);
});
```

#### Latch Operations

```typescript
const latchExample = Effect.gen(function* () {
	const latch = yield* Effect.makeLatch();

	// Check if open
	const isOpen = yield* latch.isOpen;

	// Wait until open (blocks)
	yield* latch.await;

	// Close a latch (if supported)
	yield* latch.close;

	// Conditional execution
	yield* Effect.if(latch.isOpen, {
		onTrue: () => Console.log("Proceeding..."),
		onFalse: () => Console.log("Waiting..."),
	});
});
```

### PubSub

PubSub is an asynchronous message hub that broadcasts messages to all subscribers, implementing the publish-subscribe pattern.

#### Core Concepts

- **Publishers**: Send messages to the hub
- **Subscribers**: Receive all published messages
- **Broadcasting**: Every subscriber gets every message
- **Back-pressure**: Handles slow consumers

#### Creating PubSubs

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

#### Publishing and Subscribing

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

#### Advanced PubSub Patterns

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

#### PubSub Strategies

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

### Semaphore

A Semaphore manages concurrent access to shared resources by controlling the number of permits available.

#### Core Concept

```typescript
// Semaphore with n permits = n concurrent operations allowed
const semaphore = yield * Effect.makeSemaphore(3);
```

#### Basic Usage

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

#### Variable Permits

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

#### Advanced Patterns

```typescript
// Connection pool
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

// Rate limiting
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

#### Semaphore Operations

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

#### Best Practices

1. **Use `withPermits`**: Automatically handles permit release
2. **Right-size permits**: Match permits to actual resource constraints
3. **Consider fairness**: First-come-first-served by default
4. **Monitor usage**: Track permit utilization for optimization
5. **Combine with metrics**: Monitor wait times and throughput

---

## Remaining Data Types

### BigDecimal

BigDecimal provides arbitrary-precision decimal arithmetic to solve floating-point precision issues in JavaScript.

#### Core Concepts

- **Precision**: Represents numbers using a `BigInt` value and scale
- **Accuracy**: Prevents common floating-point rounding errors
- **Immutable**: All operations return new BigDecimal instances
- **Maximum precision**: 2^63 decimal places

#### Creating BigDecimal Instances

```typescript
import { BigDecimal } from "effect";

// From string (recommended)
const price = BigDecimal.unsafeFromString("19.99");
const safeParsing = BigDecimal.fromString("invalid"); // returns Option.none()

// From BigInt
const whole = BigDecimal.fromBigInt(123n);

// From number (use with caution due to precision)
const fromNum = BigDecimal.unsafeFromNumber(19.99);

// Explicit construction
const precise = BigDecimal.make(1999n, 2); // 19.99 (value: 1999, scale: 2)
```

#### Arithmetic Operations

```typescript
const a = BigDecimal.unsafeFromString("1.05");
const b = BigDecimal.unsafeFromString("2.10");

// Basic arithmetic
const sum = BigDecimal.sum(a, b); // 3.15
const diff = BigDecimal.subtract(a, b); // -1.05
const product = BigDecimal.multiply(a, b); // 2.205
const quotient = BigDecimal.divide(a, b); // Option<BigDecimal>

// Safe division
const safeDivision = BigDecimal.divide(a, b);
if (Option.isSome(safeDivision)) {
	console.log(BigDecimal.toString(safeDivision.value));
}

// Unsafe division (throws on error)
const unsafeDivision = BigDecimal.unsafeDivide(a, b);

// Other operations
const negated = BigDecimal.negate(a); // -1.05
const remainder = BigDecimal.remainder(a, b); // 1.05
```

#### Comparison Operations

```typescript
const x = BigDecimal.unsafeFromString("10.50");
const y = BigDecimal.unsafeFromString("10.5");

BigDecimal.lessThan(x, y); // false
BigDecimal.lessThanOrEqualTo(x, y); // true
BigDecimal.greaterThan(x, y); // false
BigDecimal.greaterThanOrEqualTo(x, y); // true

// Min/Max operations
const min = BigDecimal.min(x, y); // 10.5
const max = BigDecimal.max(x, y); // 10.5
```

#### Conversion and Display

```typescript
const decimal = BigDecimal.unsafeFromString("123.456");

// String representation
const str = BigDecimal.toString(decimal); // "123.456"

// Number conversion (may lose precision)
const num = BigDecimal.unsafeToNumber(decimal); // 123.456

// Access internal components
const value = BigDecimal.value(decimal); // 123456n
const scale = BigDecimal.scale(decimal); // 3
```

#### Use Cases and Best Practices

```typescript
// Financial calculations
const calculateTotal = (price: string, taxRate: string, quantity: number) => {
	const priceDecimal = BigDecimal.unsafeFromString(price);
	const taxDecimal = BigDecimal.unsafeFromString(taxRate);
	const quantityDecimal = BigDecimal.fromBigInt(BigInt(quantity));

	const subtotal = BigDecimal.multiply(priceDecimal, quantityDecimal);
	const tax = BigDecimal.multiply(subtotal, taxDecimal);

	return BigDecimal.sum(subtotal, tax);
};

// Currency formatting
const formatCurrency = (amount: BigDecimal, currency = "USD") => {
	const value = BigDecimal.unsafeToNumber(amount);
	return new Intl.NumberFormat("en-US", {
		style: "currency",
		currency,
	}).format(value);
};

// Percentage calculations
const calculateDiscount = (price: string, discountPercent: string) => {
	const priceDecimal = BigDecimal.unsafeFromString(price);
	const discountDecimal = BigDecimal.unsafeFromString(discountPercent);
	const hundred = BigDecimal.fromBigInt(100n);

	const discountRate = BigDecimal.divide(discountDecimal, hundred);
	if (Option.isSome(discountRate)) {
		const discountAmount = BigDecimal.multiply(priceDecimal, discountRate.value);
		return BigDecimal.subtract(priceDecimal, discountAmount);
	}
	return priceDecimal;
};
```

### Data

The Data module provides utilities for creating immutable, structurally comparable data types with automatic equality and hashing.

#### Core Constructors

```typescript
import { Data } from "effect";

// Struct - object with value-based equality
const person = Data.struct({
	name: "Alice",
	age: 30,
});

// Tuple - positional data
const coordinates = Data.tuple(10, 20);

// Array - list with structural equality
const numbers = Data.array([1, 2, 3]);

// Case - constructor with built-in equality
const Point = Data.case<{
	x: number;
	y: number;
}>();

const point1 = Point({ x: 10, y: 20 });
const point2 = Point({ x: 10, y: 20 });
console.log(Equal.equals(point1, point2)); // true
```

#### Tagged Unions

```typescript
// Simple tagged union
const Result = Data.tagged<{ _tag: "Success"; value: string } | { _tag: "Error"; error: string }>();

const success = Result("Success", { value: "Hello" });
const error = Result("Error", { error: "Failed" });

// Pattern matching
const handleResult = (result: typeof success | typeof error) => {
	switch (result._tag) {
		case "Success":
			return `Got: ${result.value}`;
		case "Error":
			return `Error: ${result.error}`;
	}
};
```

#### Class-Based Data

```typescript
// Using Data.Class for class-style data
class User extends Data.Class<{
	id: number;
	name: string;
	email: string;
}> {
	get displayName() {
		return `${this.name} (${this.email})`;
	}

	updateEmail(newEmail: string) {
		return new User({ ...this, email: newEmail });
	}
}

const user1 = new User({ id: 1, name: "Alice", email: "alice@example.com" });
const user2 = new User({ id: 1, name: "Alice", email: "alice@example.com" });

console.log(Equal.equals(user1, user2)); // true (structural equality)
console.log(user1.displayName); // "Alice (alice@example.com)"
```

#### Nested and Complex Structures

```typescript
// Nested data structures
const Company = Data.struct({
	name: "Tech Corp",
	employees: Data.array([
		Data.struct({
			id: 1,
			name: "Alice",
			department: Data.struct({
				name: "Engineering",
				budget: 1000000,
			}),
		}),
	]),
});

// Recursive data types
interface TreeNode {
	value: number;
	children: TreeNode[];
}

const TreeNode = Data.case<TreeNode>();

const tree = TreeNode({
	value: 1,
	children: [TreeNode({ value: 2, children: [] }), TreeNode({ value: 3, children: [] })],
});
```

#### Comparison Behavior

```typescript
// Shallow comparison by default
const obj1 = Data.struct({
	name: "Alice",
	address: { city: "New York" }, // Regular object
});

const obj2 = Data.struct({
	name: "Alice",
	address: { city: "New York" }, // Different object reference
});

console.log(Equal.equals(obj1, obj2)); // false (address objects differ)

// Deep comparison requires Data constructors
const obj3 = Data.struct({
	name: "Alice",
	address: Data.struct({ city: "New York" }),
});

const obj4 = Data.struct({
	name: "Alice",
	address: Data.struct({ city: "New York" }),
});

console.log(Equal.equals(obj3, obj4)); // true (deep structural equality)
```

### DateTime

DateTime provides robust, immutable date and time handling with time zone support.

#### Core Concepts

- **Immutable**: All operations return new DateTime instances
- **Time Zone Aware**: Supports both UTC and zoned DateTime
- **Type Safety**: Prevents common date manipulation errors
- **Precision**: Handles millisecond precision

#### Creating DateTime Instances

```typescript
import { DateTime } from "effect";

// From string
const utc = DateTime.unsafeMake("2024-01-01T10:00:00Z");
const safe = DateTime.make("2024-01-01T10:00:00Z"); // Returns Option

// From Date object
const fromDate = DateTime.unsafeMake(new Date());

// From milliseconds
const fromMillis = DateTime.unsafeMake(1704110400000);

// From object parts
const fromParts = DateTime.unsafeMake({
	year: 2024,
	month: 1,
	day: 1,
	hour: 10,
	minute: 0,
	second: 0,
});

// Current time (requires Clock service)
const now = yield * DateTime.now();
const unsafeNow = DateTime.unsafeNow();
```

#### Time Zone Handling

```typescript
// Create with time zone
const zoned = DateTime.unsafeMakeZoned("2024-01-01T10:00:00", {
	timeZone: "America/New_York",
});

// Convert time zones
const utcTime = DateTime.unsafeMake("2024-01-01T15:00:00Z");
const nyTime = DateTime.setTimeZone(utcTime, "America/New_York");
const tokyoTime = DateTime.setTimeZone(utcTime, "Asia/Tokyo");

// Named time zones
const timeZones = ["UTC", "America/New_York", "Europe/London", "Asia/Tokyo", "Australia/Sydney"];

// Offset time zones
const offsetTime = DateTime.unsafeMake("2024-01-01T10:00:00+05:30");
```

#### DateTime Operations

```typescript
const baseTime = DateTime.unsafeMake("2024-01-01T10:00:00Z");

// Add/subtract time
const later = DateTime.add(baseTime, Duration.hours(2)); // 12:00:00
const earlier = DateTime.subtract(baseTime, Duration.minutes(30)); // 09:30:00

// Start/end of periods
const startOfDay = DateTime.startOfDay(baseTime); // 00:00:00
const endOfDay = DateTime.endOfDay(baseTime); // 23:59:59.999
const startOfMonth = DateTime.startOfMonth(baseTime); // 2024-01-01T00:00:00
const endOfYear = DateTime.endOfYear(baseTime); // 2024-12-31T23:59:59.999

// Comparisons
const time1 = DateTime.unsafeMake("2024-01-01T10:00:00Z");
const time2 = DateTime.unsafeMake("2024-01-01T15:00:00Z");

DateTime.lessThan(time1, time2); // true
DateTime.greaterThan(time1, time2); // false
DateTime.equals(time1, time1); // true

// Distance between times
const diff = DateTime.distance(time1, time2); // Duration
```

#### Formatting and Parsing

```typescript
const dateTime = DateTime.unsafeMake("2024-01-15T14:30:00Z");

// ISO strings
const iso = DateTime.toISOString(dateTime); // "2024-01-15T14:30:00.000Z"

// Format with Intl.DateTimeFormat
const formatted = DateTime.format(dateTime, {
	weekday: "long",
	year: "numeric",
	month: "long",
	day: "numeric",
	hour: "2-digit",
	minute: "2-digit",
});

// Custom format patterns
const custom = DateTime.formatCustom(dateTime, "YYYY-MM-DD HH:mm:ss");

// Extract components
const year = DateTime.getYear(dateTime); // 2024
const month = DateTime.getMonth(dateTime); // 1
const day = DateTime.getDay(dateTime); // 15
const hour = DateTime.getHour(dateTime); // 14
```

#### Practical Examples

```typescript
// Business hours checker
const isBusinessHours = (dateTime: DateTime.DateTime) => {
	const hour = DateTime.getHour(dateTime);
	const day = DateTime.getDayOfWeek(dateTime);

	return day >= 1 && day <= 5 && hour >= 9 && hour < 17;
};

// Meeting scheduler
const scheduleMeeting = (
	startTime: DateTime.DateTime,
	durationMinutes: number,
	timeZone: string
) => {
	const localStart = DateTime.setTimeZone(startTime, timeZone);
	const localEnd = DateTime.add(localStart, Duration.minutes(durationMinutes));

	return {
		start: localStart,
		end: localEnd,
		duration: Duration.minutes(durationMinutes),
	};
};

// Age calculation
const calculateAge = (birthDate: DateTime.DateTime) => {
	const now = DateTime.unsafeNow();
	const diff = DateTime.distance(birthDate, now);
	return Math.floor(Duration.toMillis(diff) / (1000 * 60 * 60 * 24 * 365.25));
};
```

### Duration

Duration represents non-negative time spans with support for various time units and operations.

#### Creating Durations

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

#### Duration Operations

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

#### Value Retrieval and Conversion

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

#### Practical Use Cases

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

### Exit

Exit represents the result of running an Effect workflow, providing rich error information beyond simple success/failure.

#### Core Concepts

- **Success**: Contains a successful value of type `A`
- **Failure**: Contains a detailed `Cause` of type `E`
- **Rich Error Context**: Captures interruptions, defects, and composite errors
- **Pattern Matching**: Type-safe result handling

#### Creating Exit Values

```typescript
import { Exit, Cause } from "effect";

// Successful exit
const success = Exit.succeed(42);
const successString = Exit.succeed("Hello, World!");

// Failed exit with simple error
const failure = Exit.fail("Something went wrong");

// Failed exit with detailed cause
const failureWithCause = Exit.failCause(Cause.fail("Database connection failed"));

// Exit from interruption
const interrupted = Exit.interrupt(FiberId.make(1, 0));

// Exit from defect (unexpected error)
const defect = Exit.die(new Error("Unexpected runtime error"));
```

#### Pattern Matching

```typescript
const handleExit = <A, E>(exit: Exit.Exit<A, E>) =>
	Exit.match(exit, {
		onFailure: (cause) => {
			console.error(`Failed: ${Cause.pretty(cause)}`);
			return "Error occurred";
		},
		onSuccess: (value) => {
			console.log(`Succeeded with: ${value}`);
			return value;
		},
	});

// Alternative pattern matching
const processExit = <A, E>(exit: Exit.Exit<A, E>) => {
	if (Exit.isSuccess(exit)) {
		return `Success: ${exit.value}`;
	} else {
		return `Failure: ${Cause.pretty(exit.cause)}`;
	}
};
```

#### Exit Operations

```typescript
// Transform success values
const mappedExit = Exit.map(Exit.succeed(10), (n) => n * 2); // Exit.succeed(20)

// Transform failure causes
const mappedFailure = Exit.mapError(Exit.fail("error"), (msg) => `Transformed: ${msg}`);

// Flat mapping
const flatMapped = Exit.flatMap(Exit.succeed(5), (n) =>
	n > 0 ? Exit.succeed(n * 2) : Exit.fail("Non-positive")
);

// Combining exits
const exit1 = Exit.succeed(10);
const exit2 = Exit.succeed(20);
const combined = Exit.zipWith(exit1, exit2, (a, b) => a + b); // Exit.succeed(30)
```

#### Working with Effect Results

```typescript
// Convert Effect to Exit
const effectToExit = <A, E, R>(effect: Effect.Effect<A, E, R>) => Effect.exit(effect);

// Example usage
const program = Effect.gen(function* () {
	const result = yield* Effect.tryPromise({
		try: () => fetch("/api/data").then((r) => r.json()),
		catch: (error) => new Error(`Fetch failed: ${error}`),
	});

	return result;
});

const handleResult = Effect.gen(function* () {
	const exit = yield* Effect.exit(program);

	return Exit.match(exit, {
		onFailure: (cause) => {
			// Log detailed error information
			yield * Effect.logError(`Request failed: ${Cause.pretty(cause)}`);
			return { success: false, error: Cause.pretty(cause) };
		},
		onSuccess: (data) => {
			yield * Effect.logInfo("Request succeeded");
			return { success: true, data };
		},
	});
});
```

#### Advanced Exit Analysis

```typescript
// Analyze failure causes
const analyzeCause = (cause: Cause.Cause<unknown>) => {
	if (Cause.isFailType(cause)) {
		return `Business logic error: ${cause.error}`;
	} else if (Cause.isDieType(cause)) {
		return `Unexpected defect: ${cause.defect}`;
	} else if (Cause.isInterruptType(cause)) {
		return `Interrupted by fiber: ${FiberId.threadName(cause.fiberId)}`;
	} else if (Cause.isSequentialType(cause) || Cause.isParallelType(cause)) {
		return `Composite error with multiple causes`;
	}
	return "Unknown error type";
};

// Custom exit handling service
class ExitHandler extends Context.Tag("ExitHandler")<
	ExitHandler,
	{
		readonly handle: <A, E>(exit: Exit.Exit<A, E>) => Effect.Effect<void>;
	}
>() {}

const ExitHandlerLive = Layer.succeed(ExitHandler, {
	handle: (exit) =>
		Exit.match(exit, {
			onFailure: (cause) =>
				Effect.gen(function* () {
					yield* Effect.logError(analyzeCause(cause));

					// Send to monitoring service
					yield* Effect.tryPromise(() =>
						fetch("/api/errors", {
							method: "POST",
							body: JSON.stringify({
								error: Cause.pretty(cause),
								timestamp: new Date().toISOString(),
							}),
						})
					).pipe(Effect.ignore);
				}),
			onSuccess: () => Effect.void,
		}),
});
```

### HashSet

HashSet provides an immutable, hash-based set data structure with fast membership operations and seamless Effect ecosystem integration.

#### Core Concepts

- **Immutable**: All operations return new HashSet instances
- **Fast Operations**: O(1) average for add, remove, has operations
- **Effect Integration**: Implements Iterable, Equal, Pipeable traits
- **Structural Equality**: Uses hashing for efficient comparisons

#### Creating HashSets

```typescript
import { HashSet } from "effect";

// Empty set
const empty = HashSet.empty<number>();

// Set with initial values
const numbers = HashSet.make(1, 2, 3, 4, 5);
const strings = HashSet.make("apple", "banana", "cherry");

// From array
const fromArray = HashSet.fromIterable([10, 20, 30, 20]); // {10, 20, 30}
```

#### Basic Operations

```typescript
const set = HashSet.make(1, 2, 3);

// Add elements
const withFour = HashSet.add(set, 4); // {1, 2, 3, 4}
const withFive = set.pipe(HashSet.add(5)); // Pipeable API

// Remove elements
const withoutTwo = HashSet.remove(set, 2); // {1, 3}

// Toggle (add if absent, remove if present)
const toggled = HashSet.toggle(set, 2); // {1, 3} (removed)
const toggledAgain = HashSet.toggle(toggled, 2); // {1, 2, 3} (added back)

// Check membership
const hasTwo = HashSet.has(set, 2); // true
const hasZero = HashSet.has(set, 0); // false

// Size
const size = HashSet.size(set); // 3
```

#### Set Operations

```typescript
const set1 = HashSet.make(1, 2, 3, 4);
const set2 = HashSet.make(3, 4, 5, 6);

// Union (all elements from both sets)
const union = HashSet.union(set1, set2); // {1, 2, 3, 4, 5, 6}

// Intersection (common elements)
const intersection = HashSet.intersection(set1, set2); // {3, 4}

// Difference (elements in first but not second)
const difference = HashSet.difference(set1, set2); // {1, 2}

// Symmetric difference (elements in either but not both)
const symDiff = HashSet.difference(HashSet.union(set1, set2), HashSet.intersection(set1, set2)); // {1, 2, 5, 6}
```

#### Transformation Methods

```typescript
const numbers = HashSet.make(1, 2, 3, 4, 5);

// Filter elements
const evens = HashSet.filter(numbers, (n) => n % 2 === 0); // {2, 4}

// Map over elements
const doubled = HashSet.map(numbers, (n) => n * 2); // {2, 4, 6, 8, 10}

// Filter with type refinement
const isString = (x: unknown): x is string => typeof x === "string";
const mixed = HashSet.make(1, "hello", 2, "world", 3);
const strings = HashSet.filter(mixed, isString); // {"hello", "world"}
```

#### Conversion Methods

```typescript
const set = HashSet.make("c", "a", "b");

// To array
const array = HashSet.toArray(set); // ["c", "a", "b"] (insertion order)

// To values (IterableIterator)
const values = HashSet.values(set);
for (const value of values) {
	console.log(value);
}

// Integration with Array methods
const sorted = HashSet.toArray(set).sort(); // ["a", "b", "c"]
```

#### Efficient Mutations

```typescript
// For multiple operations, use mutation context
const result = HashSet.mutate(HashSet.empty<number>(), (mutable) => {
	for (let i = 0; i < 1000; i++) {
		HashSet.add(mutable, i);
	}

	// Remove even numbers
	for (let i = 0; i < 1000; i += 2) {
		HashSet.remove(mutable, i);
	}
});

// Manual mutation management
const buildLargeSet = () => {
	const mutable = HashSet.beginMutation(HashSet.empty<string>());

	try {
		// Perform many operations efficiently
		for (let i = 0; i < 10000; i++) {
			HashSet.add(mutable, `item-${i}`);
		}

		return HashSet.endMutation(mutable);
	} catch (error) {
		// Cleanup on error
		HashSet.endMutation(mutable);
		throw error;
	}
};
```

#### Advanced Patterns

```typescript
// Set-based caching
class SetCache<T> {
	private cache = HashSet.empty<T>();

	add(item: T): void {
		this.cache = HashSet.add(this.cache, item);
	}

	has(item: T): boolean {
		return HashSet.has(this.cache, item);
	}

	remove(item: T): void {
		this.cache = HashSet.remove(this.cache, item);
	}

	clear(): void {
		this.cache = HashSet.empty();
	}

	toArray(): T[] {
		return HashSet.toArray(this.cache);
	}
}

// Unique visitor tracking
const trackUniqueVisitors = () => {
	let visitors = HashSet.empty<string>();

	return {
		visit: (userId: string) => {
			const wasNew = !HashSet.has(visitors, userId);
			visitors = HashSet.add(visitors, userId);
			return wasNew;
		},

		getUniqueCount: () => HashSet.size(visitors),

		getAllVisitors: () => HashSet.toArray(visitors),
	};
};

// Permission checking
interface Permission {
	resource: string;
	action: string;
}

const checkPermissions = (
	userPermissions: HashSet.HashSet<Permission>,
	requiredPermissions: Permission[]
) => {
	const required = HashSet.fromIterable(requiredPermissions);
	const intersection = HashSet.intersection(userPermissions, required);

	return HashSet.size(intersection) === HashSet.size(required);
};
```

### Redacted

Redacted provides secure handling of sensitive information by preventing accidental exposure in logs, error messages, or debugging output.

#### Core Concepts

- **Security**: Prevents sensitive values from being accidentally logged
- **Controlled Access**: Explicit methods to retrieve sensitive data
- **Memory Safety**: Provides methods to securely wipe sensitive data
- **Equality**: Supports comparing sensitive values without exposure

#### Creating Redacted Values

```typescript
import { Redacted, Equal } from "effect";

// Create redacted values
const apiKey = Redacted.make("sk-1234567890abcdef");
const password = Redacted.make("super-secret-password");
const token = Redacted.make("eyJhbGciOiJIUzI1NiIs...");

// Redacted values are opaque
console.log(apiKey); // Shows <redacted> instead of actual value
console.log(password.toString()); // Also shows <redacted>
```

#### Accessing Redacted Values

```typescript
// Get the actual value (use sparingly)
const actualKey = Redacted.value(apiKey); // "sk-1234567890abcdef"

// Use in secure contexts
const makeAuthenticatedRequest = (url: string, token: Redacted.Redacted<string>) =>
	Effect.tryPromise(() =>
		fetch(url, {
			headers: {
				Authorization: `Bearer ${Redacted.value(token)}`,
			},
		})
	);
```

#### Secure Comparisons

```typescript
// Compare redacted values without exposing content
const stringEquivalence = Redacted.getEquivalence(Equal.string);

const token1 = Redacted.make("same-token");
const token2 = Redacted.make("same-token");
const token3 = Redacted.make("different-token");

console.log(stringEquivalence(token1, token2)); // true
console.log(stringEquivalence(token1, token3)); // false

// Using with Equal.equals
console.log(Equal.equals(token1, token2)); // true (if properly configured)
```

#### Memory Management

```typescript
// Securely wipe sensitive data from memory
const temporarySecret = Redacted.make("temporary-value");

// Use the secret
const result = processWithSecret(temporarySecret);

// Wipe when no longer needed
Redacted.unsafeWipe(temporarySecret);

// After wiping, the value is no longer accessible
// Redacted.value(temporarySecret) would now return undefined or throw
```

#### Practical Examples

```typescript
// Configuration with sensitive data
interface DatabaseConfig {
	host: string;
	port: number;
	username: string;
	password: Redacted.Redacted<string>;
	apiKey: Redacted.Redacted<string>;
}

const config: DatabaseConfig = {
	host: "localhost",
	port: 5432,
	username: "admin",
	password: Redacted.make(process.env.DB_PASSWORD!),
	apiKey: Redacted.make(process.env.API_KEY!),
};

// Safe logging - won't expose sensitive data
console.log("Database config:", config);
// Output: Database config: { host: "localhost", port: 5432, username: "admin", password: <redacted>, apiKey: <redacted> }

// Authentication service
class AuthService extends Context.Tag("AuthService")<
	AuthService,
	{
		readonly authenticate: (
			username: string,
			password: Redacted.Redacted<string>
		) => Effect.Effect<User, AuthError>;
		readonly generateToken: (user: User) => Effect.Effect<Redacted.Redacted<string>>;
	}
>() {}

const AuthServiceLive = Layer.succeed(AuthService, {
	authenticate: (username, password) =>
		Effect.gen(function* () {
			// Use the actual password value for verification
			const actualPassword = Redacted.value(password);
			const user = yield* verifyCredentials(username, actualPassword);

			// Wipe password from memory after use
			Redacted.unsafeWipe(password);

			return user;
		}),

	generateToken: (user) =>
		Effect.gen(function* () {
			const tokenPayload = { userId: user.id, exp: Date.now() + 3600000 };
			const tokenString = yield* signJWT(tokenPayload);
			return Redacted.make(tokenString);
		}),
});

// Secure API client
class SecureApiClient {
	constructor(private apiKey: Redacted.Redacted<string>) {}

	async makeRequest(endpoint: string, data?: unknown) {
		const headers = {
			"Content-Type": "application/json",
			"X-API-Key": Redacted.value(this.apiKey),
		};

		try {
			const response = await fetch(endpoint, {
				method: "POST",
				headers,
				body: data ? JSON.stringify(data) : undefined,
			});

			return response.json();
		} catch (error) {
			// Error won't expose API key due to redacted nature
			console.error("API request failed:", error);
			throw error;
		}
	}

	// Cleanup method
	destroy() {
		Redacted.unsafeWipe(this.apiKey);
	}
}

// Session management
interface UserSession {
	userId: string;
	sessionToken: Redacted.Redacted<string>;
	expiresAt: Date;
}

const createSession = (userId: string): Effect.Effect<UserSession> =>
	Effect.gen(function* () {
		const tokenString = yield* generateSecureToken();
		const token = Redacted.make(tokenString);

		return {
			userId,
			sessionToken: token,
			expiresAt: new Date(Date.now() + 24 * 60 * 60 * 1000), // 24 hours
		};
	});

const validateSession = (session: UserSession): Effect.Effect<boolean> =>
	Effect.gen(function* () {
		if (session.expiresAt < new Date()) {
			// Wipe expired token
			Redacted.unsafeWipe(session.sessionToken);
			return false;
		}

		const tokenValue = Redacted.value(session.sessionToken);
		return yield* verifyTokenSignature(tokenValue);
	});
```

#### Best Practices

1. **Minimize `value()` calls**: Only extract sensitive data when absolutely necessary
2. **Use `unsafeWipe()`**: Clean up sensitive data when no longer needed
3. **Leverage `getEquivalence()`**: Compare sensitive values without exposure
4. **Log safely**: Redacted values won't appear in logs accidentally
5. **Short-lived exposure**: Extract values just before use, wipe immediately after
6. **Service boundaries**: Pass Redacted types across service boundaries to maintain security
7. **Error handling**: Ensure sensitive data is wiped even in error scenarios
