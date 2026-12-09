# `Ash.Resource.Calculation.Builtins`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/calculation/builtins.ex#L5)

Built in calculations that are automatically imported in the calculations section

# `concat`

```elixir
@spec concat(keys :: [atom()], separator :: String.t()) ::
  Ash.Resource.Calculation.ref()
```

An example concatenation calculation, that accepts the delimiter as an argument

## Examples

    calculate :full_name, :string, concat([:first_name, :last_name], " ")

---

*Consult [api-reference.md](api-reference.md) for complete listing*
