# FileSystem

The FileSystem module provides comprehensive, effect-based file and directory operations with platform-agnostic interfaces and robust error handling.

## Core Concepts

- **Universal Interface**: Consistent API across all supported platforms
- **Effect Integration**: All operations return Effects for composability
- **Stream Support**: Efficient handling of large files through streaming
- **Error Safety**: Explicit error handling with typed error channels

## Basic File Operations

### Reading Files

```typescript
import { FileSystem } from "@effect/platform";
import { Effect } from "effect";

const program = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Read file as string
	const content = yield* fs.readFileString("config.json");
	const config = JSON.parse(content);

	// Read file as Uint8Array
	const binaryData = yield* fs.readFile("image.png");

	return { config, imageSize: binaryData.length };
});
```

### Writing Files

```typescript
const writeFiles = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Write string to file
	yield* fs.writeFileString("output.txt", "Hello, World!");

	// Write binary data
	const imageData = new Uint8Array([
		/* image bytes */
	]);
	yield* fs.writeFile("copy.png", imageData);

	// Append to file
	yield* fs.appendFileString("log.txt", "New log entry\n");
});
```

## Directory Management

```typescript
const directoryOps = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Create directory (with parents)
	yield* fs.makeDirectory("path/to/new/dir", { recursive: true });

	// List directory contents
	const files = yield* fs.readDirectory("src");

	// Check if path exists
	const exists = yield* fs.exists("package.json");

	// Remove file or directory
	yield* fs.remove("temp-file.txt");
	yield* fs.remove("temp-dir", { recursive: true });

	return { files, exists };
});
```

## File Metadata and Permissions

```typescript
const fileInfo = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Get file stats
	const stats = yield* fs.stat("important-file.txt");
	console.log({
		size: stats.size,
		isFile: stats.type === "File",
		isDirectory: stats.type === "Directory",
		modified: stats.mtime,
	});

	// Change permissions (Unix-like systems)
	yield* fs.chmod("script.sh", 0o755); // Make executable

	// Change ownership (Unix-like systems)
	yield* fs.chown("data.txt", 1000, 1000); // uid, gid

	// Create symbolic link
	yield* fs.symlink("target.txt", "link.txt");
});
```

## Streaming File Operations

```typescript
import { Stream } from "effect";

const streamOperations = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Stream file reading
	const readStream = fs.stream("large-file.txt", { chunkSize: 64 * 1024 });

	// Process file in chunks
	yield* readStream.pipe(
		Stream.map((chunk) => chunk.toString()),
		Stream.filter((line) => line.includes("important")),
		Stream.tap((line) => Console.log(`Found: ${line}`)),
		Stream.runDrain
	);

	// Stream file writing
	const writeStream = fs.sink("output.txt");
	const data = Stream.fromIterable(["line 1\n", "line 2\n", "line 3\n"]);

	yield* data.pipe(
		Stream.map((str) => new TextEncoder().encode(str)),
		Stream.run(writeStream)
	);
});
```

## File Watching

```typescript
const watchFiles = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Watch for file changes
	const watcher = fs.watch("src");

	yield* watcher.pipe(
		Stream.tap((event) => Console.log(`File ${event.type}: ${event.paths.join(", ")}`)),
		Stream.take(10), // Watch for 10 events
		Stream.runDrain
	);
});
```

## Temporary Files and Directories

```typescript
const tempOperations = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Create temporary file with automatic cleanup
	yield* fs.makeTempFile().pipe(
		Effect.flatMap((tempPath) =>
			Effect.gen(function* () {
				yield* fs.writeFileString(tempPath, "temporary data");
				const content = yield* fs.readFileString(tempPath);
				return content;
				// File is automatically cleaned up when effect completes
			})
		)
	);

	// Create temporary directory
	yield* fs.makeTempDirectory().pipe(
		Effect.flatMap((tempDir) =>
			Effect.gen(function* () {
				const filePath = `${tempDir}/work.txt`;
				yield* fs.writeFileString(filePath, "work in progress");
				return yield* fs.readFileString(filePath);
				// Directory is automatically cleaned up
			})
		)
	);
});
```

## Advanced File Operations

```typescript
const advancedOps = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Copy file
	yield* fs.copy("source.txt", "destination.txt");

	// Move/rename file
	yield* fs.rename("old-name.txt", "new-name.txt");

	// Copy directory recursively
	yield* fs.copy("src-dir", "dest-dir", { recursive: true });

	// Get real path (resolve symlinks)
	const realPath = yield* fs.realPath("might-be-symlink.txt");

	// Create hard link
	yield* fs.link("original.txt", "hardlink.txt");
});
```

## Error Handling

```typescript
const robustFileOps = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	const result = yield* fs.readFileString("might-not-exist.txt").pipe(
		Effect.catchTags({
			SystemError: (error) => {
				if (error.reason === "NotFound") {
					return Effect.succeed("File not found, using default content");
				}
				return Effect.fail(`File system error: ${error.message}`);
			},
		})
	);

	return result;
});
```

## Testing with Mock FileSystem

```typescript
import { FileSystem } from "@effect/platform";

const testFileOps = Effect.gen(function* () {
	const mockContent = new Map([
		["config.json", '{"env": "test"}'],
		["data.txt", "test data"],
	]);

	const result = yield* myFileFunction();

	// Test expects specific file operations
}).pipe(
	Effect.provide(FileSystem.layerNoop) // Mock file system
);
```

## Practical Examples

### Configuration Loader

```typescript
const loadConfig = Effect.gen(function* () {
	const fs = yield* FileSystem.FileSystem;

	// Try multiple config locations
	const configPaths = ["./config.json", "./config/app.json", "/etc/myapp/config.json"];

	for (const path of configPaths) {
		const exists = yield* fs.exists(path);
		if (exists) {
			const content = yield* fs.readFileString(path);
			return JSON.parse(content);
		}
	}

	return yield* Effect.fail("No configuration file found");
});
```

### Log File Manager

```typescript
const logManager = {
	write: (message: string) =>
		Effect.gen(function* () {
			const fs = yield* FileSystem.FileSystem;
			const timestamp = new Date().toISOString();
			const logEntry = `[${timestamp}] ${message}\n`;

			yield* fs.appendFileString("app.log", logEntry);
		}),

	rotate: () =>
		Effect.gen(function* () {
			const fs = yield* FileSystem.FileSystem;
			const exists = yield* fs.exists("app.log");

			if (exists) {
				const stats = yield* fs.stat("app.log");
				if (stats.size > 10 * 1024 * 1024) {
					// 10MB
					const timestamp = Date.now();
					yield* fs.rename("app.log", `app.log.${timestamp}`);
				}
			}
		}),
};
```

## Best Practices

- Use streaming for large files to avoid memory issues
- Always handle potential file system errors explicitly
- Use temporary files for atomic operations
- Leverage the testing layer for unit tests
- Set appropriate permissions when creating files
- Use `exists()` checks before file operations when uncertainty exists
- Prefer `readFileString` for text files and `readFile` for binary data
