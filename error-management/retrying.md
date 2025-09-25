# Retrying

**Purpose**: Handle transient failures with configurable retry strategies.

## Basic Retry

```typescript
// Retry up to 5 times
Effect.retry(task, { times: 5 });

// Retry with schedule
const policy = Schedule.exponential("100 millis");
Effect.retry(task, policy);

// Retry with condition
Effect.retry(task, {
	while: (error) => error._tag === "NetworkError",
});

// Until specific condition
Effect.retry(task, {
	until: (error) => error.status === 404,
});
```

## Advanced Patterns

```typescript
// Exponential backoff with jitter
const retryPolicy = pipe(
	Schedule.exponential("100 millis"),
	Schedule.jittered,
	Schedule.whileInput((error) => error._tag === "RateLimitError")
);

// Retry with fallback
Effect.retryOrElse(primaryOperation, retryPolicy, (error, retriesCount) => fallbackOperation);
```
