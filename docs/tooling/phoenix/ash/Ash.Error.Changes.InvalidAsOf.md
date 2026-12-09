# `Ash.Error.Changes.InvalidAsOf`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/changes/invalid_as_of.ex#L5)

Used when a write is given an `as_of` that does not make a valid period

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Changes.InvalidAsOf{
  __exception__: term(),
  as_of: term(),
  bread_crumbs: term(),
  class: term(),
  message: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Changes.InvalidAsOf` without raising it.

## Keys

- :resource
- :as_of
- :message

---

*Consult [api-reference.md](api-reference.md) for complete listing*
