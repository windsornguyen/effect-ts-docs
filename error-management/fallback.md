# Fallback Strategies

**Purpose**: Provide alternative paths when operations fail.

## Key APIs

```typescript
// Try alternative effect
primary.pipe(Effect.orElse(() => secondary));

// Replace with error
effect.pipe(Effect.orElseFail(() => "Custom error"));

// Replace with success value
effect.pipe(Effect.orElseSucceed(() => defaultValue));

// Try multiple sequentially
Effect.firstSuccessOf([
	fetchFromCache,
	fetchFromPrimary,
	fetchFromSecondary,
	Effect.succeed(defaultData),
]);
```

## Real-world Pattern

```typescript
const getUserData = (userId: string) =>
	Effect.gen(function* () {
		const data = yield* pipe(
			fetchFromCache(userId),
			Effect.orElse(() =>
				fetchFromAPI(userId).pipe(
					Effect.retry({ times: 3 }),
					Effect.tap((data) => saveToCache(userId, data))
				)
			),
			Effect.orElseSucceed(() => ({
				id: userId,
				name: "Unknown User",
				cached: false,
			}))
		);
		return data;
	});
```

## Best Practices

- Use fallbacks for user experience
- Chain fallbacks for critical operations
- Provide meaningful defaults
- Consider performance implications
