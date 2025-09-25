# Path

The Path module provides cross-platform file path manipulation utilities with a consistent API across different operating systems.

## Core Concepts

- **Cross-Platform Compatibility**: Unified path operations across Windows, macOS, and Linux
- **Immutable Operations**: All path operations return new values without side effects
- **Effect Integration**: Path service accessed through Effect context
- **POSIX and Windows Support**: Handles platform-specific path conventions

## Basic Path Operations

```typescript
import { Path } from "@effect/platform";
import { Effect } from "effect";

const pathOperations = Effect.gen(function* () {
	const path = yield* Path.Path;

	// Join path segments
	const filePath = path.join("src", "components", "Button.tsx");
	console.log(filePath); // "src/components/Button.tsx" (Unix) or "src\components\Button.tsx" (Windows)

	// Get directory name
	const dir = path.dirname("/home/user/documents/file.txt");
	console.log(dir); // "/home/user/documents"

	// Get base name
	const base = path.basename("/home/user/documents/file.txt");
	console.log(base); // "file.txt"

	// Get file extension
	const ext = path.extname("document.pdf");
	console.log(ext); // ".pdf"

	return { filePath, dir, base, ext };
});
```

## Path Analysis

```typescript
const pathAnalysis = Effect.gen(function* () {
	const path = yield* Path.Path;

	// Check if path is absolute
	const isAbs1 = path.isAbsolute("/home/user/file.txt"); // true (Unix)
	const isAbs2 = path.isAbsolute("C:\\Users\\file.txt"); // true (Windows)
	const isAbs3 = path.isAbsolute("relative/path.txt"); // false

	// Parse path into components
	const parsed = path.parse("/home/user/documents/report.pdf");
	console.log(parsed);
	// {
	//   root: "/",
	//   dir: "/home/user/documents",
	//   base: "report.pdf",
	//   ext: ".pdf",
	//   name: "report"
	// }

	return { isAbs1, isAbs2, isAbs3, parsed };
});
```

## Path Resolution and Normalization

```typescript
const pathResolution = Effect.gen(function* () {
	const path = yield* Path.Path;

	// Resolve relative paths to absolute
	const resolved = path.resolve("src", "../lib", "utils.ts");
	console.log(resolved); // Absolute path to utils.ts

	// Normalize path (resolve . and .. segments)
	const normalized = path.normalize("src/../lib/./utils/../index.ts");
	console.log(normalized); // "lib/index.ts"

	// Get relative path between two paths
	const relative = path.relative("/home/user/project", "/home/user/project/src/index.ts");
	console.log(relative); // "src/index.ts"

	return { resolved, normalized, relative };
});
```

## Path Construction

```typescript
const pathConstruction = Effect.gen(function* () {
	const path = yield* Path.Path;

	// Format path from components
	const formatted = path.format({
		root: "/",
		dir: "/home/user/documents",
		base: "report.pdf",
	});
	console.log(formatted); // "/home/user/documents/report.pdf"

	// Build paths programmatically
	const projectPath = path.join(process.cwd(), "src");
	const componentPath = path.join(projectPath, "components", "Button.tsx");

	// Convert path separators
	const windowsPath = path.normalize("src/components/Button.tsx");
	console.log(windowsPath); // Normalized for current platform

	return { formatted, projectPath, componentPath, windowsPath };
});
```

## Practical Examples

### Project File Structure Navigation

```typescript
const projectNavigator = {
	getSrcPath: (filename: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			return path.join("src", filename);
		}),

	getTestPath: (srcFile: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const parsed = path.parse(srcFile);
			const testFile = `${parsed.name}.test${parsed.ext}`;
			return path.join("tests", testFile);
		}),

	getDistPath: (srcFile: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const relativePath = path.relative("src", srcFile);
			const parsed = path.parse(relativePath);
			const jsFile = `${parsed.name}.js`;
			return path.join("dist", parsed.dir, jsFile);
		}),
};

// Usage
const navigation = Effect.gen(function* () {
	const srcFile = yield* projectNavigator.getSrcPath("components/Button.tsx");
	const testFile = yield* projectNavigator.getTestPath(srcFile);
	const distFile = yield* projectNavigator.getDistPath(srcFile);

	return { srcFile, testFile, distFile };
});
```

### Configuration File Finder

