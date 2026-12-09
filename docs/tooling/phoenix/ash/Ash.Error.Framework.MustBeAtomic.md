# `Ash.Error.Framework.MustBeAtomic`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/framework/must_be_atomic.ex#L5)

Used when an action that must be atomic cannot be done atomically

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Framework.MustBeAtomic{
  __exception__: term(),
  action: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  reason: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Framework.MustBeAtomic` without raising it.

## Keys

- :resource
- :action
- :reason

---

*Consult [api-reference.md](api-reference.md) for complete listing*
