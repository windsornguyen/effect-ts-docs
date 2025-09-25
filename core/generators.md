# Using Generators

Generator functions provide an async/await-like syntax for Effect programs with enhanced error handling and control flow capabilities.

## Basic Syntax

```typescript
const program = Effect.gen(function* () {
	const a = yield* Effect.succeed(1);
	const b = yield* Effect.succeed(2);
	return a + b;
});
// Type: Effect<number, never, never>
```

## Key Features

### 1. Automatic Error Short-Circuiting

When any yielded effect fails, the entire generator stops and propagates the error:

```typescript
const program = Effect.gen(function* () {
	const a = yield* Effect.succeed(10);
	const b = yield* Effect.fail("error"); // Stops here
	const c = yield* Effect.succeed(30); // Never reached
	return a + b + c;
});
// Type: Effect<never, string, never>
```

### 2. Full TypeScript Type Inference

Values are properly typed throughout the generator:

```typescript
const program = Effect.gen(function* () {
	const user = yield* fetchUser(id); // user: User
	const orders = yield* fetchOrders(user.id); // orders: Order[]
	const total = orders.reduce((sum, order) => sum + order.amount, 0);
	return { user, total }; // Return type inferred
});
```

### 3. Natural Control Flow

Use regular JavaScript control structures:

```typescript
const program = Effect.gen(function* () {
	const user = yield* getUserById(id);

	// Conditionals
	if (!user) {
		return yield* Effect.fail(new UserNotFound());
	}

	// Loops
	const processedOrders = [];
	for (const order of user.orders) {
		const processed = yield* processOrder(order);
		processedOrders.push(processed);
	}

	// Early return
	if (processedOrders.length === 0) {
		return "No orders to process";
	}

	return processedOrders;
});
```

## Error Handling in Generators

### Direct Error Yielding

```typescript
const validate = (input: unknown) =>
	Effect.gen(function* () {
		if (typeof input !== "string") {
			yield* Effect.fail(new ValidationError("Expected string"));
		}

		if (input.length < 3) {
			yield* Effect.fail(new ValidationError("Too short"));
		}

		return input;
	});
```

### Yieldable Errors

Using `Data.TaggedError` allows direct yielding:

```typescript
class ValidationError extends Data.TaggedError("ValidationError")<{
	field: string;
	message: string;
}> {}

const validateUser = (data: unknown) =>
	Effect.gen(function* () {
		if (!data || typeof data !== "object") {
			yield* new ValidationError({
				field: "root",
				message: "Expected object",
			});
		}

		const { email, age } = data as any;

		if (!email || !email.includes("@")) {
			yield* new ValidationError({
				field: "email",
				message: "Invalid email format",
			});
		}

		if (typeof age !== "number" || age < 0) {
			yield* new ValidationError({
				field: "age",
				message: "Age must be a positive number",
			});
		}

		return { email, age };
	});
```

## Control Flow Patterns

### Conditional Execution

```typescript
const conditionalProgram = Effect.gen(function* () {
	const config = yield* getConfig();

	if (config.enableFeature) {
		yield* runFeature();
	}

	const result = yield* baseOperation();

	// Ternary operations
	const processed = config.useAdvanced
		? yield* advancedProcessing(result)
		: yield* basicProcessing(result);

	return processed;
});
```

### Loops and Iteration

```typescript
const batchProcessor = Effect.gen(function* () {
	const items = yield* getItems();
	const results = [];

	// For loop
	for (const item of items) {
		const processed = yield* processItem(item);
		results.push(processed);
	}

	// While loop
	let retries = 0;
	while (retries < 3) {
		try {
			yield* unstableOperation();
			break; // Success, exit loop
		} catch {
			retries++;
			yield* Effect.sleep(`${retries * 1000} millis`);
		}
	}

	return results;
});
```

### Exception Handling

```typescript
const withErrorHandling = Effect.gen(function* () {
	try {
		const result = yield* riskyOperation();
		return result;
	} catch (error) {
		// Note: This won't catch Effect errors, only JavaScript exceptions
		yield* Effect.logError(`Unexpected error: ${error}`);
		throw error;
	}
});

// Better: Use Effect error handling
const betterErrorHandling = Effect.gen(function* () {
	const result = yield* riskyOperation().pipe(
		Effect.catchTag("NetworkError", (error) =>
			Effect.gen(function* () {
				yield* Effect.logError(`Network error: ${error.message}`);
				yield* Effect.sleep("1 second");
				return yield* fallbackOperation();
			})
		)
	);
	return result;
});
```

## Advanced Patterns

### Parallel Execution within Generators