```typescript
const configFinder = {
	findConfig: (startDir: string, configName: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const fs = yield* FileSystem.FileSystem;

			let currentDir = startDir;
			const root = path.parse(currentDir).root;

			while (currentDir !== root) {
				const configPath = path.join(currentDir, configName);
				const exists = yield* fs.exists(configPath);

				if (exists) {
					return Option.some(configPath);
				}

				currentDir = path.dirname(currentDir);
			}

			return Option.none();
		}),

	findConfigInAncestors: (filePath: string, configNames: string[]) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const startDir = path.dirname(filePath);

			for (const configName of configNames) {
				const found = yield* configFinder.findConfig(startDir, configName);
				if (Option.isSome(found)) {
					return found;
				}
			}

			return Option.none();
		}),
};
```

### Path Utilities for Build Tools

```typescript
const buildUtils = {
	resolveEntry: (entry: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;

			if (path.isAbsolute(entry)) {
				return entry;
			}

			return path.resolve(process.cwd(), entry);
		}),

	createOutputPath: (inputPath: string, outputDir: string, newExt?: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const parsed = path.parse(inputPath);
			const fileName = newExt ? `${parsed.name}.${newExt}` : parsed.base;

			return path.join(outputDir, fileName);
		}),

	makeRelativeToBase: (fullPath: string, basePath: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;

			if (!path.isAbsolute(fullPath)) {
				return fullPath;
			}

			return path.relative(basePath, fullPath);
		}),

	ensureTrailingSlash: (dirPath: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const sep = path.sep;

			return dirPath.endsWith(sep) ? dirPath : `${dirPath}${sep}`;
		}),
};
```

### Cross-Platform Path Handling

```typescript
const crossPlatformPaths = Effect.gen(function* () {
	const path = yield* Path.Path;

	// Handle different path separators
	const normalizePath = (inputPath: string) => {
		// Convert all separators to current platform
		return path.normalize(inputPath.replace(/[/\\]/g, path.sep));
	};

	// Build paths that work on all platforms
	const configPaths = [
		path.join(os.homedir(), ".myapp", "config.json"),
		path.join("/etc", "myapp", "config.json"),
		path.join(process.cwd(), "config", "app.json"),
	];

	// Convert Windows paths to POSIX for URLs
	const toPosixPath = (windowsPath: string) => {
		return windowsPath.replace(/\\/g, "/");
	};

	// Convert POSIX paths to Windows
	const toWindowsPath = (posixPath: string) => {
		return posixPath.replace(/\//g, "\\");
	};

	return {
		configPaths,
		normalized: normalizePath("src\\components/Button.tsx"),
		posix: toPosixPath("src\\components\\Button.tsx"),
		windows: toWindowsPath("src/components/Button.tsx"),
	};
});
```

### File Extension Management

```typescript
const extensionUtils = {
	changeExtension: (filePath: string, newExt: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const parsed = path.parse(filePath);

			return path.format({
				...parsed,
				base: undefined, // Remove base to use name + ext
				ext: newExt.startsWith(".") ? newExt : `.${newExt}`,
			});
		}),

	removeExtension: (filePath: string) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const parsed = path.parse(filePath);

			return path.format({
				...parsed,
				base: undefined,
				ext: "",
			});
		}),

	hasExtension: (filePath: string, extensions: string[]) =>
		Effect.gen(function* () {
			const path = yield* Path.Path;
			const ext = path.extname(filePath).toLowerCase();

			return extensions.some(
				(validExt) => ext === (validExt.startsWith(".") ? validExt : `.${validExt}`)
			);
		}),
};
```

## Platform-Specific Considerations

```typescript
const platformSpecific = Effect.gen(function* () {
	const path = yield* Path.Path;

	// Get platform-specific separator
	const separator = path.sep; // "/" on Unix, "\" on Windows

	// Handle drive letters on Windows
	const windowsPath = "C:\\Users\\John\\Documents";
	const parsed = path.parse(windowsPath);
	console.log(parsed.root); // "C:\\" on Windows, "/" on Unix

	// Safe path joining regardless of platform
	const safePath = path.join("home", "user", "documents", "file.txt");

	return { separator, parsed, safePath };
});
```

## Best Practices

- Always use `path.join()` instead of string concatenation for paths
- Use `path.resolve()` to convert relative paths to absolute paths
- Use `path.normalize()` to clean up paths with `..` and `.` segments
- Check `path.isAbsolute()` before making assumptions about path type
- Use `path.relative()` for calculating relative paths between locations
- Parse paths with `path.parse()` for detailed component access
- Handle both POSIX and Windows path formats in cross-platform code
- Use the Path service consistently rather than Node.js path module directly
- Test path operations on different platforms when building cross-platform tools
