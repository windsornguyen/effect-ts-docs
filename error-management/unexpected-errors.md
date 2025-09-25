# Unexpected Errors (Defects)

**Purpose**: Handle critical, unrecoverable errors that should terminate execution.

## Core Concepts

- **Defects** are not tracked in the type system
- Should rarely be recovered from
- Used for programming errors and critical failures
- Represent bugs or system-level failures that shouldn't be part of normal flow

## Key APIs

### Creating Defects

```typescript
// Create defects
Effect.die("Critical error");
Effect.dieMessage("System failure");

// From existing values
Effect.die(new Error("Fatal system error"));
Effect.dieSync(() => new Error("Computed error"));
```

### Converting to Defects

```typescript
// Convert failure to defect
someEffect.pipe(Effect.orDie);

// With custom message
someEffect.pipe(Effect.orDieWith((error) => new Error(`Fatal: ${error}`)));

// Convert specific error types to defects
Effect.catchTag("ConfigError", (error) =>
	Effect.die(`Configuration is corrupted: ${error.message}`)
);
```

### Handling Defects (Rare)

```typescript
// Catch all defects - use with extreme caution
Effect.catchAllDefect((defect) => {
	console.error("Defect caught:", defect);
	return Effect.fail("SystemError");
});

// Catch specific defect types
Effect.catchSomeDefect((defect) => {
	if (defect instanceof TypeError) {
		return Option.some(Effect.fail("Type error occurred"));
	}
	return Option.none();
});
```

## When to Use Defects

### Programming Errors

```typescript
const divide = (a: number, b: number) =>
	b === 0 ? Effect.die("Division by zero - this should never happen") : Effect.succeed(a / b);

// Precondition violations
const getUser = (userId: string) => {
	if (!userId || userId.trim() === "") {
		return Effect.die("getUserById called with empty userId");
	}
	return fetchUserFromDatabase(userId);
};
```

### System-Level Failures

```typescript
// Database connection completely failed
const connectToDatabase = Effect.gen(function* () {
	const connection = yield* Effect.tryPromise({
		try: () => database.connect(),
		catch: (error) => new DatabaseConnectionError(error),
	});

	if (!connection) {
		// This should never happen if tryPromise works correctly
		yield* Effect.die("Database connection is null despite successful promise");
	}

	return connection;
});

// Configuration corruption
const loadConfig = Effect.gen(function* () {
	const config = yield* Effect.sync(() => JSON.parse(configFile));

	if (!config.databaseUrl || !config.apiKey) {
		// Configuration is fundamentally broken
		yield* Effect.die("Critical configuration fields missing");
	}

	return config;
});
```

### Assertion Failures

```typescript
// Runtime assertions
const processArray = <T>(items: T[]) =>
  Effect.gen(function* () {
    if (!Array.isArray(items)) {
      yield* Effect.die("processArray called with non-array")
    }

    // Process items...
    return items.map(processItem)
  })

// Invariant checks
const transferMoney = (from: Account, to: Account, amount: number) =>
  Effect.gen(function* () {
    if (amount <= 0) {
      yield* Effect.die("Transfer amount must be positive")
    }

    const initialTotal = from.balance + to.balance

    yield* deductFromAccount(from, amount)
    yield* addToAccount(to, amount)

    const finalTotal = yield* getCurrentBalance(from) +
                      yield* getCurrentBalance(to)

    // Invariant: total money should be preserved
    if (Math.abs(finalTotal - initialTotal) > 0.01) {
      yield* Effect.die("Money transfer violated conservation invariant")
    }
  })
```

## Recovery Patterns (System Boundaries Only)

### Application-Level Recovery

```typescript
// Top-level application error handler
const applicationMain = Effect.gen(function* () {
	return yield* mainBusinessLogic;
}).pipe(
	Effect.catchAllDefect((defect) => {
		console.error("Application crashed with defect:", defect);

		// Log to monitoring system
		logToMonitoring("CRITICAL", defect);

		// Attempt graceful shutdown
		return Effect.gen(function* () {
			yield* cleanupResources();
			yield* Effect.fail("Application terminated due to critical error");
		});
	})
);
```

### Service Boundary Recovery

```typescript
// HTTP server error handler
const handleRequest = (request: Request) =>
	processRequest(request).pipe(
		Effect.catchAllDefect((defect) => {
			console.error("Request processing defect:", defect);

			return Effect.succeed({
				status: 500,
				body: "Internal server error occurred",
			});
		})
	);

// Message queue consumer
const processMessage = (message: Message) =>
	handleMessage(message).pipe(
		Effect.catchAllDefect((defect) => {
			console.error("Message processing defect:", defect);

			// Send to dead letter queue
			return sendToDeadLetterQueue(message, defect.toString());
		})
	);
```

## Best Practices

### When to Use Defects

1. **Programming errors**: Bugs that should be fixed, not handled
2. **Precondition violations**: Invalid arguments or state
3. **Invariant violations**: System consistency checks
4. **System corruption**: Unrecoverable system state

### When NOT to Use Defects

1. **Business logic errors**: Use regular Effect failures
2. **Network failures**: Recoverable with retries
3. **User input errors**: Should be handled gracefully
4. **Configuration errors**: Can often be handled or defaulted

### Recovery Guidelines

```typescript
// ✅ Good: Only catch defects at system boundaries
const webServer = Effect.gen(function* () {
	// ... server logic
}).pipe(
	Effect.catchAllDefect((defect) => {
		logCriticalError(defect);
		return gracefulShutdown();
	})
);

// ❌ Bad: Catching defects in business logic
const userService = Effect.gen(function* () {
	// ... user logic
}).pipe(
	Effect.catchAllDefect((defect) => {
		// This masks programming errors!
		return Effect.succeed("default user");
	})
);
```

### Testing Defects

```typescript
// Test that defects are properly thrown
const testDivisionByZero = Effect.gen(function* () {
	const result = yield* Effect.exit(divide(10, 0));

	if (Exit.isFailure(result) && Cause.isDie(result.cause)) {
		console.log("Correctly threw defect:", result.cause.defect);
	} else {
		throw new Error("Expected defect but got different result");
	}
});

// Test defect recovery
const testDefectRecovery = Effect.gen(function* () {
	const result = yield* riskyOperation().pipe(
		Effect.catchAllDefect((defect) => Effect.succeed("recovered")),
		Effect.exit
	);

	if (Exit.isSuccess(result) && result.value === "recovered") {
		console.log("Defect recovery works correctly");
	}
});
```

## Related Topics

- [Expected Errors](./expected-errors.md) - For recoverable business logic errors
- [Error Accumulation](./error-accumulation.md) - For collecting multiple errors
- [Sandboxing](./sandboxing.md) - For controlled error handling
- [Retrying](./retrying.md) - For transient error recovery
