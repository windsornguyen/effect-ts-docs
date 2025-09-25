# Command

The Command module provides a functional, effect-based approach to executing system commands with advanced configuration and robust error handling.

## Core Concepts

- **Command Creation**: Define commands with arguments and configuration
- **Execution Control**: Multiple execution modes for different use cases
- **Stream Processing**: Handle command output as streams
- **Process Management**: Full control over process lifecycle

## Creating Commands

```typescript
import { Command } from "@effect/platform";

// Basic command creation
const listFiles = Command.make("ls", "-al");
const gitStatus = Command.make("git", "status", "--porcelain");

// Command with environment variables
const envCommand = Command.make("node", "script.js").pipe(
	Command.env({ NODE_ENV: "production", DEBUG: "true" })
);

// Command with input
const echoCommand = Command.make("cat").pipe(Command.stdin("Hello, World!"));
```

## Execution Methods

### String Output

```typescript
const program = Effect.gen(function* () {
	const output = yield* Command.make("pwd").pipe(Command.string);
	console.log("Current directory:", output.trim());
});
```

### Line-by-Line Output

```typescript
const program = Effect.gen(function* () {
	const lines = yield* Command.make("ls", "-1").pipe(Command.lines);
	lines.forEach((line, index) => console.log(`${index + 1}: ${line}`));
});
```

### Stream Output

```typescript
import { Stream } from "effect";

const program = Effect.gen(function* () {
	const stream = yield* Command.make("tail", "-f", "log.txt").pipe(Command.stream);

	yield* stream.pipe(
		Stream.map((chunk) => chunk.toString()),
		Stream.tap(Console.log),
		Stream.runDrain
	);
});
```

### Exit Code Only

```typescript
const program = Effect.gen(function* () {
	const exitCode = yield* Command.make("test", "-f", "file.txt").pipe(Command.exitCode);

	if (exitCode === 0) {
		console.log("File exists");
	} else {
		console.log("File does not exist");
	}
});
```

## Advanced Process Management

```typescript
const program = Effect.gen(function* () {
	const process = yield* Command.make("long-running-command").pipe(Command.start);

	// Get all process details
	const [exitCode, stdout, stderr] = yield* Effect.all([
		process.exitCode,
		Stream.runCollect(process.stdout).pipe(Effect.map((chunks) => chunks.join(""))),
		Stream.runCollect(process.stderr).pipe(Effect.map((chunks) => chunks.join(""))),
	]);

	return { exitCode, stdout, stderr };
});
```

## Configuration Options

```typescript
const configuredCommand = Command.make("npm", "install").pipe(
	// Set working directory
	Command.workingDirectory("/path/to/project"),

	// Set environment variables
	Command.env({
		NODE_ENV: "production",
		PATH: "/usr/local/bin:/usr/bin:/bin",
	}),

	// Provide stdin input
	Command.stdin("user input"),

	// Run in shell
	Command.runInShell(true)
);
```

## Error Handling

```typescript
const robustCommand = Effect.gen(function* () {
	const result = yield* Command.make("risky-command").pipe(
		Command.string,
		Effect.catchTags({
			SystemError: (error) => Effect.succeed(`Command failed: ${error.message}`),
			BadArgument: (error) => Effect.fail(`Invalid arguments: ${error.message}`),
		})
	);
	return result;
});
```

## Practical Examples

### Git Operations

```typescript
const gitOperations = {
	status: () =>
		Command.make("git", "status", "--porcelain").pipe(
			Command.lines,
			Effect.map((lines) => lines.filter((line) => line.trim().length > 0))
		),

	commit: (message: string) =>
		Command.make("git", "commit", "-m", message).pipe(
			Command.string,
			Effect.map((output) => output.includes("nothing to commit"))
		),

	push: () =>
		Command.make("git", "push").pipe(
			Command.exitCode,
			Effect.map((code) => code === 0)
		),
};
```

### Build Pipeline

```typescript
const buildPipeline = Effect.gen(function* () {
	// Install dependencies
	yield* Command.make("npm", "install").pipe(
		Command.string,
		Effect.tap(() => Console.log("Dependencies installed"))
	);

	// Run tests
	const testResult = yield* Command.make("npm", "test").pipe(Command.exitCode);

	if (testResult !== 0) {
		return yield* Effect.fail("Tests failed");
	}

	// Build application
	yield* Command.make("npm", "run", "build").pipe(
		Command.string,
		Effect.tap(() => Console.log("Build completed"))
	);

	return "Pipeline completed successfully";
});
```

## Best Practices

- Use appropriate execution method based on output needs
- Handle errors explicitly with tagged error types
- Leverage streaming for large outputs or long-running processes
- Set environment variables and working directory as needed
- Use `Effect.timeout` for commands that might hang
- Test commands across different platforms when building cross-platform tools
