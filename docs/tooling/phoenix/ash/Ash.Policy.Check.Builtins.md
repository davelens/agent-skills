# `Ash.Policy.Check.Builtins`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/policy/check/built_in_checks.ex#L5)

The global authorization checks built into ash

# `accessing_from`

```elixir
@spec accessing_from(Ash.Resource.t(), atom()) :: Ash.Policy.Check.ref()
```

This check is true when the current action is being run "through" a relationship.

Cases where this happens:

1. Loading related data
2. Managing relationships
3. Aggregating data
4. Filtering on relationships

For example, for a `User` that has `has_many` `Profiles`:

```elixir
# profile.ex
policy action(:read) do
  # authorizes Ash.load(user, :profiles), etc
  authorize_if accessing_from(User, :profiles)
end
```

# `action`

```elixir
@spec action(atom() | [atom()]) :: Ash.Policy.Check.ref()
```

This check is true when the action name matches the provided action name or names.

This is a very common pattern, allowing action-specific policies.

# `action_type`

```elixir
@spec action_type(
  Ash.Resource.Actions.action_type()
  | [Ash.Resource.Actions.action_type()]
) ::
  Ash.Policy.Check.ref()
```

This check is true when the action type matches the provided type or types.

This is useful for writing policies that apply to all actions of a given type.

For example:

```elixir
policy action_type(:read) do
  authorize_if relates_to_actor_via(:owner)
end
```

You can also specify a list of types:

```elixir
policy action_type([:read, :update]) do
  authorize_if relates_to_actor_via(:owner)
end
```

# `actor_absent`

```elixir
@spec actor_absent() :: Ash.Policy.Check.ref()
```

This check is false when there is an actor specified, and true when the actor is `nil`.

# `actor_attribute_equals`

```elixir
@spec actor_attribute_equals(atom(), any()) :: Ash.Policy.Check.ref()
```

This check is true when the value of the specified attribute of the actor equals the specified value.

This check will *never* pass if the actor does not have the specified key. For example,
`actor_attribute_equals(:missing_key, nil)`

# `actor_present`

```elixir
@spec actor_present() :: Ash.Policy.Check.ref()
```

This check is true when there is an actor specified, and false when the actor is `nil`.

# `always`

```elixir
@spec always() :: Ash.Policy.Check.ref()
```

This check always passes.

Can be useful for "deny-list" style authorization. For example:

```elixir
policy action_type(:read) do
  forbid_if actor_attribute_equals(:disabled, true)
  forbid_if actor_attribute_equals(:active, false)
  authorize_if always()
end
```

Without that last clause, the policy would never pass.

# `can_read`

```elixir
@spec can_read(atom() | [atom()], keyword()) :: Ash.Policy.Check.ref()
```

This check passes if the actor could read the related record(s) at the given relationship path.

This lets you compose policies across resources. Instead of duplicating the read policies of a
related resource, you can say "the actor can access this record if they can read the related record".

The related resource's read action is authorized for the current actor and tenant, and the resulting
authorization filter is applied to the related records with `exists/2`. This means:

- For to-one relationships, the check passes if the related record exists *and* the actor can read it.
  It does not pass when the relationship is empty.
- For to-many relationships, the check passes if *any* related record can be read by the actor.
- The related read action's own filter (including filters added by its preparations) is included, so
  the check answers "would this read action return the related record for this actor?".
- The related resource's policies must be resolvable to a filter. Filter checks (`expr/1`,
  `relates_to_actor_via/2`, other `can_read/2` checks, etc.) and simple checks
  (`actor_attribute_equals/2`, `actor_present/0`, etc.) are supported. If a runtime check is
  required, an error is raised.
- The related read action is built with no arguments, so read actions with required arguments
  cannot be used.

For `update` & `destroy` actions, this check will apply to *the original data* before the changes are applied.

## Options

- `:action` - the read action on the related resource to authorize against. Defaults to the
  relationship's `read_action`, falling back to the related resource's primary read action.

## Example

```elixir
# In `MyApp.Comment`
policies do
  policy action_type(:read) do
    # comments are readable if the actor can read the post they belong to
    authorize_if can_read(:post)
  end
end

# In `MyApp.Post`
policies do
  policy action_type(:read) do
    # posts are readable if the actor can read the project they belong to,
    # according to the project's `:visible` read action
    authorize_if can_read(:project, action: :visible)
  end
end
```

## Short-circuiting with `accessing_from/2`

This check adds an `exists` subquery over the relationship. When records are loaded *through* that
relationship (e.g `Ash.load!(post, :comments)`), the parent has already been authorized, so the subquery
is redundant. Place an `accessing_from/2` check above it to skip building the related query entirely:

```elixir
policy action_type(:read) do
  authorize_if accessing_from(MyApp.Post, :comments)
  authorize_if can_read(:post)
end
```

# `changing_attributes`

This check is true when attribute changes correspond to the provided options.

Provide a keyword list of options or just an atom representing the attribute.

For example:

