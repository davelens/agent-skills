# `Ash.Resource.Transformers.SetActionTransactions`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/transformers/set_action_transactions.ex#L5)

Disables transactions on mutation actions when the data layer cannot transact.

Create, update and destroy actions default to `transaction? true`, which the
runtime then ignores for a data layer that does not support transactions. This
makes the action say what will actually happen.

# `after?`

# `after_compile?`

# `before?`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
