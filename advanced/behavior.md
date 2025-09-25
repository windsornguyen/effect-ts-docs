# Behavior

Behavior provides systematic approaches to value comparison and ordering, enabling predictable and efficient operations across Effect's data structures.

## Overview

The Behavior module encompasses two main aspects:

1. **Equivalence**: Defines when two values should be considered equal
2. **Order**: Defines how values should be compared and sorted

These traits work together to provide consistent behavior across Effect's ecosystem, particularly in collections like HashSet, HashMap, and SortedSet.

## Core Concepts

### Value-Based Comparison

Unlike JavaScript's default reference-based comparison, Behavior enables content-based comparison:

```typescript
// JavaScript reference comparison
const obj1 = { name: "Alice" };
const obj2 = { name: "Alice" };
obj1 === obj2; // false (different references)

// Effect behavior-based comparison
import { Data, Equal } from "effect";

const person1 = Data.struct({ name: "Alice" });
const person2 = Data.struct({ name: "Alice" });
Equal.equals(person1, person2); // true (same content)
```

### Collection Integration

Behavior traits enable proper functioning of Effect's collection types:

```typescript
import { HashSet, Data } from "effect";

const User = Data.struct<{ id: number; name: string }>;

const users = HashSet.make(
	User({ id: 1, name: "Alice" }),
	User({ id: 1, name: "Alice" }), // Duplicate removed due to equivalence
	User({ id: 2, name: "Bob" })
);

HashSet.size(users); // 2 (not 3)
```

## When to Use

### Equivalence

Use when you need to define custom equality logic:

- Deduplication in collections
- Cache key comparison
- Data structure operations
- Business logic equality

### Order

Use when you need to define sorting behavior:

- Sorted collections (SortedSet, SortedMap)
- Custom sorting algorithms
- Priority queues
- Range operations

## Integration Patterns

### With Collections

```typescript
import { HashSet, HashMap, SortedSet, Data, Order } from "effect";

const Product = Data.struct<{
	id: string;
	name: string;
	price: number;
}>;

// HashSet uses equivalence for deduplication
const products = HashSet.make(
	Product({ id: "1", name: "Widget", price: 10 }),
	Product({ id: "1", name: "Widget", price: 10 }) // Duplicate removed
);

// SortedSet uses order for automatic sorting
const byPrice = Order.mapInput(Order.number, (p: typeof Product) => p.price);
const sortedProducts = SortedSet.empty(byPrice).pipe(
	SortedSet.add(Product({ id: "2", name: "Expensive", price: 100 })),
	SortedSet.add(Product({ id: "1", name: "Cheap", price: 10 }))
);
// Automatically sorted by price: Cheap (10), Expensive (100)
```

### With Business Logic

```typescript
// User equality based on email (case-insensitive)
const userEquivalence = Equivalence.mapInput(Equivalence.string, (user: User) =>
	user.email.toLowerCase()
);

// Product ordering by priority
const productOrder = Order.combine(
	Order.mapInput(Order.string, (p: Product) => p.category),
	Order.reverse(Order.mapInput(Order.number, (p: Product) => p.priority))
);
```

## See Also

- [Equivalence](./behavior-equivalence.md) - Detailed equivalence patterns and usage
- [Order](./behavior-order.md) - Comprehensive ordering strategies
- [Equal Trait](./traits-equal.md) - Low-level equal implementation
- [Hash Trait](./traits-hash.md) - Performance optimization through hashing
