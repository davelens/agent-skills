---
url: https://absinthe.hexdocs.pm/Absinthe.Resolution.html
title: Absinthe.Resolution — absinthe v1.14.1
words: 751
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Resolution (absinthe v1.14.1)

View Source

Information about the current resolution. It is created by adding field specific information to the more general %Absinthe.Blueprint.Execution{} struct.

In many ways like the %Conn{} from Plug, the %Absinthe.Resolution{} is the piece of information that passed along from middleware to middleware as part of resolution.

[](#module-contents)Contents

- :adapter - The adapter used for any name conversions.
- :definition - The Blueprint definition for this field.
- :context - The context passed to Absinthe.run.
- :root_value - The root value passed to Absinthe.run, if any.
- :parent_type - The parent type for the field.
- :private - Operates similarly to the :private key on a %Plug.Conn{} and is a place for libraries (and similar) to store their information.
- :schema - The current schema.
- :source - The resolved parent object; source of this field.

When a %Resolution{} is accessed via middleware, you may want to update the context (e.g. to cache a dataloader instance or the result of an ecto query). Updating the context can be done simply by using the map updating syntax (or Map.put/3):

```
%{resolution | context: new_context}
# OR
Map.put(resolution, :context, new_context)
```

To access the schema type for this field, see the definition.schema_node.

[](#summary)Summary

Types

arguments()

The arguments that are passed from the schema. (e.g. id of the record to be fetched)

field\state()

source()

t()

Functions

call(res, resolution\_function)

call(function, args, info)

call(resolution\function, parent, args, field\info)

TODO: Deprecate

path(map)

Get the current path.

path\string(resolution)

project(info)

Get the child fields under the current field.

project(info, type)

Get the child fields under the current field.

put\result(res, result)

Handy function for applying user function result tuples to a resolution struct

resolver\spec(fun)

result\error(value, field, source, guess)

[](#types)Types

[](#t:arguments/0)

arguments()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L39)

```
@type arguments() :: %{optional(atom()) => any()}
```

The arguments that are passed from the schema. (e.g. id of the record to be fetched)

[](#t:field_state/0)

field\_state()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L87)

```
@type field_state() :: :unresolved | :resolved | :suspended
```

[](#t:source/0)

source()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L40)

```
@type source() :: any()
```

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L42)

```
@type t() :: %Absinthe.Resolution{
  acc: %{required(any()) => any()},
  adapter: Absinthe.Adapter.t(),
  arguments: arguments(),
  context: map(),
  definition: Absinthe.Blueprint.node_t(),
  errors: [term()],
  extensions: %{required(any()) => any()},
  fields_cache: term(),
  fragments: [Absinthe.Blueprint.Document.Fragment.Named.t()],
  middleware: term(),
  parent_type: Absinthe.Type.t(),
  path: term(),
  pending: term(),
  private: term(),
  root_value: any(),
  schema: Absinthe.Schema.t(),
  source: source(),
  state: field_state(),
  value: term()
}
```

[](#functions)Functions

[](#call/2)

call(res, resolution\_function)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L205)

[](#call/3)

call(function, args, info)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L332)

[](#call/4)

call(resolution\function, parent, args, field\info)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L311)

TODO: Deprecate

[](#path/1)

path(map)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L134)

Get the current path.

Each Absinthe.Resolution struct holds the current result path as a list of blueprint nodes and indices. Usually however you don't need the full AST list and instead just want the path that will eventually end up in the result.

For that, use this function.

[](#path/1-examples)Examples

Given some query:

```
{users { email }}
```

If you called this function inside a resolver on the users email field it returns a value like:

```
resolve fn _, _, resolution ->
  Absinthe.Resolution.path(resolution) #=> ["users", 5, "email"]
end
```

In this case 5 is the 0 based index in the list of users the field is currently at.

[](#path_string/1)

path\_string(resolution)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L241)

[](#project/1)

project(info)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L94)

Get the child fields under the current field.

See project/2 for details.

[](#project/2)

project(info, type)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L183)

Get the child fields under the current field.

[](#project/2-example)Example

Given a document like:

```
{ user { id name }}
```

```
field :user, :user do
  resolve fn _, info ->
    child_fields = Absinthe.Resolution.project(info) |> Enum.map(&(&1.name))
    # ...
  end
end
```

child_fields will be ["id", "name"].

It correctly handles fragments, so for example if you had the document:

```
{
  user {
    ... on User {
      id
    }
    ... on Named {
      name
    }
  }
}
```

you would still get a nice and simple child_fields that was ["id", "name"].

[](#put_result/2)

put\_result(res, result)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L265)

Handy function for applying user function result tuples to a resolution struct

User facing functions generally return one of several tuples like {:ok, val} or {:error, reason}. This function handles applying those various tuples to the resolution struct.

The resolution state is updated depending on the tuple returned. :ok and :error tuples set the state to :resolved, whereas middleware tuples set it to :unresolved.

This is useful for middleware that wants to handle user facing functions, but does not want to duplicate this logic.

[](#resolver_spec/1)

resolver\_spec(fun)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L83)

[](#result_error/4)

result\_error(value, field, source, guess)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/resolution.ex#L394)

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
