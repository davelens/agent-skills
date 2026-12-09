# `Ash.Resource.Relationships.BelongsTo`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/relationships/belongs_to.ex#L5)

Represents a belongs_to relationship on a resource

# `t`

```elixir
@type t() :: %Ash.Resource.Relationships.BelongsTo{
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  allow_forbidden_field?: term(),
  allow_nil?: boolean(),
  attribute_always_select?: boolean(),
  attribute_public?: boolean(),
  attribute_type: term(),
  attribute_writable?: boolean(),
  authorize_read_with: term(),
  cardinality: :one,
  context: term(),
  default_sort: Keyword.t() | nil,
  define_attribute?: boolean(),
  description: String.t(),
  destination: Ash.Resource.t(),
  destination_attribute: atom(),
  domain: term(),
  filter: Ash.Filter.t() | nil,
  filterable?: boolean(),
  filters: [any()],
  name: atom(),
  not_found_message: term(),
  primary_key?: boolean(),
  public?: boolean(),
  read_action: atom(),
  read_action_arguments: map(),
  sort: Keyword.t() | nil,
  sortable?: boolean(),
  source: Ash.Resource.t(),
  source_attribute: atom() | nil,
  temporal_keys: term(),
  type: :belongs_to,
  validate_destination_attribute?: term(),
  violation_message: term(),
  writable?: boolean()
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
