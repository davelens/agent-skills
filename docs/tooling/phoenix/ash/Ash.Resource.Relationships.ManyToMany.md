# `Ash.Resource.Relationships.ManyToMany`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/relationships/many_to_many.ex#L5)

Represents a many_to_many relationship on a resource

# `t`

```elixir
@type t() :: %Ash.Resource.Relationships.ManyToMany{
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  allow_forbidden_field?: term(),
  authorize_read_with: term(),
  cardinality: :many,
  context: term(),
  could_be_related_at_creation?: term(),
  default_sort: Keyword.t() | nil,
  description: String.t(),
  destination: Ash.Resource.t(),
  destination_attribute: atom(),
  destination_attribute_on_join_resource: atom(),
  domain: term(),
  filter: Ash.Filter.t() | nil,
  filterable?: boolean(),
  filters: [any()],
  has_many: boolean(),
  join_relationship: atom(),
  name: atom(),
  not_found_message: term(),
  public?: boolean(),
  read_action: atom(),
  read_action_arguments: map(),
  sort: Keyword.t() | nil,
  sortable?: boolean(),
  source: Ash.Resource.t(),
  source_attribute: atom(),
  source_attribute_on_join_resource: atom(),
  through: Ash.Resource.t(),
  type: :many_to_many,
  validate_destination_attribute?: term(),
  violation_message: term()
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
