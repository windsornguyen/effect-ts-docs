# Basic Concurrency

**Purpose**: Control parallel execution with flexible concurrency options.

## Concurrency Modes

```typescript
// Sequential (default) - one at a time
Effect.all([task1, task2, task3]);

// Numbered - limit concurrent tasks
Effect.all([task1, task2, task3], { concurrency: 2 });

// Unbounded - all at once
Effect.all([task1, task2, task3], { concurrency: "unbounded" });

// Inherit - use context setting
Effect.all([task1, task2, task3], { concurrency: "inherit" });
```

## Error Handling Options

```typescript
// Default: fail fast on first error
Effect.all([...], { mode: "default" })

// Either: collect all results as Either
Effect.all([...], { mode: "either" })

// Validate: collect all errors and successes
Effect.all([...], { mode: "validate" })
```

## Racing Effects

```typescript
// First to complete wins
Effect.race(task1, task2)

// All must complete (concurrent)
Effect.zip(task1, task2)

// Custom racing logic
Effect.raceWith(task1, task2, {
  onSelfDone: (exit1, fiber2) => ...,
  onOtherDone: (exit2, fiber1) => ...
})
```
