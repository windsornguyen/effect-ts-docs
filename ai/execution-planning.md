# Execution Planning

Execution planning provides resilient strategies for LLM interactions with automatic retries and fallbacks.

## Creating Execution Plans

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

## Conditional Retry Logic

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

## Using Execution Plans

```typescript
const reliableAI = Effect.gen(function* () {
	const response = yield* AiLanguageModel.generateText({
		prompt: "Complex task requiring reliability",
	}).pipe(Effect.provide(RobustPlan));
	return response.text;
});
```
