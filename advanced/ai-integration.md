# AI Integration

Effect AI is an experimental set of libraries for integrating Large Language Models (LLMs) with the Effect ecosystem.

## Core Philosophy

- **Provider-Agnostic**: Write business logic without provider-specific concerns
- **Testable**: AI workflows that can be tested like any Effect program
- **Composable**: Build complex AI interactions from simple building blocks
- **Observable**: Built-in tracing and monitoring

## Package Structure

```typescript
// Core abstractions
import { AiLanguageModel, AiEmbeddingModel } from "@effect/ai";

// Provider implementations
import { OpenAiLanguageModel } from "@effect/ai-openai";
import { AnthropicLanguageModel } from "@effect/ai-anthropic";
```

## Key Features

1. **Text Generation**: Generate text from prompts
2. **Embeddings**: Create vector embeddings
3. **Tool Calling**: Integrate external tools
4. **Streaming**: Stream responses in real-time
5. **Structured Output**: Type-safe response parsing

## Getting Started

### Installation

```bash
npm install @effect/ai @effect/ai-openai effect
# or
pnpm add @effect/ai @effect/ai-openai effect
```

### Basic Setup

```typescript
import { AiLanguageModel } from "@effect/ai";
import { OpenAiLanguageModel } from "@effect/ai-openai";
import { Effect } from "effect";

// Define AI interaction
const generateJoke = Effect.gen(function* () {
	const response = yield* AiLanguageModel.generateText({
		prompt: "Generate a dad joke about programming",
	});
	return response.text;
});

// Configure model
const Gpt4o = OpenAiLanguageModel.model("gpt-4o");

// Run with model provided
const main = generateJoke.pipe(Effect.provide(Gpt4o));

Effect.runPromise(main).then(console.log);
```

## Provider Configuration

```typescript
// OpenAI with custom settings
const OpenAiLayer = OpenAiLanguageModel.layer({
	model: "gpt-4o",
	apiKey: process.env.OPENAI_API_KEY,
	temperature: 0.7,
	maxTokens: 1000,
});

// Anthropic configuration
const ClaudeLayer = AnthropicLanguageModel.layer({
	model: "claude-3-5-sonnet-20241022",
	apiKey: process.env.ANTHROPIC_API_KEY,
});
```

## Service Pattern

```typescript
// Define AI service
class JokeGenerator extends Context.Tag("JokeGenerator")<
	JokeGenerator,
	{
		readonly generate: (topic: string) => Effect.Effect<string>;
	}
>() {}

// Implement service
const JokeGeneratorLive = Layer.effect(
	JokeGenerator,
	Effect.gen(function* () {
		const ai = yield* AiLanguageModel;

		return {
			generate: (topic) =>
				Effect.gen(function* () {
					const response = yield* ai.generateText({
						prompt: `Generate a funny joke about ${topic}`,
					});
					return response.text;
				}),
		};
	})
);

// Use service
const program = Effect.gen(function* () {
	const jokes = yield* JokeGenerator;
	return yield* jokes.generate("databases");
});
```

## Execution Planning

Execution planning provides resilient strategies for LLM interactions with automatic retries and fallbacks.

### Creating Execution Plans

```typescript
import { ExecutionPlan } from "@effect/ai";

// Single model with retry
const SimplePlan = ExecutionPlan.make({
	provide: OpenAiLanguageModel.model("gpt-4o"),
	attempts: 3,
	schedule: Schedule.exponential("100 millis", 1.5),
});

// Multi-model fallback
const RobustPlan = ExecutionPlan.make(
	{
		// Try GPT-4 first
		provide: OpenAiLanguageModel.model("gpt-4o"),
		attempts: 2,
		schedule: Schedule.exponential("100 millis"),
		while: (error) => error._tag === "NetworkError",
	},
	{
		// Fallback to Claude
		provide: AnthropicLanguageModel.model("claude-3-5-sonnet"),
		attempts: 3,
		schedule: Schedule.exponential("200 millis"),
	}
);
```

### Conditional Retry Logic

```typescript
const ConditionalPlan = ExecutionPlan.make({
	provide: modelLayer,
	attempts: 5,
	schedule: Schedule.exponential("100 millis"),
	while: (error) => {
		// Retry on specific errors
		switch (error._tag) {
			case "NetworkError":
			case "RateLimitError":
				return true;
			case "InvalidRequestError":
				return false; // Don't retry
			default:
				return true;
		}
	},
});
```

### Using Execution Plans

```typescript
const reliableAI = Effect.gen(function* () {
	const response = yield* AiLanguageModel.generateText({
		prompt: "Complex task requiring reliability",
	}).pipe(Effect.provide(RobustPlan));
	return response.text;
});
```

## Tool Use

Tools allow LLMs to interact with external systems and perform actions.

### Defining Tools

```typescript
import { AiTool, AiToolkit } from "@effect/ai";
import * as S from "@effect/schema/Schema";

// Define a weather tool
const GetWeather = AiTool.make("GetWeather", {
	description: "Get current weather for a location",
	parameters: {
		location: S.String.annotations({
			description: "City name or coordinates",
		}),
		units: S.optional(S.Literal("celsius", "fahrenheit"), { default: () => "celsius" }),
	},
	failure: S.Struct({
		error: S.String,
	}),
});

// Define a calculation tool
const Calculate = AiTool.make("Calculate", {
	description: "Perform mathematical calculations",
	parameters: {
		expression: S.String.annotations({
			description: "Mathematical expression to evaluate",
		}),
	},
	failure: S.Struct({
		error: S.String,
	}),
});
```

### Implementing Tool Handlers

```typescript
// Weather service
class WeatherService extends Context.Tag("WeatherService")<
	WeatherService,
	{
		readonly getWeather: (
			location: string,
			units: string
		) => Effect.Effect<{ temp: number; description: string }>;
	}
>() {}

// Tool handlers layer
const ToolHandlers = Layer.effect(
	AiToolkit.Handlers,
	Effect.gen(function* () {
		const weather = yield* WeatherService;

		return AiToolkit.makeHandlers(
			AiTool.handler(GetWeather, (input) =>
				weather
					.getWeather(input.location, input.units)
					.pipe(Effect.mapError((e) => ({ error: String(e) })))
			),

			AiTool.handler(Calculate, (input) =>
				Effect.try({
					try: () => eval(input.expression),
					catch: (e) => ({ error: String(e) }),
				})
			)
		);
	})
);
```

### Using Tools with LLM

```typescript
// Create toolkit
const toolkit = AiToolkit.make(GetWeather, Calculate);

// Use tools in generation
const assistantWithTools = Effect.gen(function* () {
	const response = yield* AiLanguageModel.generateText({
		prompt: "What's the weather in Paris? Also calculate 25 * 4 + 10",
		tools: toolkit,
	});

	return response.text;
});
```
