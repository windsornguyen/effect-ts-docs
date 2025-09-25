# Micro

Micro is a lightweight, experimental alternative to the full Effect module designed to minimize bundle size while providing essential effect management capabilities.

## Purpose and Design Goals

- **Minimal Bundle Size**: Starts at just 5kb gzipped
- **Standalone Module**: No dependencies on complex Effect features
- **Promise-Based**: Optimized for Promise-based APIs
- **Compatibility**: Works alongside the full Effect ecosystem

## Key Differences from Effect

| Feature        | Effect              | Micro      |
| -------------- | ------------------- | ---------- |
| Bundle Size    | ~50kb+              | ~5kb       |
| Type System    | Full generics       | Simplified |
| Services       | Layer system        | Basic only |
| Concurrency    | Fibers, Queue, etc. | Limited    |
| Error Handling | Full Cause          | MicroExit  |
| Resources      | Scope, Finalizers   | Basic      |

## When to Use Micro

**Use Micro for**:

- Client-side applications with bundle constraints
- Libraries wanting minimal overhead
- Simple asynchronous workflows
- Basic error handling needs

**Use Effect for**:

- Complex concurrent applications
- Advanced dependency injection
- Full-featured error management
- Resource-intensive operations

## Getting Started

### Installation

```bash
npm install effect
# or
pnpm add effect
# or
yarn add effect
```

### Basic Usage

```typescript
import { Micro } from "effect";

// Creating Micro effects
const getValue = Micro.succeed(42);
const getError = Micro.fail("Something went wrong");

// From promises
const fetchData = Micro.promise(() => fetch("/api/data").then((r) => r.json()));

// Running effects
Micro.runPromise(getValue).then(console.log); // 42
```

## Core APIs

### Creation

```typescript
// Success
Micro.succeed(value);

// Failure
Micro.fail(error);

// From sync function
Micro.sync(() => {
	console.log("side effect");
	return 42;
});

// From promise
Micro.promise(() => fetch("/api"));

// Try/catch
Micro.try({
	try: () => JSON.parse(input),
	catch: (e) => new ParseError(e),
});
```

### Error Handling

```typescript
const program = Micro.gen(function* () {
	return yield* riskyOperation();
}).pipe(
	Micro.catchAll((error) => Micro.succeed(`Recovered from: ${error}`)),
	Micro.catchTag("NetworkError", () => Micro.succeed("Using cached data"))
);
```

### Transformation

```typescript
const doubled = Micro.map(getValue, (n) => n * 2);
const chained = Micro.flatMap(getValue, (n) => Micro.succeed(n + 10));
```

## Working with Services

```typescript
// Define a simple service
class Logger {
	log(message: string) {
		return Micro.sync(() => console.log(message));
	}
}

// Use in program
const program = Micro.gen(function* () {
	const logger = new Logger();
	yield* logger.log("Starting...");
	const result = yield* compute();
	yield* logger.log(`Result: ${result}`);
	return result;
});
```

## Error Types

```typescript
// Tagged errors for Micro
class NetworkError {
	readonly _tag = "NetworkError";
	constructor(readonly status: number) {}
}

class ValidationError {
	readonly _tag = "ValidationError";
	constructor(readonly field: string) {}
}

// Using tagged errors
const fetchUser = Micro.gen(function* () {
	const response = yield* Micro.promise(() => fetch("/api/user"));

	if (!response.ok) {
		return yield* Micro.fail(new NetworkError(response.status));
	}

	const data = yield* Micro.promise(() => response.json());

	if (!data.email) {
		return yield* Micro.fail(new ValidationError("email"));
	}

	return data;
});
```

## Practical Examples

### API Client

```typescript
class ApiClient {
	constructor(private baseUrl: string) {}

	get(path: string) {
		return Micro.promise(() =>
			fetch(`${this.baseUrl}${path}`).then((r) => (r.ok ? r.json() : Promise.reject(r.status)))
		).pipe(Micro.catchAll((status) => Micro.fail(new NetworkError(status))));
	}
}

const client = new ApiClient("https://api.example.com");
const userData = client.get("/users/123");
```

### Form Validation

```typescript
const validateForm = (data: unknown) =>
	Micro.gen(function* () {
		if (typeof data !== "object" || !data) {
			return yield* Micro.fail(new ValidationError("data"));
		}

		const { email, password } = data as any;

		if (!email || !email.includes("@")) {
			return yield* Micro.fail(new ValidationError("email"));
		}

		if (!password || password.length < 8) {
			return yield* Micro.fail(new ValidationError("password"));
		}

		return { email, password };
	});
```

## Migration Example

```typescript
// Effect version
import { Effect, Layer, Ref } from "effect";

const program = Effect.gen(function* () {
	const ref = yield* Ref.make(0);
	yield* Ref.update(ref, (n) => n + 1);
	return yield* Ref.get(ref);
});

// Micro version (simplified)
import { Micro } from "effect";

const program = Micro.gen(function* () {
	let count = 0;
	count = count + 1;
	return count;
});
```

## Bundle Size Comparison

```javascript
// Full Effect import
import { Effect, pipe, Layer, Ref, Queue } from "effect";
// Bundle: ~50kb+ gzipped

// Micro import
import { Micro } from "effect";
// Bundle: ~5kb gzipped
```

## Best Practices

1. **Keep It Simple**: Micro is designed for simplicity
2. **Use for Client-Side**: Ideal for browser applications
3. **Basic Error Handling**: Use tagged errors for discrimination
4. **Avoid Complex State**: No Ref/Queue - use simpler patterns
5. **Leverage Promises**: Built for Promise-based workflows

## Limitations

- No Layer system for dependency injection
- No advanced concurrency primitives (Fiber, Queue, etc.)
- Limited error cause analysis
- No resource management with Scope
- Simplified type signatures

## Migration Path

When your needs grow beyond Micro:

```typescript
// Start with Micro
import { Micro } from "effect";
const simple = Micro.succeed(42);

// Upgrade to Effect when needed
import { Effect } from "effect";
const complex = Effect.succeed(42).pipe(Effect.tap(() => Console.log("Now with more features!")));
```
