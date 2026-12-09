# `Ash.Resource.Relationships.HasOne`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/relationships/has_one.ex#L5)

Represents a has_one relationship on a resource

# `t`

```elixir
@type t() :: %Ash.Resource.Relationships.HasOne{
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  allow_forbidden_field?: term(),
  allow_nil?: term(),
  allow_orphans?: boolean(),
  authorize_read_with: term(),
  cardinality: :one,
  context: term(),
  could_be_related_at_creation?: term(),
  default_sort: Keyword.t() | nil,
  description: String.t(),
  destination: Ash.Resource.t(),
  destination_attribute: atom(),
  domain: term(),
  filter: Ash.Filter.t() | nil,
  filterable?: boolean(),
  filters: [any()],
  from_many?: boolean(),
  manual: atom() | {atom(), Keyword.t()} | nil,
  name: atom(),
  no_attributes?: boolean(),
  not_found_message: term(),
  offset: non_neg_integer() | nil,
  public?: boolean(),
  read_action: atom(),
  read_action_arguments: map(),
  sort: Keyword.t() | nil,
  sortable?: boolean(),
  source: Ash.Resource.t(),
  source_attribute: atom(),
  temporal_keys: term(),
  through: [atom()] | nil,
  type: :has_one,
  validate_destination_attribute?: term(),
  violation_message: term(),
  writable?: boolean()
}
```

# `transform`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
