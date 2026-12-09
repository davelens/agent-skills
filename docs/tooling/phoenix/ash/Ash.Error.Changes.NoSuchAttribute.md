# `Ash.Error.Changes.NoSuchAttribute`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/changes/no_such_attribute.ex#L5)

Used when a change is provided for an attribute that does not exist

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Changes.NoSuchAttribute{
  __exception__: term(),
  attribute: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Changes.NoSuchAttribute` without raising it.

## Keys

- :resource
- :attribute

---

*Consult [api-reference.md](api-reference.md) for complete listing*
