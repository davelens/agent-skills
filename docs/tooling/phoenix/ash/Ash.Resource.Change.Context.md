# `Ash.Resource.Change.Context`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/change/change.ex#L295)

The context for a change.

This is passed into various callbacks for `Ash.Resource.Change`.

# `t`

```elixir
@type t() :: %Ash.Resource.Change.Context{
  actor: Ash.Resource.Record.t() | nil,
  authorize?: boolean() | nil,
  bulk?: boolean(),
  source_context: map(),
  tenant: term(),
  tracer: Ash.Tracer.t() | [Ash.Tracer.t()] | nil
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
