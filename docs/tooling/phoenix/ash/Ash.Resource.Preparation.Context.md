# `Ash.Resource.Preparation.Context`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/preparation/preparation.ex#L123)

The context for a preparation.

# `t`

```elixir
@type t() :: %Ash.Resource.Preparation.Context{
  actor: Ash.Resource.Record.t() | nil,
  authorize?: boolean() | nil,
  source_context: map(),
  tenant: term(),
  tracer: Ash.Tracer.t() | [Ash.Tracer.t()] | nil
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
