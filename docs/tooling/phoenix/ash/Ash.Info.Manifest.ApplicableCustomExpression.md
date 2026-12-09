# `Ash.Info.Manifest.ApplicableCustomExpression`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/info/manifest/applicable_custom_expression.ex#L5)

A custom expression resolved as applicable to a specific field, paired with
the resolved right-hand-side type.

See `Ash.Info.Manifest.ApplicableOperator` for the shape of `rhs`.

# `t`

```elixir
@type t() :: %Ash.Info.Manifest.ApplicableCustomExpression{
  custom: map(),
  name: atom(),
  rhs: Ash.Info.Manifest.ApplicableOperator.rhs()
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
