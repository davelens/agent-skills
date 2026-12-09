# `Ash.Error.Query.InvalidCalculationArgument`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/invalid_calculation_argument.ex#L5)

Used when an invalid value is provided for a calculation argument

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.InvalidCalculationArgument{
  __exception__: term(),
  bread_crumbs: term(),
  calculation: term(),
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

Create an `Elixir.Ash.Error.Query.InvalidCalculationArgument` without raising it.

## Keys

- :calculation
- :field
- :message
- :value

---

*Consult [api-reference.md](api-reference.md) for complete listing*
