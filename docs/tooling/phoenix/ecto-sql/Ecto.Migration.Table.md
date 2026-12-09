# `Ecto.Migration.Table`
[🔗](https://github.com/elixir-ecto/ecto_sql/blob/v3.15.0/lib/ecto/migration.ex#L532)

Used internally by adapters.

To define a table in a migration, see `Ecto.Migration.table/2`.

# `t`

```elixir
@type t() :: %Ecto.Migration.Table{
  comment: String.t() | nil,
  engine: atom(),
  modifiers: String.t() | nil,
  name: String.t(),
  options: String.t(),
  prefix: String.t() | nil,
  primary_key: boolean() | keyword()
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
