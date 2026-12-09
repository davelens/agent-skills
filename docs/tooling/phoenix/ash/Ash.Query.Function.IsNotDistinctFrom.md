# `Ash.Query.Function.IsNotDistinctFrom`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/query/function/is_not_distinct_from.ex#L5)

is_not_distinct_from(left, right)

SQL's IS NOT DISTINCT FROM operator (NULL-safe equality).
Unlike `==`, this operator treats NULL as equal to NULL.

When both sides cannot return NULL, this simplifies to `==` for better performance.

# `args`

# `has_partial_evaluate?`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
