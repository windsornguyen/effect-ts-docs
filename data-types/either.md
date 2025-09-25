# Either

**Purpose**: Represents exclusive choice between success (`Right`) or failure (`Left`).

## When to Use

- Simple error handling
- Validation operations
- Functions that can fail
- Alternative to exceptions

## Creation

```typescript
Either.right(42); // Success
Either.left("error"); // Failure
Either.try(() => JSON.parse(str)); // Catch exceptions
```

## Transformations

```typescript
either.pipe(
	Either.map((x) => x * 2), // Transform Right
	Either.mapLeft((e) => `Error: ${e}`), // Transform Left
	Either.mapBoth({
		onLeft: (e) => new Error(e),
		onRight: (v) => v.toString(),
	})
);
```

## Validation Pattern

```typescript
const validateAge = (age: number) => (age >= 18 ? Either.right(age) : Either.left("Must be 18+"));

const validateEmail = (email: string) =>
	email.includes("@") ? Either.right(email) : Either.left("Invalid email");

// Combine validations
const validateUser = (age: number, email: string) =>
	Either.all({
		age: validateAge(age),
		email: validateEmail(email),
	});
```

## Pattern Matching

```typescript
Either.match(result, {
	onLeft: (error) => console.error(error),
	onRight: (value) => console.log(value),
});
```
