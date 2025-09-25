# Terminal

The Terminal module provides an abstraction for terminal input and output operations, enabling interactive command-line applications with type-safe terminal interactions.

## Core Concepts

- **Terminal Abstraction**: Unified interface for terminal operations
- **Input Handling**: Read user input with proper error management
- **Output Management**: Display text with formatting control
- **Interactive Applications**: Build command-line interfaces and games

## Basic Terminal Operations

```typescript
import { Terminal } from "@effect/platform";
import { Effect } from "effect";

const basicTerminal = Effect.gen(function* () {
	const terminal = yield* Terminal.Terminal;

	// Display output to the terminal
	yield* terminal.display("Welcome to the application!");
	yield* terminal.display("Please enter your name:");

	// Read user input
	const name = yield* terminal.readLine();

	yield* terminal.display(`Hello, ${name}!`);
});
```

## Interactive Input Validation

```typescript
const validatedInput = Effect.gen(function* () {
	const terminal = yield* Terminal.Terminal;

	const getValidEmail = (): Effect.Effect<string, never, Terminal.Terminal> =>
		Effect.gen(function* () {
			yield* terminal.display("Enter your email address:");
			const input = yield* terminal.readLine();

			if (input.includes("@") && input.includes(".")) {
				return input;
			} else {
				yield* terminal.display("Invalid email format. Please try again.");
				return yield* getValidEmail(); // Recursive retry
			}
		});

	const email = yield* getValidEmail();
	yield* terminal.display(`Email confirmed: ${email}`);

	return email;
});
```

## Menu System

```typescript
const createMenu = (options: string[]) =>
	Effect.gen(function* () {
		const terminal = yield* Terminal.Terminal;

		const displayMenu = Effect.gen(function* () {
			yield* terminal.display("\nSelect an option:");
			options.forEach((option, index) => Effect.sync(() => console.log(`${index + 1}. ${option}`)));
			yield* terminal.display("Enter your choice (number):");
		});

		const getChoice = (): Effect.Effect<number, never, Terminal.Terminal> =>
			Effect.gen(function* () {
				yield* displayMenu;
				const input = yield* terminal.readLine();
				const choice = parseInt(input, 10);

				if (choice >= 1 && choice <= options.length) {
					return choice - 1; // Return 0-based index
				} else {
					yield* terminal.display("Invalid choice. Please try again.");
					return yield* getChoice();
				}
			});

		return yield* getChoice();
	});

// Usage
const mainMenu = createMenu(["View Profile", "Edit Settings", "View Reports", "Exit"]);

const menuApp = Effect.gen(function* () {
	const choice = yield* mainMenu;
	const terminal = yield* Terminal.Terminal;

	switch (choice) {
		case 0:
			yield* terminal.display("Viewing profile...");
			break;
		case 1:
			yield* terminal.display("Editing settings...");
			break;
		case 2:
			yield* terminal.display("Viewing reports...");
			break;
		case 3:
			yield* terminal.display("Goodbye!");
			break;
	}
});
```

## Progress Indicators

```typescript
const progressIndicator = (total: number, current: number) => {
	const percentage = Math.round((current / total) * 100);
	const barLength = 40;
	const filledLength = Math.round((barLength * current) / total);
	const bar = "█".repeat(filledLength) + "░".repeat(barLength - filledLength);

	return `Progress: [${bar}] ${percentage}% (${current}/${total})`;
};

const longRunningTask = Effect.gen(function* () {
	const terminal = yield* Terminal.Terminal;
	const total = 10;

	for (let i = 0; i <= total; i++) {
		yield* terminal.display(`\r${progressIndicator(total, i)}`);
		yield* Effect.sleep("500 millis"); // Simulate work
	}

	yield* terminal.display("\nTask completed!");
});
```

## Interactive Game Example

```typescript
const numberGuessingGame = Effect.gen(function* () {
	const terminal = yield* Terminal.Terminal;
	const secretNumber = Math.floor(Math.random() * 100) + 1;
	let attempts = 0;
	const maxAttempts = 7;

	yield* terminal.display("🎯 Number Guessing Game!");
	yield* terminal.display("I'm thinking of a number between 1 and 100.");
	yield* terminal.display(`You have ${maxAttempts} attempts to guess it.`);

	const gameLoop = (): Effect.Effect<boolean, never, Terminal.Terminal> =>
		Effect.gen(function* () {
			if (attempts >= maxAttempts) {
				yield* terminal.display(`💀 Game over! The number was ${secretNumber}`);
				return false;
			}

			yield* terminal.display(`\nAttempt ${attempts + 1}/${maxAttempts}`);
			yield* terminal.display("Enter your guess:");

			const input = yield* terminal.readLine();
			const guess = parseInt(input, 10);

			if (isNaN(guess) || guess < 1 || guess > 100) {
				yield* terminal.display("❌ Please enter a valid number between 1 and 100");
				return yield* gameLoop();
			}

			attempts++;

			if (guess === secretNumber) {
				yield* terminal.display(`🎉 Congratulations! You guessed it in ${attempts} attempts!`);
				return true;
			} else if (guess < secretNumber) {
				yield* terminal.display("📈 Too low! Try a higher number.");
			} else {
				yield* terminal.display("📉 Too high! Try a lower number.");
			}

			return yield* gameLoop();
		});

	yield* gameLoop();
});
```

## Command Line Interface Framework

```typescript
interface Command {
	name: string;
	description: string;
	handler: Effect.Effect<void, CommandError, Terminal.Terminal>;
}

const createCLI = (commands: Command[]) => {
	const showHelp = Effect.gen(function* () {
		const terminal = yield* Terminal.Terminal;

		yield* terminal.display("Available commands:");
		for (const cmd of commands) {
			yield* terminal.display(`  ${cmd.name.padEnd(15)} - ${cmd.description}`);
		}
		yield* terminal.display("  help             - Show this help message");
		yield* terminal.display("  exit             - Exit the application");
	});

	const commandLoop = (): Effect.Effect<void, never, Terminal.Terminal> =>
		Effect.gen(function* () {
			const terminal = yield* Terminal.Terminal;

			yield* terminal.display("\n> ");
			const input = yield* terminal.readLine();
			const [commandName, ...args] = input.trim().split(" ");

			if (commandName === "exit") {
				yield* terminal.display("Goodbye!");
				return;
			}

			if (commandName === "help" || commandName === "") {
				yield* showHelp;
				return yield* commandLoop();
			}

			const command = commands.find((cmd) => cmd.name === commandName);
			if (command) {
				yield* command.handler;
			} else {
				yield* terminal.display(`Unknown command: ${commandName}`);
				yield* terminal.display("Type 'help' for available commands.");
			}

			return yield* commandLoop();
		});

	return commandLoop;
};
```
