---
url: https://absinthe.hexdocs.pm/Absinthe.Subscription.PipelineSerializer.html
title: Absinthe.Subscription.PipelineSerializer — absinthe v1.14.1
words: 147
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Subscription.PipelineSerializer (absinthe v1.14.1)

View Source

Serializer responsible for packing and unpacking pipeline stored in the Elixir registry.

The purpose of this logic is saving memory by deduplicating repeating options - (ETS backed registry stores them flat in the memory).

[](#summary)Summary

Types

options\label()

options\map()

packed\phase\config()

packed\pipeline()

Functions

pack(pipeline)

unpack(pipeline)

[](#types)Types

[](#t:options_label/0)

options\_label()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/pipeline_serializer.ex#L13)

```
@type options_label() :: {:pack, non_neg_integer()}
```

[](#t:options_map/0)

options\_map()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/pipeline_serializer.ex#L17)

```
@type options_map() :: %{required(non_neg_integer()) => Keyword.t()}
```

[](#t:packedphaseconfig/0)

packed\phase\config()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/pipeline_serializer.ex#L15)

```
@type packed_phase_config() ::
  Absinthe.Phase.t() | {Absinthe.Phase.t(), options_label()}
```

[](#t:packed_pipeline/0)

packed\_pipeline()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/pipeline_serializer.ex#L19)

```
@type packed_pipeline() :: {:packed, [packed_phase_config()], options_map()}
```

[](#functions)Functions

[](#pack/1)

pack(pipeline)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/pipeline_serializer.ex#L22)

```
@spec pack(Absinthe.Pipeline.t() | {module(), atom(), list()}) :: packed_pipeline()
```

[](#unpack/1)

unpack(pipeline)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/pipeline_serializer.ex#L39)

```
@spec unpack(Absinthe.Pipeline.t() | packed_pipeline()) :: Absinthe.Pipeline.t()
```

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
