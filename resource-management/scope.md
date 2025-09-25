# Scope

**Purpose**: Manages resource lifecycles with automatic cleanup guarantees.

## Core Concepts

- Represents resource lifetime
- Automatic cleanup on scope close
- Finalizers for custom cleanup logic
- Safe resource composition

## Basic Scope Usage

```typescript
// Scoped effect
const program = Effect.scoped(
	Effect.gen(function* () {
		// Resources acquired here
		const resource = yield* acquireResource();

		// Use resource
		yield* useResource(resource);

		// Automatic cleanup when scope ends
	})
);

// Manual scope management
const manual = Effect.gen(function* () {
	const scope = yield* Scope.make();

	// Use scope
	const result = yield* program.pipe(Effect.provideService(Scope.Scope, scope));

	// Close scope manually
	yield* Scope.close(scope, Exit.succeed(result));

	return result;
});
```

## Finalizers

### Adding Finalizers

```typescript
const withResource = Effect.gen(function* () {
	// Acquire resource
	const file = yield* openFile("data.txt");

	// Add finalizer for cleanup
	yield* Effect.addFinalizer((exit) =>
		Effect.sync(() => {
			console.log(`Closing file. Exit: ${exit._tag}`);
			file.close();
		})
	);

	// Use resource
	return yield* readFile(file);
});

// Finalizer with exit handling
yield *
	Effect.addFinalizer((exit) =>
		Exit.match(exit, {
			onFailure: (cause) => Console.log(`Cleanup after failure: ${cause}`),
			onSuccess: () => Console.log("Normal cleanup"),
		})
	);
```

### Finalizer Ordering

```typescript
// Finalizers execute in reverse order
const program = Effect.gen(function* () {
	yield* Effect.addFinalizer(() => Console.log("3"));
	yield* Effect.addFinalizer(() => Console.log("2"));
	yield* Effect.addFinalizer(() => Console.log("1"));

	return "done";
});
// Output: 1, 2, 3
```

## Resource Patterns

### Acquire-Use-Release

```typescript
const acquireRelease = <A, E, R>(
	acquire: Effect.Effect<A, E, R>,
	release: (a: A) => Effect.Effect<void>
) =>
	Effect.acquireRelease(acquire, (a, exit) =>
		release(a).pipe(Effect.tapError((error) => Console.error(`Release failed: ${error}`)))
	);

// Usage
const withConnection = acquireRelease(openConnection(), (conn) => closeConnection(conn));
```

### Scoped Resources

```typescript
// Define scoped resource
const FileHandle = class extends Context.Tag("FileHandle")<
	FileHandle,
	{ readonly read: () => Effect.Effect<string> }
>() {};

// Scoped layer
const FileHandleLive = Layer.scoped(
	FileHandle,
	Effect.gen(function* () {
		const handle = yield* openFile("data.txt");

		yield* Effect.addFinalizer(() => Effect.sync(() => handle.close()));

		return {
			read: () => Effect.sync(() => handle.read()),
		};
	})
);
```

## Resource Pool Pattern

```typescript
const ConnectionPool = class extends Context.Tag("ConnectionPool")<
	ConnectionPool,
	{
		readonly acquire: Effect.Effect<Connection, PoolError, Scope.Scope>;
		readonly size: Effect.Effect<number>;
	}
>() {};

const ConnectionPoolLive = Layer.scoped(
	ConnectionPool,
	Effect.gen(function* () {
		const connections = yield* Ref.make<Connection[]>([]);
		const available = yield* Queue.bounded<Connection>(10);

		// Initialize pool
		yield* Effect.all(
			Array.from({ length: 10 }, () =>
				Effect.gen(function* () {
					const conn = yield* createConnection();
					yield* Queue.offer(available, conn);
					yield* Ref.update(connections, (cs) => [...cs, conn]);
				})
			)
		);

		// Cleanup all connections
		yield* Effect.addFinalizer(() =>
			Effect.gen(function* () {
				const conns = yield* Ref.get(connections);
				yield* Effect.all(conns.map((conn) => closeConnection(conn)));
			})
		);

		return {
			acquire: Effect.gen(function* () {
				const conn = yield* Queue.take(available);

				// Return connection on scope close
				yield* Effect.addFinalizer(() => Queue.offer(available, conn));

				return conn;
			}),
			size: Queue.size(available),
		};
	})
);
```

## Nested Scopes

```typescript
const nestedScopes = Effect.gen(function* () {
	console.log("Outer scope start");

	yield* Effect.addFinalizer(() => Console.log("Outer finalizer"));

	const result = yield* Effect.scoped(
		Effect.gen(function* () {
			console.log("Inner scope start");

			yield* Effect.addFinalizer(() => Console.log("Inner finalizer"));

			return "inner result";
		})
	);

	console.log("After inner scope");
	return result;
});
// Output:
// Outer scope start
// Inner scope start
// Inner finalizer
// After inner scope
// Outer finalizer
```

## Best Practices

1. Always use scoped effects for resources
2. Add finalizers immediately after acquisition
3. Handle finalizer failures gracefully
4. Use `acquireRelease` for simple patterns
5. Leverage scoped services for complex resources
6. Test interruption scenarios
