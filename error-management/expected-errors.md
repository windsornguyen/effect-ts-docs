# Expected Errors

Expected errors are anticipated failures that are tracked in Effect's type system, enabling compile-time verification of error handling.

## Core Concepts

- **Error Channel**: Separate channel for handling failures
- **Type Safety**: Errors tracked in `Effect<A, E, R>` type parameter
- **Compile-time Verification**: TypeScript ensures all errors are handled
- **Composability**: Errors compose naturally through Effect operations

## Understanding Expected Errors

Expected errors represent failures that are part of normal business logic:

```typescript
// Effect that can fail with a specific error type
const fetchUser = (id: string): Effect.Effect<User, UserNotFoundError> =>
	Effect.gen(function* () {
		const response = yield* Effect.tryPromise(() => fetch(`/api/users/${id}`));

		if (!response.ok) {
			yield* Effect.fail(new UserNotFoundError(id));
		}

		return yield* Effect.tryPromise(() => response.json());
	});
```

## Key APIs for Expected Errors

### Converting to Safe Types

```typescript
// Transform to Either (preserves error info)
const userEither: Effect.Effect<Either<User, UserNotFoundError>, never> = fetchUser(id).pipe(
	Effect.either
);

// Transform to Option (discards error info)
const userOption: Effect.Effect<Option<User>, never> = fetchUser(id).pipe(Effect.option);
```

### Handling All Errors

```typescript
// Handle all possible errors
const safeUser = fetchUser(id).pipe(
	Effect.catchAll((error) => Effect.succeed({ id, name: "Unknown User", error: error.message }))
);
// Type: Effect<User | DefaultUser, never, never>
```

### Handling Specific Errors

```typescript
// Handle specific errors conditionally
const userWithFallback = fetchUser(id).pipe(
	Effect.catchSome((error) => {
		if (error instanceof UserNotFoundError) {
			return Option.some(Effect.succeed(defaultUser));
		}
		return Option.none(); // Let other errors propagate
	})
);

// Handle specific error tags
const userWithTaggedHandling = fetchUser(id).pipe(
	Effect.catchTag("UserNotFoundError", (error) => Effect.succeed(createGuestUser(error.userId)))
);
```

## Tagged Error Pattern

Using `Data.TaggedError` for precise error discrimination:

```typescript
class HttpError extends Data.TaggedError("HttpError")<{
	status: number;
	message: string;
}> {}

class ValidationError extends Data.TaggedError("ValidationError")<{
	field: string;
	message: string;
}> {}

class AuthenticationError extends Data.TaggedError("AuthenticationError")<{
	reason: string;
}> {}

const apiCall = (
	url: string
): Effect.Effect<ApiResponse, HttpError | ValidationError | AuthenticationError> =>
	Effect.gen(function* () {
		const response = yield* Effect.tryPromise({
			try: () => fetch(url),
			catch: () => new HttpError({ status: 0, message: "Network error" }),
		});

		if (response.status === 401) {
			yield* new AuthenticationError({ reason: "Invalid credentials" });
		}

		if (response.status === 400) {
			yield* new ValidationError({ field: "request", message: "Bad request" });
		}

		if (!response.ok) {
			yield* new HttpError({
				status: response.status,
				message: response.statusText,
			});
		}

		return yield* Effect.tryPromise(() => response.json());
	});
```

## Error Handling Strategies

### Granular Error Handling

```typescript
const handleApiCall = apiCall("/api/data").pipe(
	Effect.catchTags({
		HttpError: (error) =>
			Effect.gen(function* () {
				yield* Effect.logError(`HTTP Error ${error.status}: ${error.message}`);
				if (error.status >= 500) {
					// Server error - retry with backoff
					return yield* Effect.sleep("1 second").pipe(Effect.zipRight(apiCall("/api/data")));
				}
				// Client error - return default
				return { data: [], error: error.message };
			}),
		ValidationError: (error) =>
			Effect.gen(function* () {
				yield* Effect.logWarning(`Validation Error: ${error.field} - ${error.message}`);
				return { data: [], error: "Invalid request" };
			}),
		AuthenticationError: (error) =>
			Effect.gen(function* () {
				yield* Effect.logInfo(`Auth Error: ${error.reason}`);
				// Redirect to login or refresh token
				yield* redirectToLogin();
				return { data: [], error: "Authentication required" };
			}),
	})
);
```

### Error Transformation

```typescript
// Transform error types for different contexts
const transformedApiCall = apiCall("/api/data").pipe(
	Effect.mapError((error) => {
		switch (error._tag) {
			case "HttpError":
				return new ServiceUnavailableError(error.message);
			case "ValidationError":
				return new InvalidRequestError(error.field, error.message);
			case "AuthenticationError":
				return new UnauthorizedError(error.reason);
		}
	})
);
```

### Error Recovery Chains

```typescript
const resilientDataFetch = (id: string) =>
	primaryApiCall(id).pipe(
		// Try primary service
		Effect.catchTag("HttpError", () =>
			secondaryApiCall(id).pipe(
				// Fallback to secondary service
				Effect.catchTag("HttpError", () =>
					cacheService.get(id).pipe(
						// Try cache
						Effect.catchTag("CacheError", () =>
							// Last resort: return default
							Effect.succeed(createDefaultData(id))
						)
					)
				)
			)
		),
		// Handle auth errors at top level
		Effect.catchTag("AuthenticationError", (error) =>
			Effect.gen(function* () {
				yield* refreshAuthToken();
				return yield* primaryApiCall(id);
			})
		)
	);
```

