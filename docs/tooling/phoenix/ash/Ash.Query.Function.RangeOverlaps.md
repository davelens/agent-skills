# `Ash.Query.Function.RangeOverlaps`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/query/function/range_overlaps.ex#L5)

Returns true if two ranges overlap (share at least one point).

Maps to the Postgres range overlap operator `&&`, and answers in an expression what
`Ash.Range.intersects?/2` answers at runtime. Used, among other things, to relate
two temporal resources (`range_overlaps(parent(valid_at), valid_at)`).

   range_overlaps(range1, range2)

# `args`

# `has_partial_evaluate?`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
