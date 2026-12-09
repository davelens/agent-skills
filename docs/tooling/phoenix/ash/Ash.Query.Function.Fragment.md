# `Ash.Query.Function.Fragment`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/query/function/fragment.ex#L5)

Embeds a raw data layer expression (e.g. SQL) in an Ash expression.

The first argument can be:

* A string, with `?` placeholders that are filled by the remaining arguments in order.
  Use `\?` for a literal question mark.
* A function, which is applied to the remaining arguments.
* An MFA (`{module, function, args}`), which is called with `args` followed by the remaining arguments.

For example:
   fragment("lower(?)", name)

# `args`

# `casted_new`

# `has_partial_evaluate?`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
