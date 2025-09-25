# Tool Use

Tools allow LLMs to interact with external systems and perform actions.

## Defining Tools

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

## Implementing Tool Handlers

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

## Using Tools with LLM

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
}).pipe(Effect.provide(ToolHandlers), Effect.provide(OpenAiLayer));
```

## Advanced Tool Patterns

```typescript
// Tool with Effect dependencies
const DatabaseQuery = AiTool.make("DatabaseQuery", {
	description: "Query the database",
	parameters: {
		query: S.String,
		limit: S.optional(S.Number, { default: () => 10 }),
	},
});

// Handler with database dependency
const DbToolHandler = Layer.effect(
	AiToolkit.Handlers,
	Effect.gen(function* () {
		const db = yield* Database;

		return AiToolkit.makeHandlers(
			AiTool.handler(DatabaseQuery, ({ query, limit }) =>
				db.query(query, limit).pipe(Effect.mapError((e) => ({ error: e.message })))
			)
		);
	})
).pipe(Layer.provide(DatabaseLive));
```

## Best Practices

### Tool Design

- Clear, specific descriptions
- Well-documented parameters
- Meaningful error messages
- Single responsibility per tool

### Error Handling

- Map domain errors to tool failures
- Provide helpful error context
- Consider retry strategies

### Security

- Validate tool inputs
- Limit tool capabilities
- Audit tool usage
- Implement rate limiting

### Testing

- Mock tool handlers for tests
- Test error scenarios
- Verify tool selection logic
