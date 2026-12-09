---
url: https://absinthe.hexdocs.pm/Absinthe.Subscription.html
title: Absinthe.Subscription — absinthe v1.14.1
words: 501
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Subscription (absinthe v1.14.1)

View Source

Real time updates via GraphQL

For a how to guide on getting started with Absinthe.Subscriptions in your phoenix project see the Absinthe.Phoenix package.

Define in your schema via Absinthe.Schema.subscription/2

[](#module-basic-usage)Basic Usage

[](#module-performance-characteristics)Performance Characteristics

There are a couple of limitations to the beta release of subscriptions that are worth keeping in mind if you want to use this in production:

By design, all subscription docs triggered by a mutation are run inside the mutation process as a form of back pressure.

At the moment however database batching does not happen across the set of subscription docs. Thus if you have a lot of subscription docs and they each do a lot of extra DB lookups you're going to delay incoming mutation responses by however long it takes to do all that work.

Before the final version of 1.4.0 we want

- Batching across subscriptions
- More user control over back pressure / async balance.

[](#summary)Summary

Types

opt()

subscription\field\spec()

Functions

child\spec(pubsub)

Build a child specification for subscriptions.

publish(pubsub, mutation\_result, info)

Publish a mutation

start\link(opts\or\pubsub)

Add Absinthe.Subscription to your process tree.

[](#types)Types

[](#t:opt/0)

opt()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription.ex#L41)

```
@type opt() ::
  {:pubsub, atom()}
  | {:compress_registry?, boolean()}
  | {:pool_size, pos_integer()}
```

[](#t:subscriptionfieldspec/0)

subscription\field\spec()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription.ex#L83)

```
@type subscription_field_spec() :: {atom(), term() | (term() -> term())}
```

[](#functions)Functions

[](#child_spec/1)

child\_spec(pubsub)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription.ex#L68)

```
@spec child_spec(atom() | [opt()]) :: Supervisor.child_spec()
```

Build a child specification for subscriptions.

In order to use subscriptions in your application, you must add Absinthe.Subscription to your supervision tree after your endpoint.

See guides/subscriptions.md for more information on how to get up and running with subscriptions.

[](#child_spec/1-options)Options

- :pubsub - (Required) The Phoenix.Pubsub that should be used to publish subscriptions. Typically this will be your Phoenix.Endpoint.
- :compress_registry? - (Optional - default true) A boolean controlling whether the Registry used to keep track of subscriptions will should be compressed or not.
- :poolsize - (Optional - default System.schedulers() * 2) An integer specifying the number of Absinthe.Subscription.Proxy processes to start. You may want to specify a fixed :poolsize if your deployment environment does not guarantee an equal number of CPU cores to be available on all application nodes. In such case, using the defaults may lead to missing messages. This situation often happens on cloud-based deployment environments.

[](#publish/3)

publish(pubsub, mutation\_result, info)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription.ex#L112)

```
@spec publish(
  Absinthe.Subscription.Pubsub.t(),
  term(),
  Absinthe.Resolution.t() | [subscription_field_spec()]
) :: :ok
```

Publish a mutation

This function is generally used when trying to publish to one or more subscription fields "out of band" from any particular mutation.

[](#publish/3-examples)Examples

Note: As with all subscription examples if you're using Absinthe.Phoenix pubsub will be MyAppWeb.Endpoint.

```
Absinthe.Subscription.publish(pubsub, user, [new_users: user.account_id])
```

```
# publish to two subscription fields
Absinthe.Subscription.publish(pubsub, user, [
  new_users: user.account_id,
  other_user_subscription_field: user.id,
])
```

[](#start_link/1)

start\link(opts\or\_pubsub)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription.ex#L39)

```
@spec start_link(atom() | [opt()]) :: Supervisor.on_start()
```

Add Absinthe.Subscription to your process tree.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
