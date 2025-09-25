# Schema Filters

**Purpose**: Add custom validation logic to schemas.

## Basic Filters

```typescript
// String length
const LongString = S.String.pipe(
	S.filter((s) => s.length >= 10, {
		message: () => "String must be at least 10 characters",
	})
);

// Custom validation
const ValidEmail = S.String.pipe(
	S.filter((s) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(s), {
		message: () => "Invalid email format",
	})
);

// Number range
const Percentage = S.Number.pipe(
	S.filter((n) => n >= 0 && n <= 100, {
		message: (n) => `${n} is not a valid percentage`,
	})
);
```

## Filter Return Types

- `true` or `undefined` - Pass
- `false` - Fail with default message
- `string` - Fail with custom message
- `ParseResult.ParseIssue` - Detailed error

## Built-in Filters

```typescript
// String filters
S.String.pipe(S.minLength(5), S.maxLength(50), S.pattern(/^[A-Z]/));

// Number filters
S.Number.pipe(
	S.int(), // Integer
	S.positive(), // > 0
	S.negative(), // < 0
	S.between(0, 100) // Range
);

// Array filters
S.Array(S.String).pipe(S.minItems(1), S.maxItems(10));
```

## Refinements

```typescript
// Type narrowing with refinements
const isEven = (n: number): n is number => n % 2 === 0;

const EvenNumber = S.Number.pipe(
	S.filter(isEven, {
		message: () => "Must be an even number",
	})
);
```

## Real-World Patterns

### API Response Validation

```typescript
const ApiResponse = S.Struct({
	data: S.Array(
		S.Struct({
			id: S.String,
			name: S.String,
			createdAt: S.Date,
		})
	),
	pagination: S.Struct({
		page: S.Number,
		total: S.Number,
	}),
	error: S.optional(S.String),
});

// Use in API calls
const fetchUsers = Effect.gen(function* () {
	const response = yield* Http.request.get("/api/users");
	const body = yield* Http.response.json(response);
	return yield* S.decodeUnknown(ApiResponse)(body);
});
```

### Form Validation

```typescript
const RegistrationForm = S.Struct({
	username: S.String.pipe(S.minLength(3), S.maxLength(20), S.pattern(/^[a-zA-Z0-9_]+$/)),
	email: S.String.pipe(S.filter(isValidEmail)),
	password: S.String.pipe(S.minLength(8), S.filter(hasUpperCase), S.filter(hasNumber)),
	confirmPassword: S.String,
}).pipe(S.filter((form) => form.password === form.confirmPassword || "Passwords must match"));
```

### Configuration Parsing

```typescript
const AppConfig = S.Struct({
	port: S.Number.pipe(S.int(), S.positive()),
	host: S.String,
	database: S.Struct({
		url: S.String,
		poolSize: S.Number.pipe(S.int(), S.positive()),
	}),
	features: S.Record(S.String, S.Boolean),
});

// Load and validate config
const loadConfig = S.decode(AppConfig)(JSON.parse(fs.readFileSync("config.json", "utf8")));
```
