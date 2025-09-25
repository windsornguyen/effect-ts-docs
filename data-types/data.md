# Data

The Data module provides utilities for creating immutable, structurally comparable data types with automatic equality and hashing.

## Core Constructors

```typescript
import { Data } from "effect";

// Struct - object with value-based equality
const person = Data.struct({
	name: "Alice",
	age: 30,
});

// Tuple - positional data
const coordinates = Data.tuple(10, 20);

// Array - list with structural equality
const numbers = Data.array([1, 2, 3]);

// Case - constructor with built-in equality
const Point = Data.case<{
	x: number;
	y: number;
}>();

const point1 = Point({ x: 10, y: 20 });
const point2 = Point({ x: 10, y: 20 });
console.log(Equal.equals(point1, point2)); // true
```

## Tagged Unions

```typescript
// Simple tagged union
const Result = Data.tagged<{ _tag: "Success"; value: string } | { _tag: "Error"; error: string }>();

const success = Result("Success", { value: "Hello" });
const error = Result("Error", { error: "Failed" });

// Pattern matching
const handleResult = (result: typeof success | typeof error) => {
	switch (result._tag) {
		case "Success":
			return `Got: ${result.value}`;
		case "Error":
			return `Error: ${result.error}`;
	}
};
```

## Class-Based Data

```typescript
// Using Data.Class for class-style data
class User extends Data.Class<{
	id: number;
	name: string;
	email: string;
}> {
	get displayName() {
		return `${this.name} (${this.email})`;
	}

	updateEmail(newEmail: string) {
		return new User({ ...this, email: newEmail });
	}
}

const user1 = new User({ id: 1, name: "Alice", email: "alice@example.com" });
const user2 = new User({ id: 1, name: "Alice", email: "alice@example.com" });

console.log(Equal.equals(user1, user2)); // true (structural equality)
console.log(user1.displayName); // "Alice (alice@example.com)"
```

## Nested and Complex Structures

```typescript
// Nested data structures
const Company = Data.struct({
	name: "Tech Corp",
	employees: Data.array([
		Data.struct({
			id: 1,
			name: "Alice",
			department: Data.struct({
				name: "Engineering",
				budget: 1000000,
			}),
		}),
	]),
});

// Recursive data types
interface TreeNode {
	value: number;
	children: TreeNode[];
}

const TreeNode = Data.case<TreeNode>();

const tree = TreeNode({
	value: 1,
	children: [TreeNode({ value: 2, children: [] }), TreeNode({ value: 3, children: [] })],
});
```

## Comparison Behavior

```typescript
// Shallow comparison by default
const obj1 = Data.struct({
	name: "Alice",
	address: { city: "New York" }, // Regular object
});

const obj2 = Data.struct({
	name: "Alice",
	address: { city: "New York" }, // Different object reference
});

console.log(Equal.equals(obj1, obj2)); // false (address objects differ)

// Deep comparison requires Data constructors
const obj3 = Data.struct({
	name: "Alice",
	address: Data.struct({ city: "New York" }),
});

const obj4 = Data.struct({
	name: "Alice",
	address: Data.struct({ city: "New York" }),
});

console.log(Equal.equals(obj3, obj4)); // true (deep structural equality)
```
