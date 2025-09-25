# Chunk

**Purpose**: Immutable collection optimized for concatenation performance.

## When to Use

- Frequent concatenation operations
- Immutable data requirements
- Concurrent programming
- Large-scale data processing

## Creation

```typescript
Chunk.empty<number>();
Chunk.make(1, 2, 3);
Chunk.fromIterable([1, 2, 3]);
Chunk.single(42);
```

## Operations

```typescript
// Efficient concatenation
Chunk.appendAll(chunk1, chunk2);
Chunk.prepend(chunk, 0);

// Slicing
Chunk.take(chunk, 5);
Chunk.drop(chunk, 2);
Chunk.slice(chunk, 1, 4);

// Transformation
Chunk.map(chunk, (x) => x * 2);
Chunk.filter(chunk, (x) => x > 0);
Chunk.flatMap(chunk, (x) => Chunk.make(x, x));
```

## Conversion

```typescript
// To array
const array = Chunk.toReadonlyArray(chunk);

// From array (safe)
const chunk = Chunk.fromIterable(array);

// From array (fast but unsafe)
const chunk = Chunk.unsafeFromArray(array);
```

## Performance Tips

- Use for repeated concatenations
- `unsafeFromArray` for performance (with care)
- Structural sharing for efficiency
