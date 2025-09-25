# Order

Order provides a standardized way to compare and sort values, returning -1 (less than), 0 (equal), or 1 (greater than).

## Core Concept

```typescript
import { Order } from "effect";

// An Order<A> is essentially:
type Order<A> = (self: A, that: A) => -1 | 0 | 1;
```

## Built-in Orders

```typescript
// Primitive orders
Order.string("a", "b"); // -1
Order.number(5, 10); // -1
Order.bigint(10n, 10n); // 0
Order.Date(new Date(2024, 0, 1), new Date(2024, 0, 2)); // -1
```

## Creating Custom Orders

```typescript
interface Person {
	name: string;
	age: number;
}

// Order by name
const byName = Order.mapInput(Order.string, (person: Person) => person.name);

// Order by age
const byAge = Order.mapInput(Order.number, (person: Person) => person.age);

// Usage
const people: Person[] = [
	{ name: "Charlie", age: 30 },
	{ name: "Alice", age: 25 },
	{ name: "Bob", age: 35 },
];

// Sort by name
const sortedByName = Order.array(byName)(people);
// [{ name: "Alice", age: 25 }, { name: "Bob", age: 35 }, { name: "Charlie", age: 30 }]
```

## Combining Orders

```typescript
// Primary sort by age, secondary by name
const byAgeThenName = Order.combine(byAge, byName);

// Alternative syntax using Product
const byAgeThenNameAlt = Order.Product(byAge, byName);

// Multiple field ordering
const complexOrder = Order.struct({
	department: Order.string,
	level: Order.number,
	name: Order.string,
});
```

## Order Operations

```typescript
const order = Order.number;

// Comparison operations
Order.lessThan(order)(5, 10); // true
Order.greaterThan(order)(10, 5); // true
Order.lessThanOrEqualTo(order)(5, 5); // true
Order.greaterThanOrEqualTo(order)(10, 10); // true

// Range checking
Order.between(order)({ minimum: 0, maximum: 10 })(5); // true
Order.between(order)({ minimum: 0, maximum: 10 })(15); // false

// Clamping values
Order.clamp(order)({ minimum: 0, maximum: 10 })(15); // 10
Order.clamp(order)({ minimum: 0, maximum: 10 })(-5); // 0

// Min/Max operations
Order.min(order)(5, 10); // 5
Order.max(order)(5, 10); // 10
```

## Reversing Orders

```typescript
// Reverse any order
const descending = Order.reverse(Order.number);
descending(5, 10); // 1 (reversed)

// Sort in descending order
const sortDescending = Order.array(descending);
sortDescending([3, 1, 4, 1, 5]); // [5, 4, 3, 1, 1]
```

## Advanced Sorting

```typescript
interface Employee {
	name: string;
	department: string;
	salary: number;
	startDate: Date;
}

// Complex multi-level sort
const employeeOrder = Order.combine(
	// First by department
	Order.mapInput(Order.string, (e: Employee) => e.department),
	// Then by salary (descending)
	Order.reverse(Order.mapInput(Order.number, (e: Employee) => e.salary)),
	// Finally by start date
	Order.mapInput(Order.Date, (e: Employee) => e.startDate)
);

// Sort employees
const employees: Employee[] = [
	/* ... */
];
const sorted = Order.array(employeeOrder)(employees);
```

## Integration with Collections

```typescript
import { SortedSet } from "effect";

// Create a sorted set with custom order
const personSet = SortedSet.empty(byAge).pipe(
	SortedSet.add({ name: "Alice", age: 25 }),
	SortedSet.add({ name: "Bob", age: 30 }),
	SortedSet.add({ name: "Charlie", age: 20 })
);

// Automatically sorted by age
Array.from(personSet); // Charlie (20), Alice (25), Bob (30)
```

## Best Practices

1. **Use mapInput for simple projections**: Extract comparison values cleanly
2. **Combine orders for multi-level sorting**: Primary, secondary, tertiary criteria
3. **Consider performance**: Complex orders may impact sorting performance
4. **Leverage built-in orders**: Reuse primitive orders when possible
5. **Document ordering logic**: Make sort criteria clear in complex cases
