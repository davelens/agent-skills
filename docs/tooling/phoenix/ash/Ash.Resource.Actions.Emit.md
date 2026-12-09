# `Ash.Resource.Actions.Emit`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/actions/emit.ex#L5)

Represents an `emit` declaration on an action.

# `t`

```elixir
@type t() :: %Ash.Resource.Actions.Emit{
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  description: String.t() | nil,
  dynamic?: boolean(),
  fields: [{atom(), atom()}],
  phase: Ash.Signals.Signal.phase(),
  signal: atom(),
  signal_module: Ash.Signals.t(),
  values: Keyword.t(),
  where: [Ash.Resource.Validation.ref()]
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