```typescript
const parallelProgram = Effect.gen(function* () {
	const user = yield* fetchUser(id);

	// Execute multiple operations in parallel
	const [orders, preferences, history] = yield* Effect.all([
		fetchOrders(user.id),
		fetchPreferences(user.id),
		fetchHistory(user.id),
	]);

	return { user, orders, preferences, history };
});
```

### Resource Management

```typescript
const withResource = Effect.gen(function* () {
	const connection = yield* acquireConnection();

	// Add cleanup
	yield* Effect.addFinalizer(() => Effect.sync(() => connection.close()));

	const result = yield* useConnection(connection);

	// Cleanup happens automatically
	return result;
});
```

### Service Access

```typescript
class Logger extends Context.Tag("Logger")<
	Logger,
	{ readonly log: (msg: string) => Effect.Effect<void> }
>() {}

const serviceProgram = Effect.gen(function* () {
	const logger = yield* Logger;

	yield* logger.log("Starting operation");
	const result = yield* doWork();
	yield* logger.log(`Operation completed: ${result}`);

	return result;
});
```

## Configuration Requirements

For generators to work properly, configure your TypeScript compiler:

```json
// tsconfig.json
{
	"compilerOptions": {
		"downlevelIteration": true,
		// or
		"target": "es2015"
	}
}
```

## Performance Considerations

### Generators vs Direct Construction

```typescript
// Generator (more readable)
const withGenerator = Effect.gen(function* () {
	const a = yield* getA();
	const b = yield* getB(a);
	const c = yield* getC(b);
	return c;
});

// Direct construction (slightly more performant)
const withoutGenerator = getA().pipe(
	Effect.flatMap((a) => getB(a)),
	Effect.flatMap((b) => getC(b))
);
```

### When to Use Each

- **Use generators** for complex control flow, multiple steps, readability
- **Use direct construction** for simple transformations, performance-critical paths

## Common Mistakes

### 1. Forgetting `yield*`

```typescript
// ❌ Wrong - missing yield*
const wrong = Effect.gen(function* () {
	const value = Effect.succeed(42); // This is still an Effect!
	return value + 10; // Type error
});

// ✅ Correct - with yield*
const correct = Effect.gen(function* () {
	const value = yield* Effect.succeed(42); // Now value is number
	return value + 10;
});
```

### 2. Using `yield` Instead of `yield*`

```typescript
// ❌ Wrong - yield without *
const wrong = Effect.gen(function* () {
	const value = yield Effect.succeed(42); // Type: Effect<number, never, never>
	return value;
});

// ✅ Correct - yield*
const correct = Effect.gen(function* () {
	const value = yield* Effect.succeed(42); // Type: number
	return value;
});
```

### 3. Not Handling Async Nature

```typescript
// ❌ Wrong - mixing sync and async incorrectly
const wrong = Effect.gen(function* () {
	const value = yield* Effect.succeed(42);
	console.log(value); // Side effect not wrapped
	return value;
});

// ✅ Correct - wrap side effects
const correct = Effect.gen(function* () {
	const value = yield* Effect.succeed(42);
	yield* Effect.sync(() => console.log(value));
	return value;
});
```

## Best Practices

### 1. Keep Generators Focused

```typescript
// ✅ Good - single responsibility
const processOrder = (order: Order) =>
	Effect.gen(function* () {
		const validated = yield* validateOrder(order);
		const processed = yield* applyBusinessRules(validated);
		const saved = yield* saveOrder(processed);
		return saved;
	});

// Chain them together
const orderWorkflow = Effect.gen(function* () {
	const orders = yield* getOrders();
	const results = yield* Effect.all(orders.map((order) => processOrder(order)));
	return results;
});
```

### 2. Use Meaningful Variable Names

```typescript
// ✅ Clear and descriptive
const userRegistration = Effect.gen(function* () {
	const rawInput = yield* getRegistrationData();
	const validatedUser = yield* validateUserData(rawInput);
	const hashedPassword = yield* hashPassword(validatedUser.password);
	const savedUser = yield* saveUser({ ...validatedUser, password: hashedPassword });
	const welcomeEmail = yield* sendWelcomeEmail(savedUser);
	return { user: savedUser, emailSent: welcomeEmail };
});
```

### 3. Handle Errors Appropriately

```typescript
const robustOperation = Effect.gen(function* () {
	const result = yield* riskyOperation().pipe(
		Effect.retry({ times: 3 }),
		Effect.catchAll((error) =>
			Effect.gen(function* () {
				yield* logError(error);
				return yield* fallbackOperation();
			})
		)
	);
	return result;
});
```

## Next Steps

Learn about:

- [Configuration](configuration.md) for managing application settings
- [Error Management](../error-management/) for comprehensive error handling
- [Concurrency](../concurrency/) for parallel execution patterns
