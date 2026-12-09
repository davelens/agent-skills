# `Ash.Error.Invalid.ResourceNotAllowed`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid/resource_not_allowed.ex#L5)

Used when a resource or alias is provided that cannot be used with the given domain

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid.ResourceNotAllowed{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  domain: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid.ResourceNotAllowed` without raising it.

## Keys

- :resource
- :domain

---

*Consult [api-reference.md](api-reference.md) for complete listing*
