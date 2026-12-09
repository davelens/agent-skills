# `Ash.Resource.Transformers.ResolveEmits`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/transformers/resolve_emits.ex#L5)

Resolves `emit` on actions: each one is replaced in place by the change (or, in generic actions,
the preparation) that emits the signal, unless it is `dynamic?`, and every one is kept in the
action's `emits`.

# `after?`

# `after_compile?`

# `before?`

# `transform`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
