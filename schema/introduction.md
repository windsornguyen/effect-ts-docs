# Introduction to Schema

**Purpose**: Type-safe validation and transformation of data from external sources.

## Core Benefits

- Runtime validation with compile-time guarantees
- Bidirectional transformations (encode/decode)
- Rich error messages
- Composable schema definitions

**The Rule of Schemas**: `encode(decode(data)) === data`

## Basic Usage

### Primitive Schemas

```typescript
import * as S from "@effect/schema/Schema";

// Basic types
S.String; // string validation
S.Number; // number validation
S.Boolean; // boolean validation
S.null; // null validation
S.undefined; // undefined validation

// Literals
S.Literal("apple", "banana", "orange");

// Unions
S.Union(S.String, S.Number);

// Objects
S.Struct({
	name: S.String,
	age: S.Number,
	email: S.optional(S.String),
});

// Arrays
S.Array(S.String);

// Records
S.Record(S.String, S.Number);
```

### Decoding/Encoding

```typescript
// Define schema
const User = S.Struct({
	id: S.Number,
	name: S.String,
	email: S.String,
	age: S.optional(S.Number),
});

// Type extraction
type User = S.Schema.Type<typeof User>;

// Decode (parse)
const decodeUser = S.decodeUnknown(User);
const user = decodeUser({ id: 1, name: "John", email: "john@example.com" });

// Encode
const encodeUser = S.encode(User);
const encoded = encodeUser(user);

// With error handling
S.decodeUnknownEither(User)(data).pipe(
	Either.match({
		onLeft: (errors) => console.error(S.formatError(errors)),
		onRight: (user) => console.log(user),
	})
);
```
