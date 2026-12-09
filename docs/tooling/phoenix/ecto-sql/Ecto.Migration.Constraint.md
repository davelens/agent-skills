# `Ecto.Migration.Constraint`
[🔗](https://github.com/elixir-ecto/ecto_sql/blob/v3.15.0/lib/ecto/migration.ex#L594)

Used internally by adapters.

To define a constraint in a migration, see `Ecto.Migration.constraint/3`.

# `t`

```elixir
@type t() :: %Ecto.Migration.Constraint{
  check: String.t() | nil,
  comment: String.t() | nil,
  exclude: String.t() | nil,
  name: atom(),
  prefix: String.t() | nil,
  table: String.t(),
  validate: boolean()
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
