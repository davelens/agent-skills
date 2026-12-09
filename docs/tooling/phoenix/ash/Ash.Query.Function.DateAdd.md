# `Ash.Query.Function.DateAdd`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/query/function/date_add.ex#L5)

Adds the given interval or Duration to a date

For example:
   activates_at < date_add(today(), 7, :day)
   activates_at < date_add(today(), Duration.new!(day: 7))

When every argument is known (no references, no `today()`), the result is computed
before the expression reaches the data layer, so it is sent as a plain value.

Documentation + available intervals inspired by the corresponding ecto interval implementation

# `args`

# `has_partial_evaluate?`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
