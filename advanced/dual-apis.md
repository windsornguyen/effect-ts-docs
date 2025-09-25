# Dual APIs

**Purpose**: Functions with two signatures for flexibility in usage.

## Understanding Dual APIs

```typescript
// Function signature with dual API
declare const map: {
	// Data-last (for piping)
	<A, B>(f: (a: A) => B): <E, R>(self: Effect<A, E, R>) => Effect<B, E, R>;

	// Data-first (direct call)
	<A, E, R, B>(self: Effect<A, E, R>, f: (a: A) => B): Effect<B, E, R>;
};
```

## Usage Patterns

```typescript
// Data-last with pipe (complex chains)
const result1 = pipe(
	Effect.succeed(1),
	Effect.map((n) => n + 1),
	Effect.map((n) => n * 2),
	Effect.map((n) => `Result: ${n}`)
);

// Data-first (simple operations)
const doubled = Effect.map(Effect.succeed(5), (n) => n * 2);

// Real-world example
const processUser = (userId: UserId) =>
	pipe(
		fetchUser(userId),
		Effect.map((user) => ({ ...user, lastSeen: Date.now() })),
		Effect.flatMap(updateUser),
		Effect.tap((user) => logActivity(user.id))
	);

// vs simpler operation
const userName = Effect.map(userEffect, (user) => user.name);
```

## Guidelines

### Graceful Application Execution

```typescript
import { NodeRuntime } from "@effect/platform-node";

const program = pipe(
	Effect.sync(() => console.log("Starting...")),
	Effect.flatMap(() => mainLogic),
	Effect.ensuring(Effect.sync(() => console.log("Cleanup"))),
	Effect.scoped
);

// Use platform-specific runtime
NodeRuntime.runMain(program);
```

### Explicit Function Calls

```typescript
// ✅ ALWAYS use explicit functions
Effect.map(value, (x) => transform(x));
Effect.filter(list, (item) => predicate(item));

// ❌ AVOID point-free style
Effect.map(value, transform);
Effect.filter(list, predicate);

// Why? Prevents:
// - Type inference issues
// - Unclear stack traces
// - Function overload problems
// - Debugging difficulties
```

## Best Practices Summary

1. **Use branded types** for domain modeling
2. **Pattern match** for complex conditionals
3. **Choose dual API variant** based on context
4. **Write explicit code** over clever abstractions
5. **Use platform runtimes** for proper lifecycle

## Common Patterns

```typescript
// Domain modeling with brands
type CustomerId = string & Brand.Brand<"CustomerId">;
type OrderId = string & Brand.Brand<"OrderId">;
type Amount = number & Brand.Brand<"Amount">;

// Exhaustive error handling
const handleError = (error: AppError) =>
	Match.value(error).pipe(
		Match.tag("NetworkError", () => retry(3)),
		Match.tag("ValidationError", () => Effect.fail(error)),
		Match.tag("AuthError", () => redirectToLogin()),
		Match.exhaustive
	);

// Flexible API usage
const transform = isComplexChain
	? pipe(data, Effect.map(f1), Effect.map(f2))
	: Effect.map(data, simpleTransform);
```
