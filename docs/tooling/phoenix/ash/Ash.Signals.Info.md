# `Ash.Signals.Info`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/signals/info.ex#L5)

Introspection for `Ash.Signals` modules.

# `signal`

```elixir
@spec signal(Spark.Dsl.t() | Ash.Signals.t(), atom()) :: Ash.Signals.Signal.t() | nil
```

Returns the signal with the given name, or `nil`.

# `signals`

```elixir
@spec signals(Spark.Dsl.t() | Ash.Signals.t()) :: [Ash.Signals.Signal.t()]
```

Returns all signals declared in the module.

---

*Consult [api-reference.md](api-reference.md) for complete listing*
