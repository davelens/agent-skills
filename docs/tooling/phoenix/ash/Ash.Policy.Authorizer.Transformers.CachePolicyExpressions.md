# `Ash.Policy.Authorizer.Transformers.CachePolicyExpressions`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/policy/authorizer/transformers/cache_policy_expressions.ex#L5)

Builds and simplifies the policy expressions at compile time.

Persists, for the resource's policies, the simplified boolean expression as a
whole and one specialized for each action (with the action, action type and
private action checks already resolved), as well as one expression per
distinct set of field policies. At runtime the authorizer starts from these
instead of rebuilding and simplifying the same expression for every request.

The resource's expressions are persisted as the open fold
`{one_condition_matches, all_policies_match}`. For a domain, a template of
its policies over that fold is persisted instead, and composed with the
resource's at runtime (the domain's policies come before the resource's).

This is a persister, so it runs once every transformer (actions, policies,
field policies) has finished.

# `after?`

# `after_compile?`

# `before?`

# `transform`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
