# `Ash.Resource.Actions.Read.Pagination`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/actions/read.ex#L167)

Represents the pagination configuration of a read action

# `t`

```elixir
@type t() :: %Ash.Resource.Actions.Read.Pagination{
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  countable: term(),
  default_limit: term(),
  keyset?: term(),
  max_page_size: term(),
  offset?: term(),
  paginate_by_default?: term(),
  required?: term(),
  stable_sort: term(),
  via_data_layer?: term()
}
```

# `transform`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
