# Effect Platform

Effect Platform provides cross-platform abstractions for building applications across different JavaScript/TypeScript runtime environments while maintaining a consistent API.

## Purpose and Design Goals

Effect Platform creates platform-independent abstractions that enable developers to write code once and run it across multiple environments:

- **Node.js** - Server-side applications
- **Deno** - Modern runtime with built-in security
- **Bun** - Fast JavaScript runtime and bundler
- **Browsers** - Client-side applications

## Key Features

- **Cross-Platform Compatibility**: Unified API across different runtimes
- **Modular Architecture**: Import only what you need
- **Effect Integration**: Built on Effect's type-safe, composable foundation
- **Consistent Error Handling**: Unified error management across platforms

## Installation

```bash
npm install @effect/platform
```

## Supported Modules

### Stable Modules

- `Command` - System command execution
- `FileSystem` - File and directory operations
- `KeyValueStore` - Key-value data storage
- `Path` - File path utilities
- `PlatformLogger` - File-based logging
- `Runtime` - Program execution with error handling
- `Terminal` - Terminal input/output operations

### Experimental Modules

- HTTP API, Client, and Server
- Socket communication
- Worker management

## Basic Usage Pattern

```typescript
import { Path } from "@effect/platform";
import { Effect } from "effect";

const program = Effect.gen(function* () {
	const path = yield* Path.Path;
	const myPath = path.join("tmp", "file.txt");
	console.log(myPath); // Cross-platform path handling
});
```

## Platform-Specific Contexts

Enable runtime-specific functionality using platform layers:

```typescript
import { NodeContext } from "@effect/platform-node";
import { BunContext } from "@effect/platform-bun";

// Node.js specific features
const nodeProgram = program.pipe(Effect.provide(NodeContext.layer));

// Bun specific features
const bunProgram = program.pipe(Effect.provide(BunContext.layer));
```
