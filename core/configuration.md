# Configuration Management

Effect's configuration system provides a declarative way to specify and manage application settings with flexible loading, validation, and type safety.

## Core Concepts

### Config Frontend vs Backend

- **Config**: Frontend for defining configuration requirements
- **ConfigProvider**: Backend for loading configuration from various sources

### Key Benefits

- **Type Safety**: Configuration values are strongly typed
- **Validation**: Built-in and custom validation rules
- **Multiple Sources**: Environment variables, files, nested configurations
- **Declarative**: Describe what you need, not how to get it

## Built-in Config Types

```typescript
import { Config } from "effect";

// Basic types
const host = Config.string("HOST"); // string
const port = Config.number("PORT"); // number (float)
const debug = Config.boolean("DEBUG"); // boolean
const maxRetries = Config.integer("MAX_RETRIES"); // integer
const startDate = Config.date("START_DATE"); // Date object
const apiKey = Config.redacted("API_KEY"); // Redacted<string>
```

## Basic Usage

```typescript
const appConfig = Effect.gen(function* () {
	const host = yield* Config.string("HOST");
	const port = yield* Config.number("PORT");
	const apiKey = yield* Config.redacted("API_KEY");

	console.log(`Server will run on ${host}:${port}`);
	// apiKey is redacted and won't appear in logs

	return { host, port, apiKey };
});

// Run with environment variables
// HOST=localhost PORT=3000 API_KEY=secret node app.js
Effect.runSync(appConfig);
```

## Configuration Sources

### Environment Variables (Default)

```typescript
// Reads from process.env by default
const config = Config.string("SUPABASE_URL");
```

### Nested Configuration

```typescript
// Reads from nested environment variables
const dbConfig = Config.nested(
	Config.all({
		host: Config.string("HOST"),
		port: Config.integer("PORT"),
		database: Config.string("NAME"),
	}),
	"DATABASE"
);
// Reads: DATABASE_HOST, DATABASE_PORT, DATABASE_NAME
```

### Custom Providers

```typescript
// From JSON file
const jsonProvider = ConfigProvider.fromJson({
	host: "localhost",
	port: 3000,
	database: {
		url: "postgresql://...",
		poolSize: 10,
	},
});

// From Map
const mapProvider = ConfigProvider.fromMap(
	new Map([
		["HOST", "localhost"],
		["PORT", "3000"],
	])
);
```

## Validation and Transformation

### Default Values

```typescript
const config = Config.number("PORT").pipe(Config.withDefault(8080));
// Uses 8080 if PORT is not set
```

### Custom Validation

```typescript
const validatedPort = Config.integer("PORT").pipe(
	Config.validate({
		message: "Port must be between 1024 and 65535",
		validation: (port) => port >= 1024 && port <= 65535,
	})
);

const validatedEmail = Config.string("ADMIN_EMAIL").pipe(
	Config.validate({
		message: "Must be a valid email address",
		validation: (email) => email.includes("@") && email.includes("."),
	})
);
```

### Complex Validation

```typescript
const databaseConfig = Config.all({
	host: Config.string("DB_HOST"),
	port: Config.integer("DB_PORT"),
	username: Config.string("DB_USER"),
	password: Config.redacted("DB_PASSWORD"),
}).pipe(
	Config.validate({
		message: "Invalid database configuration",
		validation: (config) => {
			// Custom validation logic
			if (config.host === "localhost" && config.port < 1024) {
				return false;
			}
			return true;
		},
	})
);
```

## Working with Redacted Values

Redacted values hide sensitive information from logs and debug output:

```typescript
const sensitiveConfig = Effect.gen(function* () {
	const apiKey = yield* Config.redacted("API_KEY");
	const dbPassword = yield* Config.redacted("DB_PASSWORD");

	console.log({ apiKey, dbPassword });
	// Output: { apiKey: <redacted>, dbPassword: <redacted> }

	// Access actual values when needed
	const actualKey = Redacted.value(apiKey);
	const actualPassword = Redacted.value(dbPassword);

	return { apiKey: actualKey, password: actualPassword };
});
```

## Complex Configuration Types

### Arrays

