# PlatformLogger

The PlatformLogger module provides file-based logging capabilities with configurable formatting, log levels, and file management features.

## Core Concepts

- **File-Based Logging**: Write logs directly to files with automatic handling
- **Configurable Formatting**: Control log output format and structure
- **Log Levels**: Support for multiple severity levels with filtering
- **Integration**: Works seamlessly with Effect's built-in logging system

## Basic File Logging

```typescript
import { PlatformLogger } from "@effect/platform";
import { Logger, Effect } from "effect";

const basicLogging = Effect.gen(function* () {
	yield* Effect.log("Application started");
	yield* Effect.logInfo("User logged in");
	yield* Effect.logWarning("Database connection slow");
	yield* Effect.logError("Failed to save data");
}).pipe(Effect.provide(PlatformLogger.layer("app.log")));
```

## Logger Configuration

```typescript
const configuredLogging = Effect.gen(function* () {
	yield* Effect.log("Configured message");
}).pipe(
	Effect.provide(
		PlatformLogger.layer("app.log", {
			// Custom format function
			format: (entry) => {
				const timestamp = new Date(entry.date).toISOString();
				const level = entry.level._tag.toUpperCase();
				return `[${timestamp}] ${level}: ${entry.message}\n`;
			},

			// Filter log levels
			minimumLogLevel: Logger.LogLevel.Info,
		})
	)
);
```

## Advanced Logging Patterns

### Structured Logging

```typescript
const structuredLogging = Effect.gen(function* () {
	// Add context to logs
	yield* Effect.log("User action").pipe(
		Effect.annotateCurrentSpan("userId", "12345"),
		Effect.annotateCurrentSpan("action", "login")
	);

	// Log with structured data
	yield* Effect.logInfo("Database query executed", {
		query: "SELECT * FROM users",
		duration: "45ms",
		rowCount: 10,
	});
}).pipe(
	Effect.provide(
		PlatformLogger.layer("structured.log", {
			format: (entry) => {
				const data = {
					timestamp: entry.date,
					level: entry.level._tag,
					message: entry.message,
					annotations: entry.annotations,
					spans: entry.spans,
				};
				return JSON.stringify(data) + "\n";
			},
		})
	)
);
```

### Multiple Log Files

```typescript
const multiFileLogging = Effect.gen(function* () {
	// Application logs
	yield* Effect.logInfo("Application event");

	// Error logs (separate file)
	yield* Effect.logError("Critical error occurred");

	// Access logs
	yield* Effect.log("User accessed resource").pipe(Effect.annotateLogs("category", "access"));
}).pipe(
	Effect.provide(
		Layer.mergeAll(
			// Main application log
			PlatformLogger.layer("app.log", {
				format: standardFormat,
				minimumLogLevel: Logger.LogLevel.Info,
			}),

			// Error-only log
			PlatformLogger.layer("error.log", {
				format: errorFormat,
				minimumLogLevel: Logger.LogLevel.Error,
			}),

			// Access log (filtered by annotation)
			PlatformLogger.layer("access.log", {
				format: accessFormat,
				filter: (entry) =>
					entry.annotations.has("category") && entry.annotations.get("category") === "access",
			})
		)
	)
);
```

## Log Rotation and Management

```typescript
const logRotation = {
	checkAndRotate: (logFile: string, maxSizeBytes: number) =>
		Effect.gen(function* () {
			const fs = yield* FileSystem.FileSystem;
			const path = yield* Path.Path;

			const exists = yield* fs.exists(logFile);
			if (!exists) return;

			const stats = yield* fs.stat(logFile);
			if (stats.size > maxSizeBytes) {
				const timestamp = new Date().toISOString().replace(/[:.]/g, "-");
				const rotatedName = `${path.parse(logFile).name}-${timestamp}.log`;

				yield* fs.rename(logFile, rotatedName);
				yield* Effect.logInfo(`Log rotated to ${rotatedName}`);
			}
		}),

	cleanOldLogs: (logDir: string, keepDays: number) =>
		Effect.gen(function* () {
			const fs = yield* FileSystem.FileSystem;
			const path = yield* Path.Path;

			const files = yield* fs.readDirectory(logDir);
			const cutoffDate = new Date(Date.now() - keepDays * 24 * 60 * 60 * 1000);

			for (const file of files) {
				if (file.endsWith(".log")) {
					const filePath = path.join(logDir, file);
					const stats = yield* fs.stat(filePath);

					if (stats.mtime < cutoffDate) {
						yield* fs.remove(filePath);
						yield* Effect.logInfo(`Removed old log file: ${file}`);
					}
				}
			}
		}),
};
```

## Custom Log Formatters

```typescript
const customFormatters = {
	// Simple format
	simple: (entry: Logger.LogEntry) => {
		return `${entry.level._tag}: ${entry.message}\n`;
	},

	// Detailed format
	detailed: (entry: Logger.LogEntry) => {
		const timestamp = new Date(entry.date).toISOString();
		const level = entry.level._tag.padEnd(5);
		const spans =
			entry.spans.length > 0 ? ` [${entry.spans.map((span) => span.label).join(" > ")}]` : "";

		return `${timestamp} ${level} ${entry.message}${spans}\n`;
	},

	// JSON format
	json: (entry: Logger.LogEntry) => {
		const logData = {
			timestamp: entry.date,
			level: entry.level._tag,
			message: entry.message,
			spans: entry.spans.map((span) => ({
				label: span.label,
				timing: span.timing,
			})),
			annotations: Object.fromEntries(entry.annotations),
		};

		return JSON.stringify(logData) + "\n";
	},

	// Colored format (for development)
	colored: (entry: Logger.LogEntry) => {
		const colors = {
			Debug: "\x1b[36m", // Cyan
			Info: "\x1b[32m", // Green
			Warning: "\x1b[33m", // Yellow
			Error: "\x1b[31m", // Red
		};

		const reset = "\x1b[0m";
		const color = colors[entry.level._tag as keyof typeof colors] || "";

		return `${color}[${entry.level._tag}]${reset} ${entry.message}\n`;
	},
};
```

