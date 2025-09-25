# Pattern Matching

**Purpose**: Type-safe conditional logic with exhaustive case handling.

## Basic Pattern Matching

```typescript
import { Match } from "effect";

// Type matching
const describeValue = Match.type<string | number | boolean>().pipe(
	Match.when(Match.string, (s) => `string: "${s}"`),
	Match.when(Match.number, (n) => `number: ${n}`),
	Match.when(Match.boolean, (b) => `boolean: ${b}`),
	Match.exhaustive
);

describeValue("hello"); // "string: \"hello\""
describeValue(42); // "number: 42"
```

## Tagged Union Matching

```typescript
type Result<A> =
	| { _tag: "loading" }
	| { _tag: "success"; data: A }
	| { _tag: "error"; error: Error };

const renderResult = <A>(result: Result<A>) =>
	Match.value(result).pipe(
		Match.tag("loading", () => "Loading..."),
		Match.tag("success", ({ data }) => `Success: ${data}`),
		Match.tag("error", ({ error }) => `Error: ${error.message}`),
		Match.exhaustive
	);

// Group tags
const isComplete = <A>(result: Result<A>) =>
	Match.value(result).pipe(
		Match.tag("success", "error", () => true),
		Match.tag("loading", () => false),
		Match.exhaustive
	);
```

## Advanced Patterns

```typescript
// With predicates
const classifyNumber = Match.type<number>().pipe(
	Match.when(
		(n) => n === 0,
		() => "zero"
	),
	Match.when(
		(n) => n > 0,
		() => "positive"
	),
	Match.when(
		(n) => n < 0,
		() => "negative"
	),
	Match.exhaustive
);

// Excluding values
const matchNonEmpty = Match.type<string>().pipe(
	Match.not("", (s) => `non-empty: ${s}`),
	Match.orElse(() => "empty string")
);

// Return type annotation
const calculate = Match.type<{ op: string; a: number; b: number }>().pipe(
	Match.withReturnType<number>(),
	Match.when({ op: "add" }, ({ a, b }) => a + b),
	Match.when({ op: "mul" }, ({ a, b }) => a * b),
	Match.orElse(() => 0)
);
```
