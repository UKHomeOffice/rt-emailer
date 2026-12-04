# Copilot Instructions

## Repository Context

- This project uses Scala 3.7.1, http4s, Cats Effect, FS2, Circe, and MUnit with Cats Effect.
- PostgreSQL access uses Skunk. Legacy MongoDB support and Mongo-shaped email data remain for compatibility; do not remove or redesign them without checking existing callers and requirements.
- Use the existing dependency and build conventions in `build.sbt` and `project/Dependencies.scala`. Avoid introducing dependencies without a clear need.
- `sbt test` is the project test command. The build runs Scalafmt and Scalafix on compile; keep changes compatible with those checks.

## Scala 3 Principles

- Prefer idiomatic Scala 3 over Java-style implementations.
- Prefer immutable data structures.
- Avoid mutable state and `var` where possible.
- Use `Option` instead of `null`.
- Prefer expression-oriented code.
- Prefer composition over inheritance.
- Prefer Scala 3 language features over legacy Scala 2 patterns.
- Use significant indentation syntax where it matches the surrounding codebase.
- Prefer enums over sealed trait hierarchies for simple algebraic data types.
- Prefer extension methods over utility objects when appropriate.
- Prefer `given` and `using` over implicit parameters and implicit values.
- Prefer opaque types for lightweight domain modelling where suitable.
- Prefer union and intersection types when they improve type safety and readability.

## Scala 3 Code Style

- Explicitly declare types for all public API members, including method return types.
- Use type inference for local values where the type is obvious.
- Keep methods small and focused.
- Use descriptive names.
- Follow existing patterns in the surrounding codebase.
- Do not introduce new libraries without clear justification.
- Prefer pattern matching over chains of conditional logic when it improves clarity.
- Prefer `match` expressions that are exhaustive.
- Avoid wildcard imports unless already established in the codebase.
- Use string interpolation instead of string concatenation.
- Prefer `final` for classes that are not intended to be extended.

## Functional Programming

- Prefer pure functions where practical.
- Minimise side effects and isolate them at application boundaries.
- Prefer higher-order functions (`map`, `flatMap`, `fold`, `collect`, etc.) over imperative loops.
- Prefer `Either`, `Option`, or domain-specific ADTs over exceptions for expected failure scenarios.
- Avoid calling `.get` on `Option`.
- Avoid unsafe operations such as `.head`, `.tail`, or unchecked casts unless safety is guaranteed.

## Collections

- Prefer immutable collections from the Scala standard library.
- Use collection transformations rather than mutable accumulation.
- Prefer `Vector` for indexed immutable collections and `List` for recursive or prepend-heavy use cases.
- Avoid unnecessary collection conversions.
- Choose collection types deliberately based on access and update patterns.

## Testing

- Generate unit tests for new business logic.
- Follow existing test patterns.
- Test behaviour rather than implementation details.
- Test success paths, failure paths, and edge cases.
- Use table-driven tests where multiple similar scenarios exist.
- Keep tests deterministic and avoid timing-based assertions where possible.

## Architecture

- Keep business logic separate from controllers, endpoints, and infrastructure concerns.
- Reuse existing services and utilities before creating new abstractions.
- Follow existing http4s route and Cats Effect `IO`/`Resource`/FS2 patterns; keep blocking work off compute pools and use `IO.blocking` where appropriate.
- Use `given`/`using` for contextual parameters where the surrounding code or API calls for them.
- Keep domain models focused on business concepts.
- Avoid leaking framework-specific types into core business logic.

## HTTP and Database Guidance

- Keep http4s routes thin and delegate work to the existing services and database abstractions.
- Follow existing Circe codecs and response patterns when handling JSON.
- Use Skunk's parameterized SQL interpolation for PostgreSQL queries; never concatenate external values into SQL.
- Preserve the behavior of both PostgreSQL and legacy MongoDB implementations when changing shared database interfaces.

## Security

- Never log PII, secrets, credentials, tokens, or session identifiers.
- Validate and sanitise external input.
- Use parameterised queries and existing data-access abstractions to prevent injection vulnerabilities.
- Follow the principle of least privilege when interacting with external systems.

## Framework Guidance

- Use http4s for HTTP APIs and follow the Cats Effect and Circe patterns described above; do not introduce Play Framework.

## Migration Guidance

- Do not introduce Scala 2 constructs such as:
  - Symbol literals (`'value`)
  - Deprecated implicit conversion patterns
  - Existential types
  - Procedure syntax

- When modernising code:
  - Replace symbol literals with strings.
  - Prefer `given`/`using` over legacy implicits.
  - Prefer enums where appropriate.
  - Remove deprecated language feature imports unless still required.