# Error Accumulation

**Purpose**: Manage errors in sequential execution contexts while gathering multiple failures for comprehensive handling.

## Core Concepts

- **Fail Fast Policy**: Default Effect behavior stops at the first error
- **Error Collection**: Gather multiple errors instead of stopping immediately
- **Cause Accumulation**: Collect errors into Effect's `Cause` structure
- **Flexible Processing**: Continue processing despite individual failures

## Key Operations

### `validate`

Combines effects and continues processing despite errors, collecting all errors into a `Cause`.

```typescript
const program = Effect.validate(effect1, effect2).pipe(
	Effect.match({
		onFailure: (cause) => console.log("Accumulated errors:", cause),
		onSuccess: ([result1, result2]) => console.log("Results:", result1, result2),
	})
);

// Example: Validate multiple configuration sources
const validateConfigs = Effect.gen(function* () {
	const dbConfig = Effect.fail("Database config missing");
	const apiConfig = Effect.fail("API key invalid");
	const cacheConfig = Effect.succeed({ host: "localhost", port: 6379 });

	const result = yield* Effect.validate(dbConfig, apiConfig, cacheConfig);

	return result;
});
// This will accumulate both database and API errors
```

### `validateAll`

Applies an effectful operation to each collection element, continuing processing regardless of failures.

**Note**: Lossy operation - discards successes if any errors occur.

```typescript
const validateAllItems = Effect.gen(function* () {
	const items = [1, 2, -1, 4, -5]; // Some invalid items

	const result = yield* Effect.validateAll(items, (item) =>
		item > 0 ? Effect.succeed(item * 2) : Effect.fail(`Invalid item: ${item}`)
	);

	return result;
});
// Collects all validation errors for negative numbers

// Real-world example: User validation
const validateUsers = (users: UserInput[]) =>
	Effect.validateAll(users, (user) =>
		Effect.gen(function* () {
			if (!user.email.includes("@")) {
				yield* Effect.fail(`Invalid email: ${user.email}`);
			}
			if (user.age < 0) {
				yield* Effect.fail(`Invalid age: ${user.age}`);
			}
			return { ...user, validated: true };
		})
	);
```

### `validateFirst`

Processes collection elements sequentially, returning the first successful result. If no success occurs, returns all accumulated errors.

```typescript
const validateFirstConfig = Effect.gen(function* () {
	const configs = [
		{ url: "primary.db", timeout: 5000 },
		{ url: "backup.db", timeout: 3000 },
		{ url: "local.db", timeout: 1000 },
	];

	const result = yield* Effect.validateFirst(configs, (config) => testDatabaseConnection(config));

	return result;
});
// Returns first working database connection or all connection errors

// Example: Service discovery
const findWorkingService = (endpoints: string[]) =>
	Effect.validateFirst(endpoints, (endpoint) =>
		Effect.gen(function* () {
			const response = yield* Effect.tryPromise({
				try: () => fetch(`${endpoint}/health`),
				catch: (error) => new ServiceError(`${endpoint} unreachable: ${error}`),
			});

			if (!response.ok) {
				yield* Effect.fail(new ServiceError(`${endpoint} unhealthy`));
			}

			return endpoint;
		})
	);
```

### `partition`

Most flexible approach - returns a tuple separating failures and successes, preserving both.

```typescript
const partitionResults = Effect.gen(function* () {
	const items = [1, 2, -1, 4, -5];

	const [failures, successes] = yield* Effect.partition(items, (item) =>
		item > 0 ? Effect.succeed(item * 2) : Effect.fail(`Invalid item: ${item}`)
	);

	return {
		failed: failures.length,
		succeeded: successes.length,
		results: successes,
		errors: failures,
	};
});

// Processing batch operations
const processBatch = (operations: Operation[]) =>
	Effect.gen(function* () {
		const [failures, successes] = yield* Effect.partition(operations, (op) => processOperation(op));

		// Log failures for monitoring
		if (failures.length > 0) {
			yield* Effect.logWarning(`${failures.length} operations failed`);
			yield* Effect.forEach(failures, (error) => Effect.logError(`Operation failed: ${error}`));
		}

		// Continue with successful operations
		yield* Effect.logInfo(`${successes.length} operations succeeded`);

		return {
			totalProcessed: operations.length,
			successful: successes,
			failed: failures,
		};
	});
```

## Advanced Patterns

### Validation Pipeline

