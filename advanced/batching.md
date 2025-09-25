# Batching

**Purpose**: Optimize performance by combining multiple similar requests into a single API call.

**Key Benefits**:

- Reduces network overhead
- Minimizes API request count
- Improves application performance

**Core Concepts**:

1. **Request**: A structured data model representing an API request
2. **RequestResolver**: Handles how requests are processed, especially in batch

**Implementation Example**:

```typescript
// Define a batched request
interface GetUserById extends Request<User, GetUserError> {
	readonly id: number;
}

// Create a batched resolver
const GetUserByIdResolver = RequestResolver.makeBatched((requests: readonly GetUserById[]) =>
	Effect.tryPromise(() =>
		fetch("/getUserByIdBatch", {
			method: "POST",
			body: JSON.stringify({
				users: requests.map((req) => ({ id: req.id })),
			}),
		}).then((res) => res.json())
	)
);
```

**Key APIs**:

- `Request.tagged()` - Create typed request constructors
- `RequestResolver.makeBatched()` - Create batch-capable resolvers
- `Effect.request()` - Execute requests through resolvers
- `Effect.forEach()` - Process collections with concurrency control

**Best Practices**:

- Design requests to be comparable (for deduplication)
- Implement batching where backend supports it
- Use typed requests for type safety
- Handle errors explicitly
