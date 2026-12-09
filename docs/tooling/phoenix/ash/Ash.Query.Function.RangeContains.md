# `Ash.Query.Function.RangeContains`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/query/function/range_contains.ex#L5)

Returns true if a range holds a value, which may be a point or another range.

An unbounded end holds everything beyond it, and an empty range holds no point. A
bound holds its own value only when it is inclusive.

   range_contains(range, value)

# `args`

# `has_partial_evaluate?`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
