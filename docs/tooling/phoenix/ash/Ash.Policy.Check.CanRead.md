# `Ash.Policy.Check.CanRead`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/policy/check/can_read.ex#L5)

This check passes if the actor could read the related record(s) at the given relationship path.

The related resource's read action is authorized for the current actor, and the resulting
authorization filter (combined with the action's own filter) is applied to the related records
using `exists/2`. See `Ash.Policy.Check.Builtins.can_read/2` for more.

# `auto_filter`

# `auto_filter_not`

# `check`

# `eager_evaluate?`

# `expand_description`

# `init`

# `prefer_expanded_description?`

# `reject`

# `requires_original_data?`

# `strict_check`

# `strict_check_context`

# `type`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
