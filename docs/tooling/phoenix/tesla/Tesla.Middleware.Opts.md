# `Tesla.Middleware.Opts`
[🔗](https://github.com/elixir-tesla/tesla/blob/v1.23.0/lib/tesla/middleware/opts.ex#L1)

Set default opts for all requests.

## Examples

```elixir
defmodule MyClient do
  def client do
    Tesla.client([
      {Tesla.Middleware.Opts, [some: "option"]}
    ])
  end
end
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
