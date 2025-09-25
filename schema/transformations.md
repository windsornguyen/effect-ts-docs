# Schema Transformations

**Purpose**: Convert between different representations while maintaining type safety.

## Transform (Infallible)

```typescript
// String to Date
const DateFromString = S.transform(S.String, S.Date, {
	decode: (s) => new Date(s),
	encode: (d) => d.toISOString(),
});

// Boolean from string literals
const BooleanFromString = S.transform(S.Literal("yes", "no"), S.Boolean, {
	decode: (s) => s === "yes",
	encode: (b) => (b ? "yes" : "no"),
});
```

## Transform with Validation

```typescript
const PositiveInt = S.transformOrFail(S.Number, S.Number.pipe(S.int(), S.positive()), {
	decode: (n) =>
		n > 0 && Number.isInteger(n)
			? ParseResult.succeed(n)
			: ParseResult.fail(new ParseResult.Type(ast, n)),
	encode: ParseResult.succeed,
});
```

## Async Transformations

```typescript
// Validate against external API
const ValidatedUserId = S.transformOrFail(S.String, S.String.pipe(S.brand("UserId")), {
	decode: (id) =>
		Effect.tryPromise({
			try: () => fetch(`/api/users/${id}`),
			catch: () => new ParseResult.Type(ast, id, "User not found"),
		}).pipe(Effect.map(() => id)),
});
```
