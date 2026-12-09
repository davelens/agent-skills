---
url: https://absinthe.hexdocs.pm/Absinthe.Middleware.Batch.html
title: Absinthe.Middleware.Batch — absinthe v1.14.1
words: 566
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Middleware.Batch (absinthe v1.14.1)

View Source

Batch the resolution of multiple fields.

[](#module-motivation)Motivation

Consider the following graphql query:

```
{
  posts {
    author {
      name
    }
  }
}
```

posts returns a list of post objects, which has an associated author field. If the author field makes a call to the database we have the classic N + 1 problem. What we want is a way to load all authors for all posts in one database request.

This plugin provides this, without any eager loading at the parent level. That is, the code for the posts field does not need to do anything to facilitate the efficient loading of its children.

[](#module-example-usage)Example Usage

The API for this plugin is a little on the verbose side because it is not specific to any particular batching mechanism. That is, this API is just as useful for an Ecto based DB as it is for talking to S3 or the File System. Thus we anticipate people (including ourselves) will be creating additional functions more tailored to each of those specific use cases.

Here is an example using the Absinthe.Resolution.Helpers.batch/3 helper.

```
object :post do
  field :name, :string
  field :author, :user do
    resolve fn post, _, _ ->
      batch({__MODULE__, :users_by_id}, post.author_id, fn batch_results ->
        {:ok, Map.get(batch_results, post.author_id)}
      end)
    end
  end
end

def users_by_id(_, user_ids) do
  users = Repo.all from u in User, where: u.id in ^user_ids
  Map.new(users, fn user -> {user.id, user} end)
end
```

Let's look at this piece by piece:

- {MODULE, :usersbyid}: is the batching function which will be used. It must be a 2 arity function. For details see the batch_fun typedoc.
- post.author_id: This is the information to be aggregated. The aggregated values are the second argument to the batching function.
- fn batch_results: This function takes the results from the batching function. it should return one of the resolution function values.

[](#summary)Summary

Types

batch\fun()

The function to be called with the aggregate batch information.

post\batch\fun()

Functions

after\resolution(exec)

Callback implementation for Absinthe.Plugin.afterresolution/1.

async(fun)

See OpentelemetryProcessPropagator.Task.async/1.

before\resolution(exec)

Callback implementation for Absinthe.Plugin.beforeresolution/1.

call(res, arg)

Callback implementation for Absinthe.Middleware.call/2.

pipeline(pipeline, exec)

Callback implementation for Absinthe.Plugin.pipeline/2.

[](#types)Types

[](#t:batch_fun/0)

batch\_fun()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/batch.ex#L85)

```
@type batch_fun() :: {module(), atom()} | {module(), atom(), term()}
```

The function to be called with the aggregate batch information.

It comes in both a 2 tuple and 3 tuple form. The first two elements are the module and function name. The third element is an arbitrary parameter that is passed as the first argument to the batch function.

For example, one could parameterize the usersbyid function from the moduledoc to make it more generic. Instead of doing {MODULE, :usersbyid} you could do {MODULE, :by_id, User}. Then the function would be:

```
def by_id(model, ids) do
  model
  |> where([m], m.id in ^ids)
  |> Repo.all()
  |> Map.new(&{&1.id, &1})
end
```

It could also be used to set options unique to the execution of a particular batching function.

[](#t:postbatchfun/0)

post\batch\fun()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/batch.ex#L87)

```
@type post_batch_fun() :: (term() -> Absinthe.Type.Field.result())
```

[](#functions)Functions

[](#after_resolution/1)

after\_resolution(exec)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/batch.ex#L127)

Callback implementation for Absinthe.Plugin.afterresolution/1.

[](#async/1)

async(fun)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/batch.ex#L262)

```
@spec async((-> any())) :: Task.t()
```

See OpentelemetryProcessPropagator.Task.async/1.

[](#before_resolution/1)

before\_resolution(exec)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/batch.ex#L89)

Callback implementation for Absinthe.Plugin.beforeresolution/1.

[](#call/2)

call(res, arg)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/batch.ex#L99)

Callback implementation for Absinthe.Middleware.call/2.

[](#pipeline/2)

pipeline(pipeline, exec)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/batch.ex#L249)

Callback implementation for Absinthe.Plugin.pipeline/2.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
