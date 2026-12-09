# `Ash.Resource.Actions.Implementation.Context`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/actions/action/implementation.ex#L44)

The context passed into generic action functions

# `t`

```elixir
@type t() :: %Ash.Resource.Actions.Implementation.Context{
  actor: term(),
  as_of: DateTime.t() | :now | nil,
  authorize?: boolean(),
  domain: module(),
  source_context: map(),
  tenant: term(),
  tracer: atom() | [atom()] | nil
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
