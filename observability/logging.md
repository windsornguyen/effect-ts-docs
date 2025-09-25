# Logging

**Purpose**: Structured, performance-optimized logging with dynamic control.

## Basic Logging

```typescript
// Log levels
Effect.log("info message"); // INFO (default)
Effect.logDebug("debug details"); // DEBUG
Effect.logWarning("warning"); // WARNING
Effect.logError("error occurred"); // ERROR
Effect.logFatal("critical issue"); // FATAL

// With context
Effect.log("Processing order").pipe(
	Effect.annotateLogs("orderId", "12345"),
	Effect.annotateLogs("userId", "user-789")
);
```

## Log Levels Configuration

```typescript
import { Logger, LogLevel } from "effect";

// Set minimum log level
const program = myEffect.pipe(Logger.withMinimumLogLevel(LogLevel.Info));

// Per-environment configuration
const productionLogger = Logger.withMinimumLogLevel(
	process.env.NODE_ENV === "production" ? LogLevel.Warning : LogLevel.Debug
);
```

## Structured Logging

```typescript
// Add persistent annotations
const serviceLayer = Layer.effect(
	Logger.Logger,
	Effect.map(Logger.Logger, (logger) =>
		logger.pipe(
			Logger.withAnnotations({
				service: "payment-service",
				version: "1.0.0",
			})
		)
	)
);

// Custom logger
const jsonLogger = Logger.make(({ logLevel, message, annotations, timestamp }) => {
	console.log(
		JSON.stringify({
			level: logLevel.label,
			message,
			...annotations,
			timestamp,
		})
	);
});
```

## Span Integration

```typescript
// Convert logs to span events
Effect.logInfo("Processing started").pipe(
	Effect.withSpan("process-order", {
		logToSpanEvents: true,
	})
);
```