## Practical Examples

### Application Logger Service

```typescript
class AppLogger {
	static layer = (logFile: string) =>
		PlatformLogger.layer(logFile, {
			format: customFormatters.detailed,
			minimumLogLevel: Logger.LogLevel.Info,
		});

	static withRotation = (logFile: string, maxSizeMB: number = 10) =>
		Effect.gen(function* () {
			// Check rotation before each log session
			yield* logRotation.checkAndRotate(logFile, maxSizeMB * 1024 * 1024);

			return yield* Effect.provide(Effect.unit, AppLogger.layer(logFile));
		});

	static logRequest = (method: string, url: string, status: number, duration: number) =>
		Effect.log(`${method} ${url} ${status} ${duration}ms`).pipe(
			Effect.annotateLogs("type", "request"),
			Effect.annotateLogs("method", method),
			Effect.annotateLogs("status", status.toString())
		);

	static logError = (error: Error, context?: Record<string, unknown>) =>
		Effect.logError(error.message).pipe(
			Effect.annotateLogs("error", error.name),
			Effect.annotateLogs("stack", error.stack || ""),
			context ? Effect.annotateLogs("context", JSON.stringify(context)) : Effect.unit
		);
}
```

### Development vs Production Logging

```typescript
const createLoggerLayer = (env: "development" | "production") => {
	if (env === "development") {
		return PlatformLogger.layer("dev.log", {
			format: customFormatters.colored,
			minimumLogLevel: Logger.LogLevel.Debug,
		});
	} else {
		return Layer.mergeAll(
			// Application logs
			PlatformLogger.layer("app.log", {
				format: customFormatters.json,
				minimumLogLevel: Logger.LogLevel.Info,
			}),

			// Error logs
			PlatformLogger.layer("error.log", {
				format: customFormatters.json,
				minimumLogLevel: Logger.LogLevel.Error,
			})
		);
	}
};

const app = Effect.gen(function* () {
	yield* Effect.logDebug("Debug information");
	yield* Effect.logInfo("Application started");
	yield* Effect.logError("Something went wrong");
}).pipe(Effect.provide(createLoggerLayer(process.env.NODE_ENV as any)));
```

### Centralized Logging Service

```typescript
const CentralizedLogger = {
	create: (config: {
		appLog: string;
		errorLog: string;
		accessLog: string;
		maxSizeMB: number;
		retentionDays: number;
	}) =>
		Effect.gen(function* () {
			// Setup log rotation
			const rotateTask = Effect.schedule(
				Effect.gen(function* () {
					yield* logRotation.checkAndRotate(config.appLog, config.maxSizeMB * 1024 * 1024);
					yield* logRotation.checkAndRotate(config.errorLog, config.maxSizeMB * 1024 * 1024);
					yield* logRotation.checkAndRotate(config.accessLog, config.maxSizeMB * 1024 * 1024);
				}),
				Schedule.fixed("1 hour")
			);

			// Setup cleanup task
			const cleanupTask = Effect.schedule(
				logRotation.cleanOldLogs("logs", config.retentionDays),
				Schedule.fixed("1 day")
			);

			// Start background tasks
			yield* Effect.fork(rotateTask);
			yield* Effect.fork(cleanupTask);

			return Layer.mergeAll(
				PlatformLogger.layer(config.appLog, {
					format: customFormatters.json,
				}),
				PlatformLogger.layer(config.errorLog, {
					format: customFormatters.json,
					minimumLogLevel: Logger.LogLevel.Error,
				}),
				PlatformLogger.layer(config.accessLog, {
					format: customFormatters.simple,
					filter: (entry) =>
						entry.annotations.has("type") && entry.annotations.get("type") === "access",
				})
			);
		}),
};
```

## Integration with Effect Tracing

```typescript
const tracingLogger = Effect.gen(function* () {
	yield* Effect.withSpan("user-operation", { kind: "server" })(
		Effect.gen(function* () {
			yield* Effect.logInfo("Starting user operation");

			yield* Effect.withSpan("database-query")(
				Effect.gen(function* () {
					yield* Effect.logDebug("Executing database query");
					yield* Effect.sleep("100 millis"); // Simulate query
					yield* Effect.logDebug("Query completed");
				})
			);

			yield* Effect.logInfo("User operation completed");
		})
	);
}).pipe(
	Effect.provide(
		PlatformLogger.layer("trace.log", {
			format: (entry) => {
				const spans = entry.spans
					.map((span) => `${span.label}(${span.timing.start}ms)`)
					.join(" > ");

				return `[${entry.level._tag}] ${spans}: ${entry.message}\n`;
			},
		})
	)
);
```

## Best Practices

- Use appropriate log levels to control verbosity in different environments
- Implement log rotation to prevent disk space issues
- Use structured logging (JSON) in production for easier parsing
- Add meaningful annotations and context to log entries
- Separate different types of logs into different files
- Configure minimum log levels based on environment
- Monitor log file sizes and implement cleanup strategies
- Use spans and tracing for complex operation logging
- Consider performance impact of logging in high-throughput applications
- Sanitize sensitive data before logging
