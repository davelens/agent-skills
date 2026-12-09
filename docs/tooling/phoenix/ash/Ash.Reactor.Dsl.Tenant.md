# `Ash.Reactor.Dsl.Tenant`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/reactor/dsl/tenant.ex#L5)

Specify the tenant used to execute an action.

# `t`

```elixir
@type t() :: %Ash.Reactor.Dsl.Tenant{
  __identifier__: any(),
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  source: Reactor.Template.t(),
  transform: nil | (any() -&gt; any()) | {module(), keyword()} | mfa()
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