```typescript
// Comma-separated values
const allowedOrigins = Config.array(Config.string("ALLOWED_ORIGINS"));
// ALLOWED_ORIGINS=http://localhost:3000,https://example.com

// Custom separator
const tags = Config.array(Config.string("TAGS"), "|");
// TAGS=urgent|important|production
```

### Objects

```typescript
const serverConfig = Config.all({
	host: Config.string("HOST").pipe(Config.withDefault("localhost")),
	port: Config.integer("PORT").pipe(Config.withDefault(3000)),
	ssl: Config.boolean("SSL").pipe(Config.withDefault(false)),
	cors: Config.all({
		enabled: Config.boolean("CORS_ENABLED").pipe(Config.withDefault(true)),
		origins: Config.array(Config.string("CORS_ORIGINS")),
	}),
});
```

### HashSets and HashMaps

```typescript
// Unique values
const features = Config.hashSet(Config.string("FEATURES"));
// FEATURES=auth,payments,notifications

// Key-value pairs
const headers = Config.hashMap(Config.string("HEADERS"), ":");
// HEADERS=Content-Type:application/json,Authorization:Bearer token
```

## Configuration Providers

### Layer-based Configuration

```typescript
const ConfigLayer = Layer.effect(
	ConfigProvider.ConfigProvider,
	Effect.gen(function* () {
		// Load from multiple sources
		const envProvider = ConfigProvider.fromEnv();
		const fileProvider = yield* ConfigProvider.fromJsonFile("config.json");

		// Combine providers (env takes precedence)
		return ConfigProvider.orElse(envProvider, fileProvider);
	})
);

const app = Effect.gen(function* () {
	const config = yield* Config.string("APP_NAME");
	return `Hello from ${config}`;
}).pipe(Effect.provide(ConfigLayer));
```

### Scoped Configuration

```typescript
const DatabaseConfigProvider = ConfigProvider.nested(ConfigProvider.fromEnv(), "DATABASE");

const program = Effect.gen(function* () {
	const host = yield* Config.string("HOST"); // DATABASE_HOST
	const port = yield* Config.integer("PORT"); // DATABASE_PORT
	return { host, port };
}).pipe(Effect.provideService(ConfigProvider.ConfigProvider, DatabaseConfigProvider));
```

## Practical Examples

### Web Server Configuration

```typescript
interface ServerConfig {
	host: string;
	port: number;
	ssl: {
		enabled: boolean;
		cert?: string;
		key?: string;
	};
	database: {
		url: string;
		poolSize: number;
	};
	redis: {
		url: string;
		ttl: number;
	};
}

const loadServerConfig = (): Effect.Effect<ServerConfig> =>
	Config.all({
		host: Config.string("HOST").pipe(Config.withDefault("localhost")),
		port: Config.integer("PORT").pipe(
			Config.withDefault(3000),
			Config.validate({
				message: "Port must be between 1 and 65535",
				validation: (p) => p > 0 && p <= 65535,
			})
		),
		ssl: Config.all({
			enabled: Config.boolean("SSL_ENABLED").pipe(Config.withDefault(false)),
			cert: Config.optional(Config.string("SSL_CERT")),
			key: Config.optional(Config.string("SSL_KEY")),
		}),
		database: Config.all({
			url: Config.string("SUPABASE_URL"),
			poolSize: Config.integer("DB_POOL_SIZE").pipe(Config.withDefault(10)),
		}),
		redis: Config.all({
			url: Config.string("REDIS_URL"),
			ttl: Config.integer("REDIS_TTL").pipe(Config.withDefault(3600)),
		}),
	});
```

### Environment-specific Configuration

```typescript
const environmentConfig = Effect.gen(function* () {
	const env = yield* Config.string("NODE_ENV").pipe(Config.withDefault("development"));

	const baseConfig = yield* Config.all({
		appName: Config.string("APP_NAME"),
		version: Config.string("APP_VERSION"),
	});

	const envSpecific =
		env === "production"
			? yield* Config.all({
					logLevel: Config.literal("info", "warn", "error")("LOG_LEVEL"),
					debug: Config.succeed(false),
					cors: Config.succeed(false),
				})
			: yield* Config.all({
					logLevel: Config.literal("debug", "info", "warn", "error")("LOG_LEVEL"),
					debug: Config.boolean("DEBUG").pipe(Config.withDefault(true)),
					cors: Config.boolean("CORS").pipe(Config.withDefault(true)),
				});

	return { ...baseConfig, ...envSpecific, environment: env };
});
```