```elixir
# if you are changing both first name and last name
changing_attributes([:first_name, :last_name])

# if you are changing first name to fred
changing_attributes(first_name: [to: "fred"])

# if you are changing last name from bob
changing_attributes(last_name: [from: "bob"])

# if you are changing :first_name at all, last_name from "bob" and middle name from "tom" to "george"
changing_attributes([:first_name, last_name: [from: "bob"], middle_name: [from: "tom", to: "george"]])
```

# `changing_relationship`

This check is true when the specified relationship is changing

# `changing_relationships`

This check is true when the specified relationships are changing

# `context_equals`

This check is true when the value of the specified key or path in the changeset or query context equals the specified value.

Note that the context is not shared with other queries (e.g. loads).

For example:
```elixir
# Given this check on Profile
authorize_if context_equals(:allow_this?, true)

# This load will not have the context and will not be authorized
Ash.load!(user, :profile, context: %{allow_this?: true})

# But this will have the context and will be authorized
Ash.load!(user, [profile: Ash.Query.set_context(Profile, %{allow_this?: true})])
```

# `filtering_on`

> This function is deprecated. `filtering_on/2` check is deprecated. Instead, add arguments and add policies that said arguments are set.

For complex queries, policies on what is being filtered on require multiple authorization passes of
the same resource, leading to a large amount of typically unnecessary complexity.

Additionally, they could yield false negatives in some scenarios, and more work would be needed
to ensure that they don't.
.

```elixir
@spec filtering_on(atom() | [atom()], atom()) :: Ash.Policy.Check.ref()
```

This check is true when the field provided is being referenced anywhere in a filter statement.

This applies to related filters as well. For example:

```elixir
policy actor_attribute_equals(:is_admin, false) do
  forbid_if filtering_on(:email)
  # a path can be provided as well
  forbid_if filtering_on([:owner], :email)
end
```

The first will return true in situations like:

```elixir
Ash.Query.filter(User, email == "blah")
Ash.Query.filter(Tweet, author.email == "blah")
```

The second will return true on queries like:

```elixir
Ash.Query.filter(Post, owner.email == "blah")
Ash.Query.filter(Comment, post.owner.email == "blah")
```

# `just_created_with_action`

```elixir
@spec just_created_with_action(atom()) :: Ash.Policy.Check.ref()
```

# `loading`

```elixir
@spec loading(atom()) :: Ash.Policy.Check.ref()
```

This check is true when the field or relationship, or path to field, is being loaded and false when it is not.

This is always false for `create`/`update`/`destroy` actions, because you cannot load fields on those action types.

# `matches`
*macro* 

This check is true when the specified function returns true

# `never`

```elixir
@spec never() :: Ash.Policy.Check.ref()
```

This check never passes.

There is, generally speaking, no reason to use this, but it exists for
completeness sake.

# `private_action?`

```elixir
@spec private_action?() :: Ash.Policy.Check.ref()
```

This check is true when the current action is private (`public?: false`).

Use it to bypass authorization for internal-only actions that must never be exposed
by API extensions:

```elixir
policy bypass private_action?() do
  authorize_if always()
end
```

# `relates_to_actor_via`

```elixir
@spec relates_to_actor_via(atom() | [atom()], keyword()) :: Ash.Policy.Check.ref()
```

This check passes if the data relates to the actor via the specified relationship or path of relationships.

For `update` & `destroy` actions, this check will apply to *the original data* before the changes are applied.

For `create` actions this check is very unlikely to pass. This is because relationships are modified *after* authorization
happens, not before.

For example:

```elixir
policy action_type(:read) do
  authorize_if relates_to_actor_via(:owner)

  # Path of relationships:
  authorize_if relates_to_actor_via([:account, :user])

  # When the resource relates to a field of the actor:
  authorize_if relates_to_actor_via(:roles, field: :role)
end
```

# `relating_to_actor`

This check is true when the specified relationship is being changed to the current actor.

This only supports `belongs_to` relationships at the moment, and will detect two cases:

1. the `source_attribute` is being changed directly
2. the relationship is being changed with `on_lookup?: :relate`, and a single input is being provided.

# `resource`

```elixir
@spec resource(atom() | [atom()]) :: Ash.Policy.Check.ref()
```

This check is true when the resource name matches the provided resource name or names.

# `selecting`

```elixir
@spec selecting(atom()) :: Ash.Policy.Check.ref()
```

This check is true when the field is being selected and false when it is not.

This won't affect filters placed on this resource, so you may also want to either:

- Mark the given field as `filterable? false`
- Add another check for `filtering_on(:field)`

For example:

```elixir
policy action_type(:read) do
  # The actor can read and filter on their own email
  authorize_if expr(id == ^actor(:id))

  # No one else can select or filter on their email
  forbid_if selecting(:email)
  forbid_if filtering_on(:email)

  # Otherwise, the policy passes
  authorize_if always()
end
```

# `signal_in`

```elixir
@spec signal_in(Ash.Signals.t(), atom()) :: Ash.Policy.Check.ref()
```

This check is true when the current action is being run by a listener of the given signal.

```elixir
# points_entry.ex
policy action(:earn_points) do
  authorize_if signal_in(MyApp.Shop.Signals, :order_placed)
end
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
