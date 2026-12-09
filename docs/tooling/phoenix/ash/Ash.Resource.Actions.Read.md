# `Ash.Resource.Actions.Read`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/actions/read.ex#L5)

Represents a read action on a resource.

# `t`

```elixir
@type t() :: %Ash.Resource.Actions.Read{
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  arguments: [Ash.Resource.Actions.Argument.t()],
  description: String.t() | nil,
  filter: any(),
  filters: [any()],
  get?: nil | boolean(),
  get_by: nil | atom() | [atom()],
  manual: atom() | {atom(), Keyword.t()} | nil,
  metadata: [Ash.Resource.Actions.Metadata.t()],
  modify_query: nil | mfa(),
  multitenancy: atom(),
  name: atom(),
  pagination: any(),
  preparations: [Ash.Resource.Preparation.ref() | Ash.Resource.Validation.ref()],
  primary?: boolean(),
  public?: boolean(),
  skip_global_validations?: boolean(),
  skip_unknown_inputs: [atom() | String.t()],
  timeout: pos_integer() | nil,
  touches_resources: [atom()],
  transaction?: boolean(),
  type: :read
}
```

# `pagination_schema`

# `transform`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
