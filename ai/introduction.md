# Introduction to Effect AI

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

## Installation

```bash
npm install @effect/ai @effect/ai-openai effect
# or
pnpm add @effect/ai @effect/ai-openai effect
```

## Basic Setup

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
