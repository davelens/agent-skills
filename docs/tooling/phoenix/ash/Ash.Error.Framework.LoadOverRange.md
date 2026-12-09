# `Ash.Error.Framework.LoadOverRange`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/framework/load_over_range.ex#L5)

Used when a write over a range is asked to load calculations, aggregates or relationships

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Framework.LoadOverRange{
  __exception__: term(),
  as_of: term(),
  bread_crumbs: term(),
  class: term(),
  load: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Framework.LoadOverRange` without raising it.

## Keys

- :resource
- :as_of
- :load

---

*Consult [api-reference.md](api-reference.md) for complete listing*
