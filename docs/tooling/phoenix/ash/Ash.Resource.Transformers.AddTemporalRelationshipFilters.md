# `Ash.Resource.Transformers.AddTemporalRelationshipFilters`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/transformers/add_temporal_relationship_filters.ex#L5)

Temporal compile-time wiring:

* Rejects accepting the period attribute as action input — a temporal write always
  establishes validity from `as_of` onward, so the period is set by the data layer,
  never by the caller.
* Bakes a `range_overlaps(parent(source), destination)` filter into relationships
  that declare `temporal_keys` with both a source and destination period attribute.

The relationship filter is done at transform time (not by checking the destination's
temporality, which would introduce a compile-time dependency) — it reads only the
declared `temporal_keys` option and attribute names. Because the overlap becomes part
of `relationship.filter`, every consumer (in-memory loads and data-layer joins)
applies it automatically. A separate verifier checks `temporal_keys` is correct.

# `after?`

# `after_compile?`

# `before?`

# `transform`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
