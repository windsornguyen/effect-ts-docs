# Option

**Purpose**: Represents optional values - either present (`Some`) or absent (`None`).

## When to Use

- Initial values that may not exist
- Partial functions with potentially missing results
- Optional fields in data structures
- Replace null/undefined checks

## Creation

```typescript
Option.some(42); // Some(42)
Option.none(); // None
Option.fromNullable(value); // Convert nullable
Option.liftPredicate((x) => x > 0)(5); // Some(5)
```

## Transformations

```typescript
const doubled = option.pipe(
	Option.map((x) => x * 2),
	Option.filter((x) => x > 10),
	Option.flatMap((x) => Option.some(x + 1))
);
```

## Extraction

```typescript
// Pattern matching
Option.match(option, {
	onSome: (value) => `Got: ${value}`,
	onNone: () => "No value",
});

// With default
Option.getOrElse(option, () => 0);
```
