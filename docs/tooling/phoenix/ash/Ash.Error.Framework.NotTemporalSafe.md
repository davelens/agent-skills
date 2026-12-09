# `Ash.Error.Framework.NotTemporalSafe`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/framework/not_temporal_safe.ex#L5)

Used when a change, validation or preparation that has not declared itself temporal
safe is run as part of an action on a temporal resource.

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Framework.NotTemporalSafe{
  __exception__: term(),
  action: term(),
  bread_crumbs: term(),
  class: term(),
  module: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  type: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Framework.NotTemporalSafe` without raising it.

## Keys

- :resource
- :action
- :module
- :type

---

*Consult [api-reference.md](api-reference.md) for complete listing*
