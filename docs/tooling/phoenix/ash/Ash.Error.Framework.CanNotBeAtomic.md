# `Ash.Error.Framework.CanNotBeAtomic`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/framework/can_not_be_atomic.ex#L5)

Used when a change that is only atomic cannot be done atomically

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Framework.CanNotBeAtomic{
  __exception__: term(),
  bread_crumbs: term(),
  change: term(),
  class: term(),
  path: term(),
  reason: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Framework.CanNotBeAtomic` without raising it.

## Keys

- :resource
- :change
- :reason

---

*Consult [api-reference.md](api-reference.md) for complete listing*
