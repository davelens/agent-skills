# `Tesla.Middleware.DecodeRels`
[🔗](https://github.com/elixir-tesla/tesla/blob/v1.23.0/lib/tesla/middleware/decode_rels.ex#L1)

Decode `Link` Hypermedia HTTP header into `opts[:rels]` field in response.

## Examples

```elixir
defmodule MyClient do
  def client do
    Tesla.client([Tesla.Middleware.DecodeRels])
  end
end

client = MyClient.client()

env = Tesla.get(client, "/...")

env.opts[:rels]
# => %{"Next" => "http://...", "Prev" => "..."}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
