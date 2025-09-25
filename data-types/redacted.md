# Redacted

Redacted provides a way to handle sensitive data (passwords, API keys, tokens) while preventing accidental exposure in logs, debugging, or serialization.

## Core Concepts

- **Opacity**: Sensitive values are hidden from inspection
- **Type Safety**: Maintains type information while hiding values
- **Secure Comparison**: Compare sensitive values without exposing them
- **Memory Safety**: Supports secure cleanup with wiping

## Creating Redacted Values

```typescript
import { Redacted } from "effect";

// From string
const password = Redacted.make("super-secret-password");
const apiKey = Redacted.make(process.env.API_KEY!);

// From any value
const sensitiveConfig = Redacted.make({
	database: "production-db",
	credentials: "admin:password123",
});
```

## Safe Operations

```typescript
// Safe comparison without exposing values
const password1 = Redacted.make("secret123");
const password2 = Redacted.make("secret123");
const password3 = Redacted.make("different");

const equiv = Redacted.getEquivalence(Redacted.value);
equiv(password1, password2); // true
equiv(password1, password3); // false

// String representation (hidden)
console.log(password1); // <redacted>
console.log(password1.toString()); // <redacted>

// JSON serialization (hidden)
JSON.stringify({ password: password1 }); // {"password":"<redacted>"}
```

## Value Access (Use Carefully)

```typescript
// Extract the actual value (use sparingly)
const actualPassword = Redacted.value(password);

// Only extract when absolutely necessary
const authenticate = (username: string, password: Redacted.Redacted<string>) =>
	Effect.gen(function* () {
		// Extract value only for verification
		const actualPassword = Redacted.value(password);

		// Use for authentication
		const isValid = yield* verifyPassword(username, actualPassword);

		// Consider wiping after use (if supported)
		if (Redacted.unsafeWipe) {
			Redacted.unsafeWipe(password);
		}

		return isValid;
	});
```

## Memory Management

```typescript
// Create temporary sensitive data
const temporarySecret = Redacted.make("temp-api-key-12345");

// Use the secret
const result = processWithSecret(temporarySecret);

// Wipe when no longer needed
Redacted.unsafeWipe(temporarySecret);

// After wiping, the value is no longer accessible
// Redacted.value(temporarySecret) would now return undefined or throw
```

## Practical Examples

### Configuration with Sensitive Data

```typescript
interface DatabaseConfig {
	host: string;
	port: number;
	username: string;
	password: Redacted.Redacted<string>;
	apiKey: Redacted.Redacted<string>;
}

const config: DatabaseConfig = {
	host: "localhost",
	port: 5432,
	username: "admin",
	password: Redacted.make(process.env.DB_PASSWORD!),
	apiKey: Redacted.make(process.env.API_KEY!),
};

// Safe logging - won't expose sensitive data
console.log("Database config:", config);
// Output: Database config: { host: "localhost", port: 5432, username: "admin", password: <redacted>, apiKey: <redacted> }
```

### Authentication Service

```typescript
class AuthService extends Context.Tag("AuthService")<
	AuthService,
	{
		readonly authenticate: (
			username: string,
			password: Redacted.Redacted<string>
		) => Effect.Effect<User, AuthError>;
		readonly generateToken: (user: User) => Effect.Effect<Redacted.Redacted<string>>;
	}
>() {}

const AuthServiceLive = Layer.succeed(AuthService, {
	authenticate: (username, password) =>
		Effect.gen(function* () {
			// Use the actual password value for verification
			const actualPassword = Redacted.value(password);
			const user = yield* verifyCredentials(username, actualPassword);

			// Wipe password from memory after use
			Redacted.unsafeWipe(password);

			return user;
		}),

	generateToken: (user) =>
		Effect.gen(function* () {
			const tokenPayload = { userId: user.id, exp: Date.now() + 3600000 };
			const tokenString = yield* signJWT(tokenPayload);
			return Redacted.make(tokenString);
		}),
});
```

### Session Management

```typescript
interface UserSession {
	userId: string;
	sessionToken: Redacted.Redacted<string>;
	expiresAt: Date;
}

const createSession = (userId: string): Effect.Effect<UserSession> =>
	Effect.gen(function* () {
		const tokenString = yield* generateSecureToken();
		const token = Redacted.make(tokenString);

		return {
			userId,
			sessionToken: token,
			expiresAt: new Date(Date.now() + 24 * 60 * 60 * 1000), // 24 hours
		};
	});

const validateSession = (session: UserSession): Effect.Effect<boolean> =>
	Effect.gen(function* () {
		if (session.expiresAt < new Date()) {
			// Wipe expired token
			Redacted.unsafeWipe(session.sessionToken);
			return false;
		}

		const tokenValue = Redacted.value(session.sessionToken);
		return yield* verifyTokenSignature(tokenValue);
	});
```

## Best Practices

1. **Minimize `value()` calls**: Only extract sensitive data when absolutely necessary
2. **Use `unsafeWipe()`**: Clean up sensitive data when no longer needed
3. **Leverage `getEquivalence()`**: Compare sensitive values without exposure
4. **Log safely**: Redacted values won't appear in logs accidentally
5. **Short-lived exposure**: Extract values just before use, wipe immediately after
6. **Service boundaries**: Pass Redacted types across service boundaries to maintain security
