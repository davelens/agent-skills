# `Ash.Error.Framework.NotAtomicOverRange`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/framework/not_atomic_over_range.ex#L5)

Used when a bulk write over a range cannot be performed atomically

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Framework.NotAtomicOverRange{
  __exception__: term(),
  action: term(),
  as_of: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Framework.NotAtomicOverRange` without raising it.

## Keys

- :resource
- :action
- :as_of

---

*Consult [api-reference.md](api-reference.md) for complete listing*
