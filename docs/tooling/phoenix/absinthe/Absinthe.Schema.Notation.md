---
url: https://absinthe.hexdocs.pm/Absinthe.Schema.Notation.html
title: Absinthe.Schema.Notation — absinthe v1.14.1
words: 3004
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Schema.Notation (absinthe v1.14.1)

View Source

Provides a set of macros to use when creating a schema. Especially useful when moving definitions out into a different module than the schema itself.

[](#module-example)Example

```
defmodule MyAppWeb.Schema.Types do
  use Absinthe.Schema.Notation

  object :item do
    field :id, :id
    field :name, :string
    field :status, :status_enum
  end

  enum :status_enum do
    value :current
    value :discontinued
  end

  # ...

end
```

[](#summary)Summary

Types

import\sdl\option()

Functions

arg(identifier, attrs)

Add an argument.

arg(identifier, type, attrs)

Add an argument.

build\reference(env)

complexity(func\_ast)

Set the complexity of a field

config(config\_fun)

Configure a subscription field.

deprecate(msg \\\\ nil)

Mark a field as deprecated

description(text)

Defines a description

directive(identifier)

directive(identifier, attrs)

directive(identifier, attrs, list)

Defines or applies a directive

enum(identifier, attrs)

Defines an enum type

enum(identifier, attrs, list)

Defines an enum type

expand(func\_ast)

Define the expansion for a directive

extend(arg, list)

extend(arg, attrs, list)

Extend a GraphQL type.

field(identifier, attrs)

Defines a GraphQL field

field(identifier, attrs, attrs)

Defines a GraphQL field

field(identifier, type, attrs, list)

Defines a GraphQL field.

grab\functions(origin, type, identifier, attrs, counter)

handle\arg\attrs(identifier, type, raw\attrs)

handle\enum\value\attrs(identifier, raw\attrs, env)

[import\directives(type\module\ast, opts \\\\ \[\])](#importdirectives/2)

Import directives from another module

[import\fields(source\criteria, opts \\\\ \[\])](#import_fields/2)

Import fields from another object

import\sdl(opts)

Import types defined using the Schema Definition Language (SDL).

[import\sdl(sdl, opts \\\\ \[\])](#importsdl/2)

[import\type\extensions(type\module\ast, opts \\\\ \[\])](#importtypeextensions/2)

Import type\_extensions from another module

[import\types(type\module\ast, opts \\\\ \[\])](#importtypes/2)

Import types from another module

[input\object(identifier, attrs \\\\ \[\], list)](#inputobject/3)

Defines an input object

interface(identifier)

Declare an implemented interface for an object.

[interface(identifier, attrs \\\\ \[\], list)](#interface/3)

Define an interface type.

interfaces(ifaces)

Declare implemented interfaces for an object.

is\type\of(func\ast)

lift\functions(schema, origin)

lift\functions(node, arg, origin)

list\of(type)

Marks a type reference as a list of the given type

meta(keyword\_list)

Defines list of metadata's key/value pair for a custom type.

meta(key, value)

Defines a metadata key/value pair for a custom type.

[middleware(new\_middleware, opts \\\\ \[\])](#middleware/2)

non\null(type)

Marks a type reference as non null

noop(desc)

[object(identifier, attrs \\\\ \[\], block)](#object/3)

Define an object type.

on(ast\_node)

Declare a directive as operating an a AST node type

parse(func\_ast)

Defines a parse function for a scalar type

put\attr(module, thing)

put\desc(module, ref)

put\reference(attrs, env)

record!(env, type, identifier, attrs, block)

record\applied\directive!(env, name, attrs)

record\config!(env, fun\ast)

record\extend!(caller, attrs, type\block, extend\block)

record\middleware!(env, new\middleware, opts)

record\schema!(env, block)

record\trigger!(env, mutations, attrs)

repeatable(bool)

Set whether the directive can be applied multiple times an entity.

resolve(func\_ast)

Defines a resolve function for a field

resolve\type(func\ast)

Define a type resolver for a union or interface.

scalar(identifier, attrs)

Defines a scalar type

scalar(identifier, attrs, list)

Define a scalar type

schema(list)

Declare a schema

serialize(func\_ast)

Defines a serialization function for a scalar type

trigger(mutations, attrs)

Sets triggers for a subscription, and configures which topics to publish to when that subscription is triggered.

types(types)

Defines the types possible under a union type

[union(identifier, attrs \\\\ \[\], list)](#union/3)

Defines a union type

[value(identifier, raw\_attrs \\\\ \[\])](#value/2)

Defines a value possible under an enum type

values(values)

[](#types)Types

[](#t:importsdloption/0)

import\sdl\option()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1496)

```
@type import_sdl_option() :: {:path, String.t() | Macro.t()}
```

[](#functions)Functions

[](#arg/2)

arg(identifier, attrs)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L783)

Add an argument.

See arg/3

[](#arg/3)

arg(identifier, type, attrs)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L770)

Add an argument.

[](#arg/3-placement)Placement

Allowed under: directive field

[](#arg/3-examples)Examples

```
field do
  arg :size, :integer
  arg :name, non_null(:string), description: "The desired name"
  arg :public, :boolean, default_value: true
end
```

[](#build_reference/1)

build\_reference(env)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1931)

[](#complexity/1)

complexity(func\_ast)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L725)

Set the complexity of a field

For a field, the first argument to the function you supply to complexity/1 is the user arguments -- just as a field's resolver can use user arguments to resolve its value, the complexity function that you provide can use the same arguments to calculate the field's complexity.

The second argument passed to your complexity function is the sum of all the complexity scores of all the fields nested below the current field.

An optional third argument is passed an Absinthe.Complexity struct, which includes information like the context passed to Absinthe.run/3.

[](#complexity/1-placement)Placement

Allowed under: field

[](#complexity/1-examples)Examples

```
query do
  field :people, list_of(:person) do
    arg :limit, :integer, default_value: 10
    complexity fn %{limit: limit}, child_complexity ->
      # set complexity based on maximum number of items in the list and
      # complexity of a child.
      limit * child_complexity
    end
  end
end
```

[](#config/1)

config(config\_fun)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L103)

Configure a subscription field.

The first argument to the config function is the field arguments passed in the subscription. The second argument is an Absinthe.Resolution struct, which includes information like the context and other execution data.

[](#config/1-placement)Placement

Allowed under: field

[](#config/1-examples)Examples

```
config fn args, %{context: context} ->
  if authorized?(context) do
    {:ok, topic: args.client_id}
  else
    {:error, "unauthorized"}
  end
end
```

Alternatively can provide a list of topics:

```
config fn _, _ ->
  {:ok, topic: ["topic_one", "topic_two", "topic_three"]}
end
```

Using context_id option to allow de-duplication of updates:

```
config fn _, %{context: context} ->
  if authorized?(context) do
    {:ok, topic: "topic_one", context_id: "authorized"}
  else
    {:ok, topic: "topic_one", context_id: "not-authorized"}
  end
end
```

See Absinthe.Schema.subscription/1 for details

[](#deprecate/1)

deprecate(msg \\\\ nil)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L366)

Mark a field as deprecated

In most cases you can simply pass the deprecate: "message" attribute. However when using the block form of a field it can be nice to also use this macro.

[](#deprecate/1-placement)Placement

Allowed under: field

[](#deprecate/1-examples)Examples

```
field :foo, :string do
  deprecate "Foo will no longer be supported"
end
```

This is how to deprecate other things

```
field :foo, :string do
  arg :bar, :integer, deprecate: "This isn't supported either"
end

enum :colors do
  value :red
  value :blue, deprecate: "This isn't supported"
end
```

[](#description/1)

description(text)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1322)

Defines a description

This macro adds a description to any other macro which takes a block.

Note that you can also specify a description by using @desc above any item that can take a description attribute.

[](#description/1-placement)Placement

Allowed under any block. Not allowed to be top level

[](#directive/1)

directive(identifier)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1067)

[](#directive/2)

directive(identifier, attrs)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1055)

[](#directive/3)

directive(identifier, attrs, list)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1049)

Defines or applies a directive

[](#directive/3-defining-a-directive)Defining a directive

[](#directive/3-placement)Placement

Top level in module or in an extend block.

[](#directive/3-examples)Examples

```
directive :mydirective do
  arg :if, non_null(:boolean), description: "Skipped when true."
  on [:field, :fragment_spread, :inline_fragment]

  expand fn
    %{if: true}, node ->
      Blueprint.put_flag(node, :skip, __MODULE__)
    _, node ->
      node
  end
end
```

[](#directive/3-applying-a-type-system-directive)Applying a type system directive

Directives can be applied in your schema. E.g. by default the @deprecated directive is available to be applied to fields and enum values.

You can define your own type system directives. See Absinthe.Schema.Prototype for more information.

[](#directive/3-placement-1)Placement

Allowed under: arg enum field inputobject interface object scalar schemadeclaration union value

[](#directive/3-examples-1)Examples

When you have a type system directive named :feature it can be applied as follows:

```
object :post do
  directive :feature, name: ":object"

  field :name, :string do
    deprecate "Bye"
  end
end

scalar :sweet_scalar do
  directive :feature, name: ":scalar"
  parse &Function.identity/1
  serialize &Function.identity/1
end
```

[](#enum/2)

enum(identifier, attrs)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1268)

Defines an enum type

See enum/3

[](#enum/3)

enum(identifier, attrs, list)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1255)

Defines an enum type

[](#enum/3-placement)Placement

Top level in module or in an extend block.

[](#enum/3-examples)Examples

Handling RED, GREEN, BLUE values from the query document:

```
enum :color do
  value :red
  value :green
  value :blue
end
```

A given query document might look like:

```
{
  foo(color: RED)
}
```

Internally you would get an argument in elixir that looks like:

```
%{color: :red}
```

If your return value is an enum, it will get serialized out as:

```
{"color": "RED"}
```

You can provide custom value mappings. Here we use r, g, b values:

```
enum :color do
  value :red, as: "r"
  value :green, as: "g"
  value :blue, as: "b"
end
```

[](#expand/1)

expand(func\_ast)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1097)

Define the expansion for a directive

[](#expand/1-placement)Placement

Allowed under: directive

[](#extend/2)

extend(arg, list)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L293)

[](#extend/3)

extend(arg, attrs, list)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L282)

Extend a GraphQL type.

Extend an existing type with additional fields, values, types and interfaces.

[](#extend/3-placement)Placement

Top level in module.

[](#extend/3-examples)Examples

```
object :user do
  field :name, :string
  # ...
end

extend object :user do
    field :nick_name, :string
    # ...
  end
end
```

[](#field/2)

field(identifier, attrs)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L524)

Defines a GraphQL field

See field/4

[](#field/3)

field(identifier, attrs, attrs)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L545)

Defines a GraphQL field

See field/4

[](#field/4)

field(identifier, type, attrs, list)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L591)

Defines a GraphQL field.

[](#field/4-placement)Placement

Allowed under: inputobject interface object schemadeclaration

query, mutation, and subscription are all objects under the covers, and thus you'll find field definitions under those as well.

[](#field/4-examples)Examples

```
field :id, :id
field :age, :integer, description: "How old the item is"
field :name, :string do
  description "The name of the item"
end
field :location, type: :location
```

[](#grab_functions/5)

grab\_functions(origin, type, identifier, attrs, counter)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L2288)

[](#handleargattrs/3)

handle\arg\attrs(identifier, type, raw\_attrs)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1585)

[](#handleenumvalue_attrs/3)

handle\enum\value\attrs(identifier, raw\attrs, env)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1792)

[](#import_directives/2)

import\directives(type\module\_ast, opts \\\\ \[])

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1459)

Import directives from another module

To selectively import directives you can use the :only and :except opts.

[](#import_directives/2-placement)Placement

Top level in module.

[](#import_directives/2-examples)Examples

```
import_directives MyApp.Schema.Directives

import_directives MyApp.Schema.Directives.{DirectivesA, DirectivesB}

import_directives MyApp.Schema.Directives, only: [:foo]

import_directives MyApp.Schema.Directives, except: [:bar]
```

[](#import_fields/2)

import\fields(source\criteria, opts \\\\ \[])

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1399)

Import fields from another object

[](#import_fields/2-example)Example

```
object :news_queries do
  field :all_links, list_of(:link)
  field :main_story, :link
end

object :admin_queries do
  field :users, list_of(:user)
  field :pending_posts, list_of(:post)
end

query do
  import_fields :news_queries
  import_fields :admin_queries
end
```

Import fields can also be used on objects created inside other modules that you have used import\_types on.

```
defmodule MyApp.Schema.NewsTypes do
  use Absinthe.Schema.Notation

  object :news_queries do
    field :all_links, list_of(:link)
    field :main_story, :link
  end
end
defmodule MyApp.Schema.Schema do
  use Absinthe.Schema

  import_types MyApp.Schema.NewsTypes

  query do
    import_fields :news_queries
    # ...
  end
end
```

[](#import_sdl/1)

import\_sdl(opts)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1533)

```
@spec import_sdl([import_sdl_option(), ...]) :: Macro.t()
```

Import types defined using the Schema Definition Language (SDL).

To add resolvers and middleware to the schema, use the callbacks defined in Absinthe.Schema, like Absinthe.Schema.hydrate/2.

[](#import_sdl/1-placement)Placement

Top level in module.

[](#import_sdl/1-examples)Examples

Directly embedded SDL:

```
import_sdl """
type Query {
  posts: [Post]
}

type Post {
  title: String!
  body: String!
}
"""
```

Loaded from a file location (supporting recompilation on change):

```
import_sdl path: "/path/to/sdl.graphql"
```

TODO: Example for dynamic loading during init

[](#import_sdl/2)

import\_sdl(sdl, opts \\\\ \[])

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1539)

```
@spec import_sdl(String.t() | Macro.t(), [import_sdl_option()]) :: Macro.t()
```

[](#importtypeextensions/2)

import\type\extensions(type\module\ast, opts \\\\ \[])

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1487)

Import type\_extensions from another module

To selectively import type\_extensions you can use the :only and :except opts.

[](#importtypeextensions/2-placement)Placement

Top level in module.

[](#importtypeextensions/2-examples)Examples

```
import_type_extensions MyApp.Schema.TypeExtensions

import_type_extensions MyApp.Schema.TypeExtensions.{TypeExtensionsA, TypeExtensionsB}

import_type_extensions MyApp.Schema.TypeExtensions, only: [:foo]

import_type_extensions MyApp.Schema.TypeExtensions, except: [:bar]
```

[](#import_types/2)

import\types(type\module\_ast, opts \\\\ \[])

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1430)

Import types from another module

Very frequently your schema module will simply have the query and mutation blocks, and you'll want to break out your other types into other modules. This macro imports those types for use the current module.

To selectively import types you can use the :only and :except opts.

[](#import_types/2-placement)Placement

Top level in module.

[](#import_types/2-examples)Examples

```
import_types MyApp.Schema.Types

import_types MyApp.Schema.Types.{TypesA, TypesB}

import_types MyApp.Schema.Types, only: [:foo]

import_types MyApp.Schema.Types, except: [:bar]
```

[](#input_object/3)

input\_object(identifier, attrs \\\\ \[], list)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1139)

Defines an input object

See Absinthe.Type.InputObject

[](#input_object/3-placement)Placement

Top level in module or in an extend block.

[](#input_object/3-examples)Examples

```
input_object :contact_input do
  field :email, non_null(:string)
end
```

[](#interface/1)

interface(identifier)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L394)

Declare an implemented interface for an object.

Adds an Absinthe.Type.Interface to your schema.

See also interfaces/1, which can be used for multiple interfaces, and interface/3, used to define interfaces themselves.

[](#interface/1-placement)Placement

Allowed under: interface object

[](#interface/1-examples)Examples

```
object :car do
  interface :vehicle
  # ...
end
```

[](#interface/3)

interface(identifier, attrs \\\\ \[], list)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L428)

Define an interface type.

Adds an Absinthe.Type.Interface to your schema.

Also see interface/1 and interfaces/1, which declare that an object implements one or more interfaces.

[](#interface/3-placement)Placement

Top level in module or in an extend block.

[](#interface/3-examples)Examples

```
interface :vehicle do
  field :wheel_count, :integer
end

object :rally_car do
  field :wheel_count, :integer
  interface :vehicle
end
```

[](#interfaces/1)

interfaces(ifaces)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L243)

Declare implemented interfaces for an object.

See also interface/1, which can be used for one interface, and interface/3, used to define interfaces themselves.

[](#interfaces/1-placement)Placement

Allowed under: interface object

[](#interfaces/1-examples)Examples

```
object :car do
  interfaces [:vehicle, :branded]
  # ...
end
```

[](#istypeof/1)

is\type\of(func\_ast)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L745)

[](#istypeof/1-placement)Placement

Allowed under: object

[](#lift_functions/2)

lift\_functions(schema, origin)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L2226)

[](#lift_functions/3)

lift\_functions(node, arg, origin)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L2230)

[](#list_of/1)

list\_of(type)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1349)

Marks a type reference as a list of the given type

See field/3 for examples

[](#meta/1)

meta(keyword\_list)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L949)

Defines list of metadata's key/value pair for a custom type.

This is generally used to facilitate libraries that want to augment Absinthe functionality

[](#meta/1-examples)Examples

```
object :user do
  meta cache: true, ttl: 22_000
end

object :user, meta: [cache: true, ttl: 22_000] do
  # ...
end
```

The meta can be accessed via the Absinthe.Type.meta/2 function.

```
user_type = Absinthe.Schema.lookup_type(MyApp.Schema, :user)

Absinthe.Type.meta(user_type, :cache)
#=> true

Absinthe.Type.meta(user_type)
#=> [cache: true, ttl: 22_000]
```

[](#meta/1-placement)Placement

Allowed under: directive enum extend field input_object interface object scalar union

[](#meta/2)

meta(key, value)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L909)

Defines a metadata key/value pair for a custom type.

For more info see meta/1

[](#meta/2-examples)Examples

```
meta :cache, false
```

[](#meta/2-placement)Placement

Allowed under: directive enum extend field input_object interface object scalar union

[](#middleware/2)

middleware(new\_middleware, opts \\\\ \[])

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L732)

[](#non_null/1)

non\_null(type)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1335)

Marks a type reference as non null

See field/3 for examples

[](#noop/1)

noop(desc)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L2131)

[](#object/3)

object(identifier, attrs \\\\ \[], block)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L193)

Define an object type.

Adds an Absinthe.Type.Object to your schema.

[](#object/3-placement)Placement

Top level in module or in an extend block.

[](#object/3-examples)Examples

Basic definition:

```
object :car do
  # ...
end
```

Providing a custom name:

```
object :car, name: "CarType" do
  # ...
end
```

[](#on/1)

on(ast\_node)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1083)

Declare a directive as operating an a AST node type

See directive/2

[](#on/1-placement)Placement

Allowed under: directive

[](#parse/1)

parse(func\_ast)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L968)

Defines a parse function for a scalar type

The specified parse function is used on incoming data to transform it into an elixir datastructure.

It should return {:ok, value} or :error

[](#parse/1-placement)Placement

Allowed under: scalar

[](#put_attr/2)

put\_attr(module, thing)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1992)

[](#put_desc/2)

put\_desc(module, ref)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L2126)

[](#put_reference/2)

put\_reference(attrs, env)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1927)

[](#record!/5)

record!(env, type, identifier, attrs, block)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1565)

[](#recordapplieddirective!/3)

record\applied\directive!(env, name, attrs)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1839)

[](#record_config!/2)

record\config!(env, fun\ast)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1829)

[](#record_extend!/4)

record\extend!(caller, attrs, type\block, extend\_block)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1630)

[](#record_middleware!/3)

record\middleware!(env, new\middleware, opts)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1873)

[](#record_schema!/2)

record\_schema!(env, block)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1649)

[](#record_trigger!/3)

record\_trigger!(env, mutations, attrs)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1833)

[](#repeatable/1)

repeatable(bool)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1114)

Set whether the directive can be applied multiple times an entity.

If omitted, defaults to false

[](#repeatable/1-placement)Placement

Allowed under: directive

[](#resolve/1)

resolve(func\_ast)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L675)

Defines a resolve function for a field

Specify a 2 or 3 arity function to call when resolving a field.

You can either hard code a particular anonymous function, or have a function call that returns a 2 or 3 arity anonymous function. See examples for more information.

Note that when using a hard coded anonymous function, the function will not capture local variables.

[](#resolve/1-3-arity-functions)3 Arity Functions

The first argument to the function is the parent entity.

```
{
  user(id: 1) {
    name
  }
}
```

A resolution function on the name field would have the result of the user(id: 1) field as its first argument. Top level fields have the root_value as their first argument. Unless otherwise specified, this defaults to an empty map.

The second argument to the resolution function is the field arguments. The final argument is an Absinthe.Resolution struct, which includes information like the context and other execution data.

[](#resolve/1-2-arity-function)2 Arity Function

Exactly the same as the 3 arity version, but without the first argument (the parent entity)

[](#resolve/1-placement)Placement

Allowed under: field

[](#resolve/1-examples)Examples

```
query do
  field :person, :person do
    arg :id, non_null(:id)
    resolve &Person.resolve/2
  end
end
```

```
query do
  field :person, :person do
    arg :id, non_null(:id)
    resolve fn %{id: id}, _ ->
      {:ok, Person.find(id)}
    end
  end
end
```

```
query do
  field :person, :person do
    arg :id, non_null(:id)
    resolve lookup(:person)
  end
end

def lookup(:person) do
  fn %{id: id}, _ ->
    {:ok, Person.find(id)}
  end
end
```

[](#resolve_type/1)

resolve\type(func\ast)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L460)

Define a type resolver for a union or interface.

See also:

- Absinthe.Type.Interface
- Absinthe.Type.Union

[](#resolve_type/1-placement)Placement

Allowed under: interface union

[](#resolve_type/1-examples)Examples

```
interface :entity do
  # ...
  resolve_type fn
    %{employee_count: _},  _ ->
      :business
    %{age: _}, _ ->
      :person
  end
end
```

[](#scalar/2)

scalar(identifier, attrs)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L830)

Defines a scalar type

See scalar/3

[](#scalar/3)

scalar(identifier, attrs, list)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L819)

Define a scalar type

A scalar type requires parse/1 and serialize/1 functions.

[](#scalar/3-placement)Placement

Top level in module or in an extend block.

[](#scalar/3-examples)Examples

```
scalar :isoz_datetime, description: "UTC only ISO8601 date time" do
  parse &Timex.parse(&1, "{ISO:Extended:Z}")
  serialize &Timex.format!(&1, "{ISO:Extended:Z}")
end
```

[](#schema/1)

schema(list)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L330)

Declare a schema

Optional declaration of the schema. Useful if you want to add directives to your schema declaration

[](#schema/1-placement)Placement

Top level in module or in an extend block.

[](#schema/1-examples)Examples

```
schema do
  directive :feature
  field :query, :query
  # ...
end
```

[](#serialize/1)

serialize(func\_ast)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L853)

Defines a serialization function for a scalar type

The specified serialize function is used on outgoing data. It should simply return the desired external representation.

[](#serialize/1-placement)Placement

Allowed under: scalar

[](#trigger/2)

trigger(mutations, attrs)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L157)

Sets triggers for a subscription, and configures which topics to publish to when that subscription is triggered.

A trigger is the name of a mutation. When that mutation runs, data is pushed to the clients who are subscribed to the subscription.

A subscription can have many triggers, and a trigger can push to many topics.

[](#trigger/2-placement)Placement

Allowed under: field

[](#trigger/2-example)Example

```
mutation do
  field :gps_event, :gps_event
  field :user_checkin, :user
end

subscription do
  field :location_update, :user do
    arg :user_id, non_null(:id)

    config fn args, _ ->
      {:ok, topic: args.user_id}
    end

    trigger :gps_event, topic: fn gps_event ->
      gps_event.user_id
    end

    # Trigger on a list of mutations
    trigger [:user_checkin], topic: fn user ->
      # Returning a list of topics triggers the subscription for each of the topics in the list.
      [user.id, user.friend.id]
    end
  end
end
```

Trigger functions are only called once per event, so database calls within them do not present a significant burden.

See the Absinthe.Schema.subscription/2 macro docs for additional details

[](#types/1)

types(types)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1196)

Defines the types possible under a union type

See union/3

[](#types/1-placement)Placement

Allowed under: union

[](#union/3)

union(identifier, attrs \\\\ \[], list)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1175)

Defines a union type

See Absinthe.Type.Union

[](#union/3-placement)Placement

Top level in module or in an extend block.

[](#union/3-examples)Examples

```
union :search_result do
  description "A search result"

  types [:person, :business]
  resolve_type fn
    %Person{}, _ -> :person
    %Business{}, _ -> :business
  end
end
```

[](#value/2)

value(identifier, raw\_attrs \\\\ \[])

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1299)

Defines a value possible under an enum type

See enum/3

[](#value/2-placement)Placement

Allowed under: enum

[](#values/1)

values(values)

(macro)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/notation.ex#L1544)

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
