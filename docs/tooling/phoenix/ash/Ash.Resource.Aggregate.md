# `Ash.Resource.Aggregate`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/aggregate/aggregate.ex#L5)

Represents a named aggregate on the resource that can be loaded

# `t`

```elixir
@type t() :: %Ash.Resource.Aggregate{
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  authorize?: boolean(),
  constraints: term(),
  default: term(),
  description: String.t() | nil,
  field: atom(),
  filter: Keyword.t(),
  filterable?: boolean(),
  implementation: term(),
  include_nil?: term(),
  join_filters: %{required([atom()]) =&gt; term()},
  kind: Ash.Query.Aggregate.kind(),
  multitenancy: nil | :bypass,
  name: atom(),
  public?: boolean(),
  read_action: atom() | nil,
  related?: boolean(),
  relationship_path: [atom()],
  resource: atom() | nil,
  sensitive?: boolean(),
  sort: term(),
  sortable?: boolean(),
  type: term(),
  uniq?: term()
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
