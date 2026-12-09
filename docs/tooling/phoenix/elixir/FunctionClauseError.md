# `FunctionClauseError`
[🔗](https://github.com/elixir-lang/elixir/blob/v1.20.5/lib/elixir/lib/exception.ex#L1927)

An exception raised when a function call doesn't match any defined clause.

For example:

    iex> List.duplicate(:ok, -3)
    ** (FunctionClauseError) no function clause matching in List.duplicate/2

The following fields of this exception are public and can be accessed freely:

  * `:module` (`t:module/0`) - the module name
  * `:function` (`t:atom/0`) - the function name
  * `:arity` (`t:non_neg_integer/0`) - the arity of the function

---

*Consult [api-reference.md](api-reference.md) for complete listing*
