# Installation & Setup

Get started with Effect across different platforms and environments.

## Package Installation

### Using npm

```bash
npm install effect
```

### Using pnpm

```bash
pnpm add effect
```

### Using yarn

```bash
yarn add effect
```

### Using bun

```bash
bun add effect
```

## TypeScript Configuration

Effect requires specific TypeScript compiler options for optimal functionality:

### Required Settings

```json
// tsconfig.json
{
	"compilerOptions": {
		"strict": true,
		"exactOptionalPropertyTypes": true,
		"downlevelIteration": true,
		// or alternatively
		"target": "es2015"
	}
}
```

### Explanation of Settings

- **`strict: true`**: Enables all strict type checking options for better type safety
- **`exactOptionalPropertyTypes: true`**: Ensures optional properties are handled correctly
- **`downlevelIteration: true`**: Required for generator functions (`Effect.gen`) in older targets
- **`target: "es2015"`**: Alternative to `downlevelIteration` for newer target environments

### Complete Recommended Configuration

```json
{
	"compilerOptions": {
		"target": "es2020",
		"lib": ["dom", "dom.iterable", "es2020"],
		"allowJs": true,
		"skipLibCheck": true,
		"strict": true,
		"exactOptionalPropertyTypes": true,
		"downlevelIteration": true,
		"forceConsistentCasingInFileNames": true,
		"module": "esnext",
		"moduleResolution": "bundler",
		"resolveJsonModule": true,
		"isolatedModules": true,
		"noEmit": true,
		"jsx": "preserve",
		"incremental": true,
		"baseUrl": ".",
		"paths": {
			"@/*": ["./src/*"]
		}
	},
	"include": ["src/**/*"],
	"exclude": ["node_modules"]
}
```

## Platform-Specific Setup

### Node.js Applications

```bash
# Core Effect library
npm install effect

# Node.js platform abstractions
npm install @effect/platform-node

# Optional: Schema validation
npm install @effect/schema

# Optional: CLI tools
npm install @effect/cli
```

Example Node.js setup:

```typescript
import { NodeRuntime } from "@effect/platform-node";
import { Effect } from "effect";

const program = Effect.gen(function* () {
	yield* Effect.log("Hello from Node.js!");
	return "Success";
});

NodeRuntime.runMain(program);
```

### Browser Applications

```bash
# Core Effect library
npm install effect

# Browser platform abstractions
npm install @effect/platform-browser

# Optional: Schema validation
npm install @effect/schema
```

Example browser setup:

```typescript
import { BrowserRuntime } from "@effect/platform-browser";
import { Effect } from "effect";

const program = Effect.gen(function* () {
	yield* Effect.log("Hello from Browser!");
	return "Success";
});

BrowserRuntime.runMain(program);
```

### Deno Applications

```typescript
// Import directly from npm: specifier
import { Effect } from "npm:effect";
import { DenoRuntime } from "npm:@effect/platform-deno";

const program = Effect.gen(function* () {
	yield* Effect.log("Hello from Deno!");
	return "Success";
});

DenoRuntime.runMain(program);
```

### Bun Applications

```bash
# Bun has excellent Effect support
bun add effect @effect/platform-bun
```

```typescript
import { BunRuntime } from "@effect/platform-bun";
import { Effect } from "effect";

const program = Effect.gen(function* () {
	yield* Effect.log("Hello from Bun!");
	return "Success";
});

BunRuntime.runMain(program);
```

## Development Tools

### ESLint Configuration

Install ESLint plugin for Effect:

```bash
npm install --save-dev @effect/eslint-plugin
```

Configure ESLint:

```json
{
	"extends": ["@effect/eslint-plugin/recommended"],
	"plugins": ["@effect"]
}
```

### Prettier Configuration

Effect works well with standard Prettier settings:

```json
{
	"semi": false,
	"singleQuote": false,
	"trailingComma": "none",
	"arrowParens": "always"
}
```

## Bundle Size Considerations

### Full Effect vs Micro

- **Full Effect**: ~50kb+ gzipped (comprehensive features)
- **Effect Micro**: ~5kb gzipped (lightweight alternative)

Choose based on your needs:

```typescript
// Full Effect (recommended for most applications)
import { Effect, Layer, Queue, Ref } from "effect";

// Micro Effect (for bundle-size sensitive applications)
import { Micro } from "effect";
```

### Tree Shaking

Effect is designed to be tree-shakeable. Import only what you need:

```typescript
// ✅ Good - specific imports
import { Effect } from "effect";
import { FileSystem } from "@effect/platform";

// ❌ Avoid - wildcard imports
import * as Effect from "effect";
```

## Verification

Create a simple test file to verify your installation:

```typescript
// test-effect.ts
import { Effect } from "effect";

const program = Effect.gen(function* () {
	yield* Effect.log("Effect is working!");
	const result = yield* Effect.succeed(42);
	yield* Effect.log(`The answer is: ${result}`);
	return result;
});

Effect.runPromise(program)
	.then((result) => console.log(`Program completed with result: ${result}`))
	.catch((error) => console.error("Program failed:", error));
```

Run the test:

```bash
# With TypeScript compilation
npx tsc test-effect.ts && node test-effect.js

# With ts-node
npx ts-node test-effect.ts

# With tsx
npx tsx test-effect.ts

# With Bun
bun run test-effect.ts
```

Expected output:

```
timestamp=... level=INFO message="Effect is working!"
timestamp=... level=INFO message="The answer is: 42"
Program completed with result: 42
```

## Common Issues and Solutions

### Issue: "Cannot use import statement outside a module"

**Solution**: Configure your package.json or use proper file extensions:

```json
// package.json
{
	"type": "module"
}
```

Or use `.mjs` extension for ES modules.

### Issue: Generator function compilation errors

**Solution**: Ensure TypeScript configuration includes generator support:

```json
{
	"compilerOptions": {
		"downlevelIteration": true,
		"target": "es2015"
	}
}
```

### Issue: Type errors with strict mode

**Solution**: Effect is designed for strict TypeScript. Enable strict mode:

```json
{
	"compilerOptions": {
		"strict": true,
		"exactOptionalPropertyTypes": true
	}
}
```

### Issue: Runtime errors in browser

**Solution**: Use browser-specific platform abstractions:

```typescript
// ❌ Don't use Node.js specific imports in browser
import { NodeRuntime } from "@effect/platform-node";

// ✅ Use browser-specific imports
import { BrowserRuntime } from "@effect/platform-browser";
```

## Next Steps

Now that Effect is installed and configured:

1. Learn about [Importing Effect](importing.md) modules and patterns
2. Understand [Building Pipelines](building-pipelines.md) with Effect
3. Explore [The Effect Type](../core/effect-type.md) fundamentals
4. Try the [Create Effect App](create-effect-app.md) scaffolding tool

## Additional Resources

- [Effect GitHub Repository](https://github.com/Effect-TS/effect)
- [Effect Discord Community](https://discord.gg/effect-ts)
- [Effect Website](https://effect.website)
- [Effect Examples](https://github.com/Effect-TS/examples)
