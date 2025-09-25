# Layers

**Purpose**: Constructors for services that manage complex dependencies and initialization.

**Layer Type**: `Layer<RequirementsOut, Error, RequirementsIn>`

## Creating Layers

```typescript
// Simple layer (no dependencies)
const ConfigLive = Layer.succeed(Config, {
	apiUrl: "https://api.example.com",
	timeout: 5000,
});

// Layer from effect
const RandomLive = Layer.effect(
	Random,
	Effect.succeed({
		next: Effect.sync(Math.random),
		nextInt: (min, max) => Effect.sync(() => Math.floor(Math.random() * (max - min + 1)) + min),
	})
);

// Layer with dependencies
const LoggerLive = Layer.effect(
	Logger,
	Effect.gen(function* () {
		const config = yield* Config;

		return {
			log: (message) =>
				Effect.sync(() => {
					if (config.logLevel !== "SILENT") {
						console.log(`[${new Date().toISOString()}] ${message}`);
					}
				}),
			error: (message) =>
				Effect.sync(() => {
					console.error(`[ERROR] ${message}`);
				}),
		};
	})
);
```

## Layer Composition

```typescript
// Merge layers (combine services)
const AppLayer = Layer.merge(ConfigLive, Layer.merge(RandomLive, LoggerLive));

// Sequential composition
const DatabaseLayer = pipe(
	ConfigLive,
	Layer.provide(ConnectionPoolLive),
	Layer.provide(DatabaseLive)
);

// Using layers
const program = Effect.gen(function* () {
	const db = yield* Database;
	return yield* db.query("SELECT * FROM users");
});

const runnable = Effect.provide(program, DatabaseLayer);
```

## Advanced Patterns

### Scoped Layers (Resource Management)

```typescript
const FileSystemLive = Layer.scoped(
	FileSystem,
	Effect.gen(function* () {
		const handle = yield* openFileHandle();

		yield* Effect.addFinalizer(() => Effect.sync(() => handle.close()));

		return {
			read: (path) => Effect.sync(() => handle.read(path)),
			write: (path, data) => Effect.sync(() => handle.write(path, data)),
		};
	})
);
```

### Layer from Class

```typescript
class LoggerImpl implements Logger.Service {
	constructor(private config: Config.Service) {}

	log(message: string) {
		return Effect.sync(() => {
			console.log(`[${this.config.env}] ${message}`);
		});
	}
}

const LoggerLive = Layer.effect(
	Logger,
	Effect.map(Config, (config) => new LoggerImpl(config))
);
```

## Complex Example

```typescript
// Layer with complex setup
const DatabaseLive = Layer.scoped(
  Database,
  Effect.gen(function* () {
    const config = yield* Config
    const pool = yield* createConnectionPool(config.database)

    yield* Effect.addFinalizer(() =>
      Effect.sync(() => pool.end())
    )

    return {
      query: (sql) => Effect.tryPromise({
        try: () => pool.query(sql),
        catch: (e) => new DbError({ cause: e })
      }),
      transaction: (fn) => // ... implementation
    }
  })
)

// Application layer
const MainLayer = Layer.merge(
  ConfigLive,
  Layer.merge(LoggerLive, DatabaseLive)
)

Effect.runPromise(Effect.provide(program, MainLayer))
```

## Testing with Layers

```typescript
// Test layer
const DatabaseTest = Layer.succeed(Database, {
	query: () => Effect.succeed([{ id: 1, name: "Test User" }]),
	transaction: (fn) => fn(mockTransaction),
});

// Run tests with test layer
const test = Effect.provide(program, DatabaseTest);
```

## Best Practices

- Keep service interfaces minimal and focused
- Handle complex dependencies in layers, not services
- Use scoped layers for resource management
- Compose layers to build application architecture
- Replace layers for testing, not services