### Configuration Validation Service

```typescript
class ConfigValidationService extends Context.Tag("ConfigValidation")<
	ConfigValidationService,
	{
		readonly validate: <A>(config: Config.Config<A>) => Effect.Effect<A, ConfigError>;
		readonly loadRequired: <A>(config: Config.Config<A>) => Effect.Effect<A, ConfigError>;
	}
>() {}

const ConfigValidationLive = Layer.succeed(ConfigValidationService, {
	validate: (config) =>
		Effect.gen(function* () {
			try {
				return yield* config;
			} catch (error) {
				yield* Effect.logError(`Configuration validation failed: ${error}`);
				return yield* Effect.fail(new ConfigError(error));
			}
		}),

	loadRequired: (config) =>
		Effect.gen(function* () {
			const result = yield* config.pipe(
				Effect.catchAll((error) =>
					Effect.gen(function* () {
						yield* Effect.logFatal(`Required configuration missing: ${error}`);
						return yield* Effect.die(error);
					})
				)
			);
			return result;
		}),
});
```

## Error Handling

```typescript
const robustConfig = Effect.gen(function* () {
	const config = yield* Config.string("REQUIRED_CONFIG").pipe(
		Effect.catchTag("ConfigError", (error) =>
			Effect.gen(function* () {
				yield* Effect.logError(`Config error: ${error.message}`);
				// Provide fallback or fail gracefully
				return yield* Effect.fail(new ApplicationError("Configuration failed"));
			})
		)
	);
	return config;
});
```

## Best Practices

### 1. Use Type-Safe Configuration

```typescript
// ✅ Good - structured configuration
const appConfig = Config.all({
	server: Config.all({
		host: Config.string("HOST"),
		port: Config.integer("PORT"),
	}),
	database: Config.all({
		url: Config.string("SUPABASE_URL"),
		poolSize: Config.integer("DB_POOL_SIZE"),
	}),
});

// ❌ Avoid - scattered config loading
const host = yield * Config.string("HOST");
const port = yield * Config.integer("PORT");
const dbUrl = yield * Config.string("SUPABASE_URL");
// ... scattered throughout codebase
```

### 2. Provide Sensible Defaults

```typescript
const config = Config.all({
	logLevel: Config.string("LOG_LEVEL").pipe(Config.withDefault("info")),
	timeout: Config.integer("TIMEOUT").pipe(Config.withDefault(5000)),
	retries: Config.integer("MAX_RETRIES").pipe(Config.withDefault(3)),
});
```

### 3. Validate Critical Configuration

```typescript
const criticalConfig = Config.all({
	apiKey: Config.redacted("API_KEY").pipe(
		Config.validate({
			message: "API key must be at least 32 characters",
			validation: (key) => Redacted.value(key).length >= 32,
		})
	),
	databaseUrl: Config.string("SUPABASE_URL").pipe(
		Config.validate({
			message: "Must be a valid database URL",
			validation: (url) => url.startsWith("postgresql://") || url.startsWith("mysql://"),
		})
	),
});
```

### 4. Use Redacted for Sensitive Values

```typescript
// ✅ Good - sensitive values are redacted
const secrets = Config.all({
	apiKey: Config.redacted("API_KEY"),
	dbPassword: Config.redacted("DB_PASSWORD"),
	jwtSecret: Config.redacted("JWT_SECRET"),
});

// ❌ Avoid - sensitive values in plain text
const badSecrets = Config.all({
	apiKey: Config.string("API_KEY"), // Will appear in logs!
	dbPassword: Config.string("DB_PASSWORD"), // Security risk!
});
```

## Next Steps

Learn about:

- [Runtime System](runtime.md) for executing Effect programs
- [Services & Layers](../requirements-management/) for dependency injection
- [Error Management](../error-management/) for handling configuration errors
