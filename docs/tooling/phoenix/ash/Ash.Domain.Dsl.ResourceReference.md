# `Ash.Domain.Dsl.ResourceReference`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/domain/dsl.ex#L83)

A resource reference in a domain

# `t`

```elixir
@type t() :: %Ash.Domain.Dsl.ResourceReference{
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  definitions: [
    Ash.Resource.Interface.t() | Ash.Resource.CalculationInterface.t()
  ],
  namespace: module() | nil,
  resource: module()
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
