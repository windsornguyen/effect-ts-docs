# Tracing

**Purpose**: Distributed request tracking with timing and context.

## Basic Spans

```typescript
// Create span
const program = Effect.void.pipe(Effect.withSpan("operation-name"));

// With attributes
Effect.void.pipe(
	Effect.withSpan("database-query", {
		attributes: {
			"db.table": "users",
			"db.operation": "SELECT",
		},
	})
);

// Nested spans
const parentOperation = Effect.gen(function* () {
	yield* Effect.sleep("20 millis");

	yield* childOperation.pipe(Effect.withSpan("child-operation"));
}).pipe(Effect.withSpan("parent-operation"));
```

## Span Annotations

```typescript
const traced = Effect.gen(function* () {
	// Add to current span
	yield* Effect.annotateCurrentSpan("user.id", userId);
	yield* Effect.annotateCurrentSpan("request.id", requestId);

	// Add event to span
	yield* Effect.currentSpan.pipe(
		Effect.flatMap((span) =>
			span.event("payment.processed", {
				amount: 100,
				currency: "USD",
			})
		)
	);
});
```

## OpenTelemetry Integration

```typescript
import { NodeSdk } from "@effect/opentelemetry";
import { BatchSpanProcessor } from "@opentelemetry/sdk-trace-base";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";

const TracingLayer = NodeSdk.layer(() => ({
	resource: {
		serviceName: "my-service",
		serviceVersion: "1.0.0",
	},
	spanProcessor: new BatchSpanProcessor(
		new OTLPTraceExporter({
			url: "http://localhost:4318/v1/traces",
		})
	),
}));

// Use in program
const program = myEffect.pipe(Effect.provide(TracingLayer));
```
