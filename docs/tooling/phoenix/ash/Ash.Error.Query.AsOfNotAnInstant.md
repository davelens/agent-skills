# `Ash.Error.Query.AsOfNotAnInstant`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/as_of_not_an_instant.ex#L5)

Used when a read is asked for an `as_of` that names no instant to read at

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.AsOfNotAnInstant{
  __exception__: term(),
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

Create an `Elixir.Ash.Error.Query.AsOfNotAnInstant` without raising it.

## Keys

- :resource
- :as_of

---

*Consult [api-reference.md](api-reference.md) for complete listing*
