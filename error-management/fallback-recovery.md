# Fallback and Recovery

Strategic error recovery patterns that provide alternative execution paths when primary operations fail.

## Core Concepts

- **Graceful Degradation**: Maintain functionality with reduced capability
- **Fallback Chains**: Sequential alternative strategies
- **Recovery Logic**: Transform failures into acceptable alternatives
- **Resource Optimization**: Avoid unnecessary computation in fallback scenarios

## Key Operations

### Basic Fallback

```typescript
// Simple fallback to alternative effect
const program = primaryOperation.pipe(Effect.orElse(() => backupOperation));

// Multiple fallback chain
const resilientOperation = Effect.firstSuccessOf([
	primaryService,
	backupService,
	cachedResponse,
	Effect.succeed(defaultValue),
]);
```

### Success Guarantee

```typescript
// Always succeeds with fallback value
const guaranteedResult = riskyOperation.pipe(Effect.orElseSucceed(() => "Safe default value"));

// Fallback with computation
const computedFallback = apiCall.pipe(
	Effect.orElse(() => cacheService.pipe(Effect.orElseSucceed(() => generateDefaultData())))
);
```

## Advanced Patterns

### Configuration Loading

```typescript
const loadConfiguration = Effect.firstSuccessOf([
	loadFromEnvironment,
	loadFromFile,
	loadFromRemote,
	Effect.succeed(defaultConfig),
]);

// Service with graceful degradation
const serviceCall = primaryService.pipe(
	Effect.orElse(() => backupService),
	Effect.orElseSucceed(() => cachedResponse)
);
```

## Best Practices

- Use lazy evaluation for fallback effects to avoid unnecessary computation
- Order fallbacks from most preferred to least preferred
- Consider using `orElseSucceed` for guaranteed success scenarios
- Handle fallback chains with appropriate error logging
