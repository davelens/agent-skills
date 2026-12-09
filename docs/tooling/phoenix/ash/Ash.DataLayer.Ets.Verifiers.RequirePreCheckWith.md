# `Ash.DataLayer.Ets.Verifiers.RequirePreCheckWith`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/data_layer/ets/verifiers/require_pre_check_with.ex#L5)

Ensures that every identity of a resource outside a `transaction_group` has a
`pre_check_with` configured, or raises. A resource in a transaction group has its
identities enforced when it writes.

---

*Consult [api-reference.md](api-reference.md) for complete listing*
