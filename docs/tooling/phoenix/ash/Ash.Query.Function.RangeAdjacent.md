# `Ash.Query.Function.RangeAdjacent`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/query/function/range_adjacent.ex#L5)

Returns true if two ranges are adjacent, meeting with no gap and no shared point.

The seam counts only when exactly one side includes it. Symmetric, and an empty
range is adjacent to nothing.

   range_adjacent(range1, range2)

# `args`

# `has_partial_evaluate?`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