## Accumulating Errors

For scenarios where you want to collect multiple errors:

```typescript
const validateUser = (data: UserInput) =>
	Effect.gen(function* () {
		const results = yield* Effect.all(
			[validateEmail(data.email), validateAge(data.age), validateName(data.name)],
			{ mode: "validate" }
		); // Collects all errors

		return results;
	}).pipe(
		Effect.catchAll((cause) => {
			// cause contains all validation errors
			const errors = Cause.failures(cause);
			return Effect.fail(new ValidationSummaryError(errors));
		})
	);
```

## Best Practices

### 1. Use Specific Error Types

```typescript
// ✅ Good - specific error types
class EmailInvalidError extends Data.TaggedError("EmailInvalidError")<{
	email: string;
	reason: string;
}> {}

class UserNotFoundError extends Data.TaggedError("UserNotFoundError")<{
	userId: string;
}> {}

// ❌ Avoid - generic error types
const genericError = Effect.fail("something went wrong");
```

### 2. Handle Errors at Appropriate Levels

```typescript
// ✅ Good - handle errors where you have context
const userService = {
	getUser: (id: string) =>
		fetchUser(id).pipe(
			Effect.catchTag("UserNotFoundError", () => Effect.succeed(createGuestUser(id)))
		),

	deleteUser: (id: string) =>
		deleteUser(id).pipe(
			Effect.catchTag("UserNotFoundError", (error) =>
				Effect.fail(new DeletionError(`Cannot delete non-existent user: ${error.userId}`))
			)
		),
};
```

### 3. Provide Meaningful Error Context

```typescript
// ✅ Good - rich error context
class DatabaseError extends Data.TaggedError("DatabaseError")<{
	operation: string;
	table: string;
	constraint?: string;
	originalError: unknown;
}> {}

const saveUser = (user: User) =>
	Effect.tryPromise({
		try: () => db.insert("users", user),
		catch: (error) =>
			new DatabaseError({
				operation: "insert",
				table: "users",
				constraint: extractConstraint(error),
				originalError: error,
			}),
	});
```

### 4. Compose Error Handling

```typescript
// ✅ Good - composable error handling
const withRetry = <A, E, R>(effect: Effect.Effect<A, E, R>, shouldRetry: (error: E) => boolean) =>
	effect.pipe(
		Effect.retry({
			while: shouldRetry,
			times: 3,
		})
	);

const withLogging = <A, E, R>(effect: Effect.Effect<A, E, R>) =>
	effect.pipe(
		Effect.tapError((error) => Effect.logError(`Operation failed: ${JSON.stringify(error)}`))
	);

// Compose multiple error handling strategies
const robustOperation = someRiskyOperation().pipe(
	withRetry((error) => error._tag === "NetworkError"),
	withLogging,
	Effect.catchAll(() => Effect.succeed(fallbackValue))
);
```

## Integration with Other Effect Features

### With Generators

```typescript
const userWorkflow = Effect.gen(function* () {
	const user = yield* fetchUser(userId).pipe(
		Effect.catchTag("UserNotFoundError", () => Effect.succeed(createGuestUser(userId)))
	);

	const profile = yield* fetchProfile(user.id).pipe(
		Effect.catchAll(() => Effect.succeed(defaultProfile))
	);

	return { user, profile };
});
```

### With Services

```typescript
class UserService extends Context.Tag("UserService")<
	UserService,
	{
		readonly getUser: (id: string) => Effect.Effect<User, UserNotFoundError>;
		readonly createUser: (data: UserData) => Effect.Effect<User, ValidationError>;
	}
>() {}

const program = Effect.gen(function* () {
	const userService = yield* UserService;

	const user = yield* userService
		.getUser("123")
		.pipe(
			Effect.catchTag("UserNotFoundError", () =>
				userService.createUser({ name: "New User", email: "user@example.com" })
			)
		);

	return user;
});
```

## Testing Expected Errors

```typescript
import { Effect, Exit } from "effect";

// Test that errors are properly handled
const testUserNotFound = Effect.gen(function* () {
	const exit = yield* Effect.exit(fetchUser("nonexistent"));

	assert(Exit.isFailure(exit));
	assert(exit.cause._tag === "Fail");
	assert(exit.cause.error instanceof UserNotFoundError);
});

// Test error recovery
const testErrorRecovery = Effect.gen(function* () {
	const result = yield* fetchUser("nonexistent").pipe(
		Effect.catchTag("UserNotFoundError", () => Effect.succeed({ id: "guest", name: "Guest User" }))
	);

	assert(result.name === "Guest User");
});
```

## Next Steps

Learn about other error management topics:

- [Unexpected Errors](unexpected-errors.md) - Handling defects and programming errors
- [Error Accumulation](error-accumulation.md) - Collecting multiple errors
- [Fallback Strategies](fallback.md) - Alternative execution paths
- [Retry Mechanisms](retrying.md) - Handling transient failures
