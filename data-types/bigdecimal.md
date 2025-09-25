# BigDecimal

BigDecimal provides arbitrary-precision decimal arithmetic to solve floating-point precision issues in JavaScript.

## Core Concepts

- **Precision**: Represents numbers using a `BigInt` value and scale
- **Accuracy**: Prevents common floating-point rounding errors
- **Immutable**: All operations return new BigDecimal instances
- **Maximum precision**: 2^63 decimal places

## Creating BigDecimal Instances

```typescript
import { BigDecimal } from "effect";

// From string (recommended)
const price = BigDecimal.unsafeFromString("19.99");
const safeParsing = BigDecimal.fromString("invalid"); // returns Option.none()

// From BigInt
const whole = BigDecimal.fromBigInt(123n);

// From number (use with caution due to precision)
const fromNum = BigDecimal.unsafeFromNumber(19.99);

// Explicit construction
const precise = BigDecimal.make(1999n, 2); // 19.99 (value: 1999, scale: 2)
```

## Arithmetic Operations

```typescript
const a = BigDecimal.unsafeFromString("1.05");
const b = BigDecimal.unsafeFromString("2.10");

// Basic arithmetic
const sum = BigDecimal.sum(a, b); // 3.15
const diff = BigDecimal.subtract(a, b); // -1.05
const product = BigDecimal.multiply(a, b); // 2.205
const quotient = BigDecimal.divide(a, b); // Option<BigDecimal>

// Safe division
const safeDivision = BigDecimal.divide(a, b);
if (Option.isSome(safeDivision)) {
	console.log(BigDecimal.toString(safeDivision.value));
}

// Unsafe division (throws on error)
const unsafeDivision = BigDecimal.unsafeDivide(a, b);

// Other operations
const negated = BigDecimal.negate(a); // -1.05
const remainder = BigDecimal.remainder(a, b); // 1.05
```

## Comparison Operations

```typescript
const x = BigDecimal.unsafeFromString("10.50");
const y = BigDecimal.unsafeFromString("10.5");

BigDecimal.lessThan(x, y); // false
BigDecimal.lessThanOrEqualTo(x, y); // true
BigDecimal.greaterThan(x, y); // false
BigDecimal.greaterThanOrEqualTo(x, y); // true

// Min/Max operations
const min = BigDecimal.min(x, y); // 10.5
const max = BigDecimal.max(x, y); // 10.5
```

## Conversion and Display

```typescript
const decimal = BigDecimal.unsafeFromString("123.456");

// String representation
const str = BigDecimal.toString(decimal); // "123.456"

// Number conversion (may lose precision)
const num = BigDecimal.unsafeToNumber(decimal); // 123.456

// Access internal components
const value = BigDecimal.value(decimal); // 123456n
const scale = BigDecimal.scale(decimal); // 3
```

## Use Cases and Best Practices

```typescript
// Financial calculations
const calculateTotal = (price: string, taxRate: string, quantity: number) => {
	const priceDecimal = BigDecimal.unsafeFromString(price);
	const taxDecimal = BigDecimal.unsafeFromString(taxRate);
	const quantityDecimal = BigDecimal.fromBigInt(BigInt(quantity));

	const subtotal = BigDecimal.multiply(priceDecimal, quantityDecimal);
	const tax = BigDecimal.multiply(subtotal, taxDecimal);

	return BigDecimal.sum(subtotal, tax);
};

// Currency formatting
const formatCurrency = (amount: BigDecimal, currency = "USD") => {
	const value = BigDecimal.unsafeToNumber(amount);
	return new Intl.NumberFormat("en-US", {
		style: "currency",
		currency,
	}).format(value);
};

// Percentage calculations
const calculateDiscount = (price: string, discountPercent: string) => {
	const priceDecimal = BigDecimal.unsafeFromString(price);
	const discountDecimal = BigDecimal.unsafeFromString(discountPercent);
	const hundred = BigDecimal.fromBigInt(100n);

	const discountRate = BigDecimal.divide(discountDecimal, hundred);
	if (Option.isSome(discountRate)) {
		const discountAmount = BigDecimal.multiply(priceDecimal, discountRate.value);
		return BigDecimal.subtract(priceDecimal, discountAmount);
	}
	return priceDecimal;
};
```
