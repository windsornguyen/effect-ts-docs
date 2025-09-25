# Yieldable Errors

Yieldable Errors simplify error handling in generator functions by allowing direct error yielding without explicit `Effect.fail()` calls.

## Core Concepts

- **Direct Yielding**: Yield errors directly in generator functions
- **Type Safety**: Maintain type safety with custom error classes
- **Tagged Errors**: Enable precise error handling with unique tags

## Key Error Constructors

### Data.Error

```typescript
class MyError extends Data.Error<{ message: string }> {}

const program = Effect.gen(function* () {
	const value = yield* getInput;
	if (value < 0) {
		yield* new MyError({ message: "Value must be positive" });
	}
	return value * 2;
});
```

### Data.TaggedError

```typescript
class ValidationError extends Data.TaggedError("ValidationError")<{
	field: string;
	value: unknown;
}> {}

class NetworkError extends Data.TaggedError("NetworkError")<{
	url: string;
	status: number;
}> {}

const program = Effect.gen(function* () {
	const input = yield* getInput;

	if (!input.email.includes("@")) {
		yield* new ValidationError({
			field: "email",
			value: input.email,
		});
	}

	const response = yield* fetchUser(input.email);
	if (response.status !== 200) {
		yield* new NetworkError({
			url: response.url,
			status: response.status,
		});
	}

	return response.data;
}).pipe(
	Effect.catchTags({
		ValidationError: (error) => Effect.succeed(`Invalid ${error.field}: ${error.value}`),
		NetworkError: (error) => Effect.succeed(`Network error ${error.status} at ${error.url}`),
	})
);
```

## Advanced Patterns

```typescript
// Multiple error types with specific handling
class AuthError extends Data.TaggedError("AuthError")<{ reason: string }> {}
class RateLimitError extends Data.TaggedError("RateLimitError")<{ retryAfter: number }> {}
class DataError extends Data.TaggedError("DataError")<{ details: string }> {}

const apiOperation = Effect.gen(function* () {
	const auth = yield* checkAuth;
	if (!auth.valid) {
		yield* new AuthError({ reason: "Token expired" });
	}

	const rateLimit = yield* checkRateLimit;
	if (rateLimit.exceeded) {
		yield* new RateLimitError({ retryAfter: rateLimit.resetTime });
	}

	const data = yield* fetchData;
	if (!data.valid) {
		yield* new DataError({ details: data.errors.join(", ") });
	}

	return data.result;
}).pipe(
	Effect.catchTags({
		AuthError: (error) => Effect.fail(`Authentication failed: ${error.reason}`),
		RateLimitError: (error) => Effect.fail(`Rate limited, retry after ${error.retryAfter}s`),
		DataError: (error) => Effect.fail(`Data validation failed: ${error.details}`),
	})
);
```

## Best Practices

- Use `Data.TaggedError` for precise error discrimination
- Create meaningful error properties for debugging and handling
- Leverage `catchTags` for granular error handling
- Prefer yieldable errors in generator functions for cleaner syntax
- Design error hierarchies that reflect your domain's error scenarios
