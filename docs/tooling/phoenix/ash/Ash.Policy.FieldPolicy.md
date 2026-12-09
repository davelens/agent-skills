# `Ash.Policy.FieldPolicy`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/policy/field_policy.ex#L5)

Represents a field policy in an Ash.Resource

# `t`

```elixir
@type t() :: %Ash.Policy.FieldPolicy{
  __identifier__: term(),
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  access_type: term(),
  bypass?: term(),
  condition: term(),
  description: term(),
  fields: term(),
  policies: term()
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
