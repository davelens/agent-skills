# `Ash.Resource.SignalSource`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/signal_source.ex#L5)

Represents a `from` declaration in the `signals_in` section of a resource.

# `t`

```elixir
@type t() :: %Ash.Resource.SignalSource{
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  listeners: [Ash.Resource.SignalListener.t()],
  signal_module: Ash.Signals.t()
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
