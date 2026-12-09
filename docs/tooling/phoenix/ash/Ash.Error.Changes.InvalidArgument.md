# `Ash.Error.Changes.InvalidArgument`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/changes/invalid_argument.ex#L5)

Used when an invalid value is provided for an action argument

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Changes.InvalidArgument{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  field: term(),
  message: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  value: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Changes.InvalidArgument` without raising it.

## Keys

- :field
- :message
- :value

---

*Consult [api-reference.md](api-reference.md) for complete listing*
