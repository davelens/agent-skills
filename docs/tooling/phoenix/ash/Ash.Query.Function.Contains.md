# `Ash.Query.Function.Contains`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/query/function/contains.ex#L5)

Returns true if the first string contains the second.

Case insensitive strings are accounted for on either side.

   contains("foo", "fo")
   true

   contains(%Ash.CiString{:string "foo"}, "FoO")
   true

   contains("foo", %Ash.CiString{:string "FOO"})
   true

# `args`

# `has_partial_evaluate?`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