```typescript
// Multi-stage validation with error accumulation
const validateUserRegistration = (input: UserRegistrationInput) =>
	Effect.gen(function* () {
		// Stage 1: Basic field validation
		const basicValidation = Effect.validate(
			validateEmail(input.email),
			validatePassword(input.password),
			validateAge(input.age)
		);

		// Stage 2: Business rule validation
		const businessValidation = Effect.validate(
			checkEmailUniqueness(input.email),
			checkPasswordStrength(input.password),
			validateAge(input.age)
		);

		// Combine all validations
		const [basicResult, businessResult] = yield* Effect.validate(
			basicValidation,
			businessValidation
		);

		return {
			email: basicResult.email,
			password: basicResult.password,
			age: basicResult.age,
			// Additional business validation results
			...businessResult,
		};
	});
```

### Error Classification

```typescript
// Classify and handle different error types
const processWithErrorClassification = (items: unknown[]) =>
	Effect.gen(function* () {
		const [failures, successes] = yield* Effect.partition(items, (item) => processItem(item));

		// Classify errors by type
		const errorsByType = failures.reduce(
			(acc, error) => {
				const type = error._tag || "Unknown";
				acc[type] = (acc[type] || 0) + 1;
				return acc;
			},
			{} as Record<string, number>
		);

		// Make decisions based on error patterns
		const criticalErrors = failures.filter(
			(error) => error._tag === "DatabaseError" || error._tag === "SecurityError"
		);

		if (criticalErrors.length > 0) {
			yield* Effect.logError(`Critical errors detected: ${criticalErrors.length}`);
			// Potentially fail the entire operation
			yield* Effect.fail(new CriticalOperationError(criticalErrors));
		}

		return {
			processed: items.length,
			succeeded: successes.length,
			failed: failures.length,
			errorBreakdown: errorsByType,
		};
	});
```

### Retry with Accumulation

```typescript
// Combine error accumulation with retry logic
const retryWithAccumulation = <A, E, R>(effects: Effect.Effect<A, E, R>[], maxRetries: number) =>
	Effect.gen(function* () {
		let attempts = 0;
		let accumulatedErrors: E[] = [];

		while (attempts < maxRetries) {
			const [failures, successes] = yield* Effect.partition(effects, (effect) => effect);

			if (failures.length === 0) {
				return successes;
			}

			accumulatedErrors.push(...failures);
			attempts++;

			if (attempts < maxRetries) {
				yield* Effect.sleep(`${attempts * 1000} millis`);
				// Retry only the failed effects
				effects = effects.filter((_, index) =>
					failures.some((_, failIndex) => failIndex === index)
				);
			}
		}

		// All retries exhausted
		yield* Effect.fail({
			_tag: "RetriesExhausted",
			attempts,
			errors: accumulatedErrors,
		});
	});
```

## Best Practices

### Choosing the Right Method

1. **Use `validate`** for combining effects with error accumulation

   - When you need both success and error information
   - For validation scenarios with multiple checks

2. **Use `validateAll`** for comprehensive error checking

   - When processing collections where all errors matter
   - When you can discard partial successes

3. **Use `validateFirst`** when seeking first valid result

   - Service discovery scenarios
   - Fallback configuration loading
   - Circuit breaker patterns

4. **Use `partition`** when maintaining complete context is important
   - Batch processing operations
   - Data migration scenarios
   - When you need both successes and failures

### Error Handling Strategy

```typescript
// Comprehensive error accumulation strategy
const robustDataProcessing = (dataSet: DataItem[]) =>
	Effect.gen(function* () {
		// Process with partitioning to get full picture
		const [failures, successes] = yield* Effect.partition(dataSet, (item) => processDataItem(item));

		// Analyze error patterns
		const errorAnalysis = analyzeErrors(failures);

		// Make processing decisions
		if (errorAnalysis.criticalErrorRate > 0.1) {
			yield* Effect.logError("Critical error rate too high, aborting");
			yield* Effect.fail(new ProcessingAbortedError(errorAnalysis));
		}

		if (errorAnalysis.recoverableErrors.length > 0) {
			yield* Effect.logInfo("Attempting recovery for recoverable errors");
			const recoveredResults = yield* Effect.partition(errorAnalysis.recoverableErrors, (error) =>
				recoverFromError(error)
			);
			successes.push(...recoveredResults[1]);
		}

		return {
			totalItems: dataSet.length,
			processed: successes.length,
			errors: failures.length,
			successRate: successes.length / dataSet.length,
			results: successes,
		};
	});
```

## Related Topics

- [Expected Errors](./expected-errors.md) - For basic error handling patterns
- [Unexpected Errors](./unexpected-errors.md) - For defects and system errors
- [Error Channel Operations](./error-channel-operations.md) - For error transformation
- [Parallel Sequential Errors](./parallel-sequential-errors.md) - For concurrent error handling
