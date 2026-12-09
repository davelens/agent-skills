# `Ash.Resource.Verifiers.ValidateAttributeArgumentValidations`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/verifiers/validate_attribute_argument_validations.ex#L5)

Ensures builtin validations like `attribute_equals` and `argument_equals`
refer to an actual attribute or argument.

When the name exists as the other kind of input, the error suggests the
matching builtin (for example `argument_equals` instead of `attribute_equals`).

---

*Consult [api-reference.md](api-reference.md) for complete listing*
