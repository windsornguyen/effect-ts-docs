# Equal Trait

The Equal trait provides a mechanism for implementing value-based equality checks in TypeScript, going beyond JavaScript's default reference-based comparison.

## Core Concepts

**Purpose**: Enable custom equality logic for objects based on their content rather than memory addresses.

**Benefits**:

- Predictable object comparisons
- Data integrity in collections
- Support for value-based equality semantics

## Implementation Methods

### Manual Implementation

```typescript
import { Equal, Hash } from "effect";

class Person implements Equal {
	constructor(
		readonly id: number,
		readonly name: string,
		readonly age: number
	) {}

	[Equal.symbol](that: Equal): boolean {
		if (that instanceof Person) {
			return (
				Equal.equals(this.id, that.id) &&
				Equal.equals(this.name, that.name) &&
				Equal.equals(this.age, that.age)
			);
		}
		return false;
	}

	[Hash.symbol](): number {
		return Hash.combine(Hash.hash(this.id), Hash.hash(this.name), Hash.hash(this.age));
	}
}

// Usage
const person1 = new Person(1, "Alice", 30);
const person2 = new Person(1, "Alice", 30);
const person3 = new Person(2, "Bob", 25);

Equal.equals(person1, person2); // true (same content)
Equal.equals(person1, person3); // false (different content)
```

### Using Data Module (Simplified)

```typescript
import { Data, Equal } from "effect";

// Automatic equality implementation
const alice = Data.struct({
	id: 1,
	name: "Alice",
	age: 30,
});

const alice2 = Data.struct({
	id: 1,
	name: "Alice",
	age: 30,
});

const bob = Data.struct({
	id: 2,
	name: "Bob",
	age: 25,
});

Equal.equals(alice, alice2); // true
Equal.equals(alice, bob); // false
```

## Integration with Collections

### HashSet Example

```typescript
import { HashSet, Data, Equal } from "effect";

const User = Data.struct<{ id: number; name: string }>;

const users = HashSet.empty<typeof User>().pipe(
	HashSet.add(User({ id: 1, name: "Alice" })),
	HashSet.add(User({ id: 1, name: "Alice" })), // Duplicate (same content)
	HashSet.add(User({ id: 2, name: "Bob" }))
);

// Only 2 unique users
console.log(HashSet.size(users)); // 2
```

### HashMap Example

```typescript
import { HashMap, Data } from "effect";

const Product = Data.struct<{
	id: string;
	name: string;
	price: number;
}>;

const inventory = HashMap.empty<typeof Product, number>().pipe(
	HashMap.set(Product({ id: "123", name: "Widget", price: 9.99 }), 100),
	HashMap.set(Product({ id: "456", name: "Gadget", price: 19.99 }), 50)
);

// Look up by value equality
const widget = Product({ id: "123", name: "Widget", price: 9.99 });
const stock = HashMap.get(inventory, widget); // Some(100)
```

## Advanced Patterns

### Nested Structures

```typescript
const Address = Data.struct<{
	street: string;
	city: string;
	zipCode: string;
}>;

const Employee = Data.struct<{
	id: number;
	name: string;
	address: typeof Address;
}>;

const emp1 = Employee({
	id: 1,
	name: "Alice",
	address: Address({
		street: "123 Main St",
		city: "Springfield",
		zipCode: "12345",
	}),
});

const emp2 = Employee({
	id: 1,
	name: "Alice",
	address: Address({
		street: "123 Main St",
		city: "Springfield",
		zipCode: "12345",
	}),
});

Equal.equals(emp1, emp2); // true (deep equality)
```

## Best Practices

1. **Use Data Module**: Prefer `Data.struct()` for simple cases
2. **Implement Hash**: Always implement both Equal and Hash together
3. **Consistent Logic**: Ensure equal objects have equal hash codes
4. **Performance**: Base equality on most discriminating properties first
5. **Immutability**: Work best with immutable data structures
