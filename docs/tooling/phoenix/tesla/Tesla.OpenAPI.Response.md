# `Tesla.OpenAPI.Response`
[🔗](https://github.com/elixir-tesla/tesla/blob/v1.23.0/lib/tesla/open_api/response.ex#L1)

Macro for defining generated-client response wrappers.

Generated clients own their response module and can use this macro to get a
small wrapper around `t:Tesla.Env.t/0`:

    defmodule MyApi.Response do
      use Tesla.OpenAPI.Response
    end

---

*Consult [api-reference.md](api-reference.md) for complete listing*
