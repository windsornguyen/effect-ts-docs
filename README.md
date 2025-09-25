# Effect Documentation

A comprehensive guide to Effect, the powerful TypeScript library for building robust, composable applications with advanced error handling, dependency injection, and concurrency primitives.

## Table of Contents

### 🚀 Getting Started

Begin your journey with Effect fundamentals:

- [Installation & Setup](getting-started/installation.md) - Install Effect across different platforms
- [Importing Effect](getting-started/importing.md) - Import patterns and module organization
- [Building Pipelines](getting-started/building-pipelines.md) - Compose operations with pipes
- [Control Flow](getting-started/control-flow.md) - Conditional logic and loops
- [Create Effect App](getting-started/create-effect-app.md) - Scaffolding tool for new projects

### 🧠 Core Concepts

Master the fundamental building blocks:

- [Introduction](core/introduction.md) - Effect overview, philosophy, and benefits
- [The Effect Type](core/effect-type.md) - Understanding Effect<A, E, R>
- [Generators](core/generators.md) - Using generator functions for async/await-like syntax
- [Configuration](core/configuration.md) - Declarative configuration management
- [Runtime System](core/runtime.md) - How Effect executes programs

### ⚠️ Error Management

Handle errors with precision and confidence:

- [Expected Errors](error-management/expected-errors.md) - Type-safe error handling
- [Unexpected Errors](error-management/unexpected-errors.md) - Dealing with defects
- [Error Accumulation](error-management/error-accumulation.md) - Collecting multiple errors
- [Fallback Strategies](error-management/fallback.md) - Alternative execution paths
- [Pattern Matching](error-management/matching.md) - Sophisticated error handling
- [Retry Mechanisms](error-management/retrying.md) - Transient failure recovery
- [Sandboxing](error-management/sandboxing.md) - Detailed error cause inspection
- [Timeout Handling](error-management/timing-out.md) - Time limit enforcement
- [Parallel & Sequential Errors](error-management/parallel-sequential-errors.md) - Error handling in concurrent contexts
- [Yieldable Errors](error-management/yieldable-errors.md) - Direct error yielding in generators
- [Error Channel Operations](error-management/error-channel-operations.md) - Transform and inspect errors

### 🔄 Concurrency

Build concurrent applications safely:

- [Basic Concurrency](concurrency/basic-concurrency.md) - Parallel execution fundamentals
- [Fibers](concurrency/fibers.md) - Lightweight virtual threads
- [Deferred](concurrency/deferred.md) - One-time asynchronous variables
- [Queue](concurrency/queue.md) - Type-safe in-memory queues
- [Latch](concurrency/latch.md) - One-time gate synchronization
- [PubSub](concurrency/pubsub.md) - Publish-subscribe messaging
- [Semaphore](concurrency/semaphore.md) - Resource access control

### 📊 Data Types

Work with immutable, composable data structures:

- [Option](data-types/option.md) - Handle optional values safely
- [Either](data-types/either.md) - Represent success or failure
- [Chunk](data-types/chunk.md) - Immutable collections optimized for concatenation
- [Cause](data-types/cause.md) - Comprehensive error representation
- [Exit](data-types/exit.md) - Rich workflow result representation
- [BigDecimal](data-types/bigdecimal.md) - Arbitrary-precision decimal arithmetic
- [Data](data-types/data.md) - Immutable data with structural equality
- [DateTime](data-types/datetime.md) - Robust date and time handling
- [Duration](data-types/duration.md) - Time span representation and operations
- [HashSet](data-types/hashset.md) - Immutable, hash-based sets
- [Redacted](data-types/redacted.md) - Secure handling of sensitive information

### 🔍 Schema

Type-safe validation and transformation:

- [Introduction](schema/introduction.md) - Schema validation overview
- [Basic Usage](schema/basic-usage.md) - Creating and using schemas
- [Getting Started](schema/getting-started.md) - Quick start guide
- [Transformations](schema/transformations.md) - Convert between representations
- [Filters](schema/filters.md) - Custom validation logic
- [Error Messages](schema/error-messages.md) - Customizing validation errors
- [Error Formatters](schema/error-formatters.md) - Format errors for display
- [Advanced Usage](schema/advanced-usage.md) - Complex schema patterns
- [Annotations](schema/annotations.md) - Add metadata to schemas
- [Arbitrary](schema/arbitrary.md) - Generate test data
- [Class APIs](schema/class-apis.md) - Object-oriented schema patterns
- [Default Constructors](schema/default-constructors.md) - Automatic value creation
- [Effect Data Types](schema/effect-data-types.md) - Integration with Effect types
- [Equivalence](schema/equivalence.md) - Value comparison strategies
- [JSON Schema](schema/json-schema.md) - JSON Schema integration
- [Pretty Printer](schema/pretty-printer.md) - Human-readable schema output
- [Projections](schema/projections.md) - Extract schema subsets
- [Standard Schema](schema/standard-schema.md) - Common schema patterns

### 🖥️ Platform

Cross-platform abstractions for runtime environments:

- [Introduction](platform/introduction.md) - Platform abstraction overview
- [Command](platform/command.md) - System command execution
- [FileSystem](platform/filesystem.md) - File and directory operations
- [KeyValueStore](platform/keyvaluestore.md) - Key-value data storage
- [Path](platform/path.md) - Cross-platform path utilities
- [PlatformLogger](platform/platformlogger.md) - File-based logging
- [Runtime](platform/runtime.md) - Program execution with error handling
- [Terminal](platform/terminal.md) - Terminal input/output operations

### 🎯 Advanced Topics

Specialized features for complex applications:

- [AI Integration](advanced/ai-integration.md) - Large Language Model integration
- [Micro](advanced/micro.md) - Lightweight Effect alternative
- [Caching](advanced/caching.md) - Performance optimization with caching
- [Scheduling](advanced/scheduling.md) - Time-based operations
- [Streams](advanced/streams.md) - Reactive stream processing
- [Sinks](advanced/sinks.md) - Stream consumption operations
- [Testing](advanced/testing.md) - TestClock and testing utilities
- [Observability](advanced/observability.md) - Logging, metrics, and tracing

### 🔧 Tools & Utilities

Development tools and utility patterns:

- [Batching](tools/batching.md) - Request optimization patterns
- [Code Style](tools/code-style.md) - Best practices and guidelines
- [Behaviour](tools/behaviour.md) - Equivalence and Order utilities
- [Traits](tools/traits.md) - Equal and Hash implementations

## Quick Reference

- [Effect Quick Reference](effect-quick-reference.md) - Concise API reference

## Additional Resources

- [Links & References](links.md) - External resources and community links

## Navigation Tips

- **New to Effect?** Start with [Getting Started](getting-started/) and [Core Concepts](core/)
- **Need error handling?** Check out [Error Management](error-management/)
- **Building concurrent apps?** Explore [Concurrency](concurrency/)
- **Working with data?** Browse [Data Types](data-types/) and [Schema](schema/)
- **Platform integration?** See [Platform](platform/)
- **Advanced features?** Dive into [Advanced Topics](advanced/)

## Contributing

This documentation is organized to be modular and focused. Each file covers a specific topic to make it easy to find relevant information and understand complex concepts.

Each section builds upon previous concepts, so following the recommended reading order will provide the best learning experience.
