---
url: https://absinthe.hexdocs.pm/Absinthe.Pipeline.html
title: Absinthe.Pipeline — absinthe v1.14.1
words: 849
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Pipeline (absinthe v1.14.1)

View Source

Execute a pipeline of phases.

A pipeline is merely a list of phases. This module contains functions for building, modifying, and executing pipelines of phases.

Pipelines are used to build, validate and manipulate GraphQL documents or schema's.

- See Absinthe.Plug on adjusting the document pipeline for GraphQL over http requests.
- See Absinthe.Phoenix on adjusting the document pipeline for GraphQL over Phoenix channels.
- See Absinthe.Schema on adjusting the schema pipeline for schema manipulation.

[](#summary)Summary

Types

data\t()

error\reason\t()

The reason a pipeline run halted: the reason from the {:error, reason} the halting phase returned (see Absinthe.Phase.resultt/0), passed through unchanged.

phase\config\t()

t()

Functions

before(pipeline, phase)

Return the part of a pipeline before a specific phase.

default\schema\options()

[for\document(schema, options \\\\ \[\])](#fordocument/2)

The default document pipeline

[for\schema(schema, options \\\\ \[\])](#forschema/2)

The default schema pipeline

from(pipeline, phase)

Return the part of a pipeline after (and including) a specific phase.

insert\after(pipeline, phase, additional)

Return the pipeline with the phase/list of phases inserted after the supplied phase.

insert\before(pipeline, phase, additional)

Return the pipeline with the phase/list of phases inserted before the supplied phase.

[options(overrides \\\\ \[\])](#options/1)

reject(pipeline, pattern)

Return the pipeline with the phases matching the regex removed.

replace(pipeline, phase, replacement)

Replace a phase in a pipeline with another, supporting reusing the same options.

run(input, pipeline)

[run\phase(pipeline, input, done \\\\ \[\])](#runphase/3)

upto(pipeline, phase)

Return the part of a pipeline up to and including a specific phase.

without(pipeline, phase)

Return the pipeline with the supplied phase removed.

[](#types)Types

[](#t:data_t/0)

data\_t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L17)

```
@type data_t() :: any()
```

[](#t:errorreasont/0)

error\reason\t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L33)

```
@type error_reason_t() :: any()
```

The reason a pipeline run halted: the reason from the {:error, reason} the halting phase returned (see Absinthe.Phase.resultt/0), passed through unchanged.

Absinthe's own document phases (parsing, validation, complexity) return the Absinthe.Blueprint itself, carrying its validationerrors, when the pipeline is built with jumpphases: false. A run that reaches a phase returning an unrecognised value halts with a message string, and other phases may return any term (for example {:httpmethod, String.t()} from absintheplug).

[](#t:phaseconfigt/0)

phase\config\t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L19)

```
@type phase_config_t() :: Absinthe.Phase.config_t()
```

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L21)

```
@type t() :: [phase_config_t() | [phase_config_t()]]
```

[](#functions)Functions

[](#before/2)

before(pipeline, phase)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L226)

```
@spec before(t(), phase_config_t()) :: t()
```

Return the part of a pipeline before a specific phase.

[](#before/2-examples)Examples

```
iex> Pipeline.before([A, B, C], B)
[A]
```

[](#defaultschemaoptions/0)

default\schema\options()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L139)

[](#for_document/2)

for\_document(schema, options \\\\ \[])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L64)

```
@spec for_document(Absinthe.Schema.t(), Keyword.t()) :: t()
```

The default document pipeline

[](#for_schema/2)

for\_schema(schema, options \\\\ \[])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L161)

```
@spec for_schema(nil | Absinthe.Schema.t(), Keyword.t()) :: t()
```

The default schema pipeline

[](#from/2)

from(pipeline, phase)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L249)

```
@spec from(t(), atom()) :: t()
```

Return the part of a pipeline after (and including) a specific phase.

[](#from/2-examples)Examples

```
iex> Pipeline.from([A, B, C], B)
[B, C]
```

[](#insert_after/3)

insert\_after(pipeline, phase, additional)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L384)

```
@spec insert_after(t(), Absinthe.Phase.t(), phase_config_t() | [phase_config_t()]) ::
  t()
```

Return the pipeline with the phase/list of phases inserted after the supplied phase.

[](#insert_after/3-examples)Examples

Add one phase after another:

```
iex> Pipeline.insert_after([A, C, D], A, B)
[A, B, C, D]
```

Add list of phases after another:

```
iex> Pipeline.insert_after([A, D, E], A, [B, C])
[A, B, C, D, E]
```

[](#insert_before/3)

insert\_before(pipeline, phase, additional)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L361)

```
@spec insert_before(t(), Absinthe.Phase.t(), phase_config_t() | [phase_config_t()]) ::
  t()
```

Return the pipeline with the phase/list of phases inserted before the supplied phase.

[](#insert_before/3-examples)Examples

Add one phase before another:

```
iex> Pipeline.insert_before([A, C, D], C, B)
[A, B, C, D]
```

Add list of phase before another:

```
iex> Pipeline.insert_before([A, D, E], D, [B, C])
[A, B, C, D, E]
```

[](#options/1)

options(overrides \\\\ \[])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L55)

[](#reject/2)

reject(pipeline, pattern)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L398)

```
@spec reject(t(), Regex.t() | (module() -> boolean())) :: t()
```

Return the pipeline with the phases matching the regex removed.

[](#reject/2-examples)Examples

```
iex> Pipeline.reject([A, B, C], ~r/A|B/)
[C]
```

[](#replace/3)

replace(pipeline, phase, replacement)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L286)

```
@spec replace(t(), Absinthe.Phase.t(), phase_config_t()) :: t()
```

Replace a phase in a pipeline with another, supporting reusing the same options.

[](#replace/3-examples)Examples

Replace a simple phase (without options):

```
iex> Pipeline.replace([A, B, C], B, X)
[A, X, C]
```

Replace a phase with options, retaining them:

```
iex> Pipeline.replace([A, {B, [name: "Thing"]}, C], B, X)
[A, {X, [name: "Thing"]}, C]
```

Replace a phase with options, overriding them:

```
iex> Pipeline.replace([A, {B, [name: "Thing"]}, C], B, {X, [name: "Nope"]})
[A, {X, [name: "Nope"]}, C]
```

[](#run/2)

run(input, pipeline)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L38)

```
@spec run(data_t(), t()) ::
  {:ok, data_t(), [Absinthe.Phase.t()]}
  | {:error, error_reason_t(), [Absinthe.Phase.t()]}
```

[](#run_phase/3)

run\_phase(pipeline, input, done \\\\ \[])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L414)

```
@spec run_phase(t(), data_t(), [Absinthe.Phase.t()]) ::
  {:ok, data_t(), [Absinthe.Phase.t()]}
  | {:error, error_reason_t(), [Absinthe.Phase.t()]}
```

[](#upto/2)

upto(pipeline, phase)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L323)

```
@spec upto(t(), phase_config_t()) :: t()
```

Return the part of a pipeline up to and including a specific phase.

[](#upto/2-examples)Examples

```
iex> Pipeline.upto([A, B, C], B)
[A, B]
```

[](#without/2)

without(pipeline, phase)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/pipeline.ex#L338)

```
@spec without(t(), Absinthe.Phase.t()) :: t()
```

Return the pipeline with the supplied phase removed.

[](#without/2-examples)Examples

```
iex> Pipeline.without([A, B, C], B)
[A, C]
```

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
