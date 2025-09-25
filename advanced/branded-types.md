# Branded Types

**Purpose**: Create distinct types with same underlying structure to prevent accidental misuse.

## Nominal Branding (Compile-time only)

```typescript
import { Brand } from "effect";

// Define branded types
type UserId = number & Brand.Brand<"UserId">;
const UserId = Brand.nominal<UserId>();

type ProductId = number & Brand.Brand<"ProductId">;
const ProductId = Brand.nominal<ProductId>();

// Usage
const userId = UserId(123);
const productId = ProductId(456);

// Type error: Cannot assign ProductId to UserId
// const wrong: UserId = productId
```

## Refined Branding (With runtime validation)

```typescript
// Positive integer brand
type PositiveInt = number & Brand.Brand<"PositiveInt">;
const PositiveInt = Brand.refined<PositiveInt>(
	(n) => Number.isInteger(n) && n > 0,
	(n) => Brand.error(`Expected positive integer, got ${n}`)
);

// Email brand
type Email = string & Brand.Brand<"Email">;
const Email = Brand.refined<Email>(
	(s) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(s),
	(s) => Brand.error(`Invalid email: ${s}`)
);

// Usage
const age = PositiveInt(25); // Success
const email = Email("user@example.com"); // Success
// const invalid = PositiveInt(-5) // Runtime error
```

## Combining Constraints

```typescript
type Int = number & Brand.Brand<"Int">;
const Int = Brand.refined<Int>(
	(n) => Number.isInteger(n),
	(n) => Brand.error(`Expected integer, got ${n}`)
);

type Positive = number & Brand.Brand<"Positive">;
const Positive = Brand.refined<Positive>(
	(n) => n > 0,
	(n) => Brand.error(`Expected positive number, got ${n}`)
);

// Combine brands
type PositiveInt = Int & Positive;
const PositiveInt = Brand.all(Int, Positive);
```
