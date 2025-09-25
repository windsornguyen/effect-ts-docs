# HashSet

HashSet provides an immutable, hash-based set data structure with fast membership operations and seamless Effect ecosystem integration.

## Core Concepts

- **Immutable**: All operations return new HashSet instances
- **Fast Operations**: O(1) average for add, remove, has operations
- **Effect Integration**: Implements Iterable, Equal, Pipeable traits
- **Structural Equality**: Uses hashing for efficient comparisons

## Creating HashSets

```typescript
import { HashSet } from "effect";

// Empty set
const empty = HashSet.empty<number>();

// Set with initial values
const numbers = HashSet.make(1, 2, 3, 4, 5);
const strings = HashSet.make("apple", "banana", "cherry");

// From array
const fromArray = HashSet.fromIterable([10, 20, 30, 20]); // {10, 20, 30}
```

## Basic Operations

```typescript
const set = HashSet.make(1, 2, 3);

// Add elements
const withFour = HashSet.add(set, 4); // {1, 2, 3, 4}
const withFive = set.pipe(HashSet.add(5)); // Pipeable API

// Remove elements
const withoutTwo = HashSet.remove(set, 2); // {1, 3}

// Toggle (add if absent, remove if present)
const toggled = HashSet.toggle(set, 2); // {1, 3} (removed)
const toggledAgain = HashSet.toggle(toggled, 2); // {1, 2, 3} (added back)

// Check membership
const hasTwo = HashSet.has(set, 2); // true
const hasZero = HashSet.has(set, 0); // false

// Size
const size = HashSet.size(set); // 3
```

## Set Operations

```typescript
const set1 = HashSet.make(1, 2, 3, 4);
const set2 = HashSet.make(3, 4, 5, 6);

// Union (all elements from both sets)
const union = HashSet.union(set1, set2); // {1, 2, 3, 4, 5, 6}

// Intersection (common elements)
const intersection = HashSet.intersection(set1, set2); // {3, 4}

// Difference (elements in first but not second)
const difference = HashSet.difference(set1, set2); // {1, 2}

// Symmetric difference (elements in either but not both)
const symDiff = HashSet.difference(HashSet.union(set1, set2), HashSet.intersection(set1, set2)); // {1, 2, 5, 6}
```

## Transformation Methods

```typescript
const numbers = HashSet.make(1, 2, 3, 4, 5);

// Filter elements
const evens = HashSet.filter(numbers, (n) => n % 2 === 0); // {2, 4}

// Map over elements
const doubled = HashSet.map(numbers, (n) => n * 2); // {2, 4, 6, 8, 10}

// Filter with type refinement
const isString = (x: unknown): x is string => typeof x === "string";
const mixed = HashSet.make(1, "hello", 2, "world", 3);
const strings = HashSet.filter(mixed, isString); // {"hello", "world"}
```

## Conversion Methods

```typescript
const set = HashSet.make("c", "a", "b");

// To array
const array = HashSet.toArray(set); // ["c", "a", "b"] (insertion order)

// To values (IterableIterator)
const values = HashSet.values(set);
for (const value of values) {
	console.log(value);
}

// Integration with Array methods
const sorted = HashSet.toArray(set).sort(); // ["a", "b", "c"]
```

## Efficient Mutations

```typescript
// For multiple operations, use mutation context
const result = HashSet.mutate(HashSet.empty<number>(), (mutable) => {
	for (let i = 0; i < 1000; i++) {
		HashSet.add(mutable, i);
	}

	// Remove even numbers
	for (let i = 0; i < 1000; i += 2) {
		HashSet.remove(mutable, i);
	}
});

// Manual mutation management
const buildLargeSet = () => {
	const mutable = HashSet.beginMutation(HashSet.empty<string>());

	try {
		// Perform many operations efficiently
		for (let i = 0; i < 10000; i++) {
			HashSet.add(mutable, `item-${i}`);
		}

		return HashSet.endMutation(mutable);
	} catch (error) {
		// Cleanup on error
		HashSet.endMutation(mutable);
		throw error;
	}
};
```

## Advanced Patterns

```typescript
// Set-based caching
class SetCache<T> {
	private cache = HashSet.empty<T>();

	add(item: T): void {
		this.cache = HashSet.add(this.cache, item);
	}

	has(item: T): boolean {
		return HashSet.has(this.cache, item);
	}

	remove(item: T): void {
		this.cache = HashSet.remove(this.cache, item);
	}

	clear(): void {
		this.cache = HashSet.empty();
	}

	toArray(): T[] {
		return HashSet.toArray(this.cache);
	}
}

// Unique visitor tracking
const trackUniqueVisitors = () => {
	let visitors = HashSet.empty<string>();

	return {
		visit: (userId: string) => {
			const wasNew = !HashSet.has(visitors, userId);
			visitors = HashSet.add(visitors, userId);
			return wasNew;
		},

		getUniqueCount: () => HashSet.size(visitors),

		getAllVisitors: () => HashSet.toArray(visitors),
	};
};
```
