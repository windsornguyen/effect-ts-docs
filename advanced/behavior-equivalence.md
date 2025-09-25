# Equivalence

Equivalence provides a flexible way to define when two values should be considered equivalent, going beyond simple equality checks.

## Core Concept

```typescript
import { Equivalence } from "effect";

// An Equivalence<A> is essentially:
type Equivalence<A> = (self: A, that: A) => boolean;
```

## Built-in Equivalences

```typescript
// Primitive types
Equivalence.string("hello", "hello"); // true
Equivalence.number(42, 42); // true
Equivalence.boolean(true, true); // true

// Date comparison (by timestamp)
const date1 = new Date(2024, 0, 1);
const date2 = new Date(2024, 0, 1);
Equivalence.Date(date1, date2); // true
```

## Creating Custom Equivalences

```typescript
interface User {
	id: number;
	name: string;
	email: string;
}

// Compare users by ID
const userById = Equivalence.mapInput(Equivalence.number, (user: User) => user.id);

// Compare users by email (case-insensitive)
const userByEmail = Equivalence.mapInput(Equivalence.string, (user: User) =>
	user.email.toLowerCase()
);

// Usage
const user1: User = { id: 1, name: "Alice", email: "alice@example.com" };
const user2: User = { id: 1, name: "Alice Smith", email: "ALICE@example.com" };

userById(user1, user2); // true (same ID)
userByEmail(user1, user2); // true (same email, case-insensitive)
```

## Combining Equivalences

```typescript
import { Data } from "effect";

// Using Data.struct for structural equivalence
const PersonEquivalence = Equivalence.struct({
	name: Equivalence.string,
	age: Equivalence.number,
});

// Array equivalence
const numbersEquivalence = Equivalence.array(Equivalence.number);
numbersEquivalence([1, 2, 3], [1, 2, 3]); // true

// Tuple equivalence
const tupleEquivalence = Equivalence.tuple(Equivalence.string, Equivalence.number);
tupleEquivalence(["hello", 42], ["hello", 42]); // true
```

## Advanced Patterns

```typescript
// Custom equivalence for complex objects
interface Product {
	id: string;
	price: number;
	discount?: number;
}

const productEquivalence = Equivalence.make<Product>((a, b) => {
	// Same ID
	if (a.id !== b.id) return false;

	// Compare effective price
	const priceA = a.price * (1 - (a.discount ?? 0));
	const priceB = b.price * (1 - (b.discount ?? 0));

	// Consider equivalent if prices are within 0.01
	return Math.abs(priceA - priceB) < 0.01;
});
```

## Using with Data Structures

```typescript
import { HashSet, HashMap } from "effect";

// Create a HashSet with custom equivalence
const userSet = HashSet.empty<User>().pipe(
	HashSet.add({ id: 1, name: "Alice", email: "alice@example.com" }),
	HashSet.add({ id: 1, name: "Alice Updated", email: "alice@example.com" })
);

// Create HashMap with custom equivalence
const userMap = HashMap.empty<User, string>().pipe(
	HashMap.set({ id: 1, name: "Alice", email: "alice@example.com" }, "active")
);
```
