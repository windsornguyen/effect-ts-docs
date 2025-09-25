# Metrics

**Purpose**: Type-safe performance and business metrics collection.

## Metric Types

```typescript
import { Metric } from "effect";

// Counter - cumulative values
const requestCount = Metric.counter("http_requests_total", {
	description: "Total HTTP requests",
	bigint: false,
});

// Gauge - point-in-time values
const queueSize = Metric.gauge("queue_size", {
	description: "Current queue size",
});

// Histogram - value distributions
const responseTime = Metric.histogram("response_time_ms", {
	description: "Response time in milliseconds",
	boundaries: [10, 50, 100, 500, 1000],
});

// Summary - statistical distributions
const taskDuration = Metric.summary("task_duration_seconds", {
	description: "Task processing duration",
	quantiles: [0.5, 0.9, 0.99],
	maxAge: "1 hour",
	maxSize: 1000,
});

// Frequency - occurrence counting
const errorTypes = Metric.frequency("error_types", {
	description: "Frequency of error types",
});
```

## Using Metrics

```typescript
const processRequest = Effect.gen(function* () {
	// Increment counter
	yield* Metric.increment(requestCount);

	// Update gauge
	yield* Metric.set(queueSize, queue.length);

	// Record histogram value
	const start = Date.now();
	const result = yield* doWork();
	yield* Metric.record(responseTime, Date.now() - start);

	// Track error frequency
	yield* Effect.catchAll(doWork(), (error) =>
		Metric.increment(errorTypes, {
			labels: { errorType: error._tag },
		})
	);

	return result;
});
```

## Tagged Metrics

```typescript
// Add labels/tags
const httpRequests = Metric.counter("http_requests").pipe(
	Metric.taggedWith({
		method: "GET",
		endpoint: "/api/users",
	})
);

// Dynamic tags
const recordRequest = (method: string, status: number) =>
	Metric.increment(httpRequests).pipe(Metric.taggedWith({ method, status: status.toString() }));
```
