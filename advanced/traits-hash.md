# Hash Trait

The Hash trait optimizes equality checks by providing a quick preliminary comparison mechanism, particularly valuable in hash-based data structures.

## Core Concepts

**Purpose**: Enable fast equality checks by generating hash codes that can quickly eliminate non-equal values.

**Hash Comparison Logic**:

- Different hash codes -> definitely not equal
- Same hash codes -> potentially equal (requires full equality check)
- Dramatically speeds up collection operations

## Implementation

### Basic Implementation

```typescript
import { Hash, Equal } from "effect";

class Product implements Equal, Hash {
	constructor(
		readonly sku: string,
		readonly name: string,
		readonly price: number
	) {}

	[Equal.symbol](that: Equal): boolean {
		return (
			that instanceof Product &&
			this.sku === that.sku &&
			this.name === that.name &&
			this.price === that.price
		);
	}

	[Hash.symbol](): number {
		// Hash based on most unique property
		return Hash.hash(this.sku);
	}
}
```

### Advanced Hashing

```typescript
class ComplexKey implements Equal, Hash {
	constructor(
		readonly userId: number,
		readonly timestamp: Date,
		readonly action: string
	) {}

	[Equal.symbol](that: Equal): boolean {
		return (
			that instanceof ComplexKey &&
			this.userId === that.userId &&
			this.timestamp.getTime() === that.timestamp.getTime() &&
			this.action === that.action
		);
	}

	[Hash.symbol](): number {
		// Combine multiple hash values
		return Hash.combine(
			Hash.hash(this.userId),
			Hash.hash(this.timestamp.getTime()),
			Hash.hash(this.action)
		);
	}
}
```

## Hash Utilities

### Combining Hashes

```typescript
// Combine multiple hash values
const combinedHash = Hash.combine(Hash.hash("string"), Hash.hash(42), Hash.hash(true));

// Hash arrays
const arrayHash = Hash.array([1, 2, 3, 4]);

// Hash with custom structure
const structHash = Hash.structure({
	name: "Alice",
	age: 30,
	active: true,
});
```

## Performance Optimization

### Strategic Hash Design

```typescript
class CacheKey implements Equal, Hash {
	constructor(
		readonly endpoint: string,
		readonly params: Record<string, unknown>,
		readonly userId: number
	) {}

	[Hash.symbol](): number {
		// Use most discriminating properties for hash
		return Hash.combine(
			Hash.hash(this.endpoint),
			Hash.hash(this.userId)
			// Skip params hash for performance if endpoint+userId is unique enough
		);
	}

	[Equal.symbol](that: Equal): boolean {
		return (
			that instanceof CacheKey &&
			this.endpoint === that.endpoint &&
			this.userId === that.userId &&
			Equal.equals(this.params, that.params)
		); // Full check only if hash matches
	}
}
```

## Best Practices

1. **Hash Most Unique Properties**: Base hash on properties that best distinguish objects
2. **Consistent Hashing**: Equal objects must have equal hash codes
3. **Performance Balance**: Balance hash computation cost vs discrimination
4. **Avoid Hash Collisions**: Design hash functions to minimize collisions
5. **Use Built-in Utilities**: Leverage `Hash.combine()` and other utilities
6. **Test Hash Distribution**: Ensure good hash distribution for your data
