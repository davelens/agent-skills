# `Ash.Query.UpsertConflict`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/query/function/upsert_conflict.ex#L5)

Refers to the *incoming* value of a field during an upsert.

Only valid in expressions evaluated during an upsert, such as an `upsert_condition`.
When an upsert finds a conflicting record, a bare field reference refers to the value
*already in the database*, while `upsert_conflict(:field)` refers to the value that the
current create attempted to set.

For example, to skip the upsert unless the incoming `contents` differ from the stored value:

    upsert_condition expr(contents != upsert_conflict(:contents))

See the [create actions guide](https://hexdocs.pm/ash/create-actions.html#upserts) for more.

# `new`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
