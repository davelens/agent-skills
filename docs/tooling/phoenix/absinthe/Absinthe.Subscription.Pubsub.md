---
url: https://absinthe.hexdocs.pm/Absinthe.Subscription.Pubsub.html
title: Absinthe.Subscription.Pubsub — absinthe v1.14.1
words: 558
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Subscription.Pubsub behaviour (absinthe v1.14.1)

View Source

Pubsub behaviour expected by Absinthe to power subscriptions

A subscription includes a GraphQL query document that resolves to a set of objects and fields. When the subscription is triggered, Absinthe will run the document and publish the resolved objects to subscribers through a module that implements the behaviour defined here.

Each application is free to implement the PubSub behavior in its own way.  
For example, the absinthe\_phoenix project implements the subscription pubsub using Phoenix.PubSub by way of the application's Endpoint. Regardless of the underlying mechanisms, the implementation should maintain the type signatures and expected behaviors of the callbacks below.

[](#summary)Summary

Types

t()

Callbacks

node\name()

An Absinthe.Subscription.Pubsub system may extend across multiple nodes connected by some mechanism. Regardless of this mechanism, all nodes should have unique names.

publish\mutation(proxy\topic, mutation\result, subscribed\fields)

An Absinthe.Subscription.Pubsub system may extend across multiple nodes. Processes need only subscribe to the pubsub process that is running on their own node.

publish\subscription(topic, data)

After a mutation is published, and Absinthe has re-run the necessary GraphQL subscriptions to generate a new set of resolved data, it calls publish_subscription.

run\docset(pubsub, docs\and\topics, mutation\result)

subscribe(topic)

Subscribe the current process for messages about the given topic.

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/pubsub.ex#L17)

```
@type t() :: module()
```

[](#callbacks)Callbacks

[](#c:node_name/0)

node\_name()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/pubsub.ex#L33)

```
@callback node_name() :: binary()
```

An Absinthe.Subscription.Pubsub system may extend across multiple nodes connected by some mechanism. Regardless of this mechanism, all nodes should have unique names.

Absinthe invokes node_name function to get current node's name. If you are running inside erlang cluster, you can use Kernel.node/0 as a node name.

[](#c:publish_mutation/3)

publish\mutation(proxy\topic, mutation\result, subscribed\fields)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/pubsub.ex#L60)

```
@callback publish_mutation(
  proxy_topic :: binary(),
  mutation_result :: term(),
  subscribed_fields :: list()
) :: term()
```

An Absinthe.Subscription.Pubsub system may extend across multiple nodes. Processes need only subscribe to the pubsub process that is running on their own node.

However, mutations can happen on any node in the cluster and must to be broadcast to other nodes so that they can also reevaluate their GraphQL subscriptions and notify subscribers on that node.

When told of a mutation, Absinthe invokes the publishmutation function on the node in which the mutation is processed first. The function should publish a message to the given proxytopic, with the identity of node on which the mutation occurred included in the broadcast message.

The message broadcast should be a map that contains, at least

```
%{
    node: node_name,      # should be equal to `node_name/0`
    mutation_result: …,   # from arguments
    subscribed_fields: …  # from arguments

    # other fields as needed
}
```

[](#c:publish_subscription/2)

publish\_subscription(topic, data)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/pubsub.ex#L75)

```
@callback publish_subscription(topic :: binary(), data :: map()) :: term()
```

After a mutation is published, and Absinthe has re-run the necessary GraphQL subscriptions to generate a new set of resolved data, it calls publish_subscription.

Your pubsub implementation should publish a message to the given topic, with the newly resolved data. The broadcast should be limited to the current node only.

[](#c:run_docset/3)

run\docset(pubsub, docs\and\topics, mutation\result)

(optional)[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/pubsub.ex#L81)

```
@callback run_docset(pubsub :: t(), docs_and_topics :: list(), mutation_result :: term()) ::
  term()
```

[](#c:subscribe/1)

subscribe(topic)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/pubsub.ex#L22)

```
@callback subscribe(topic :: binary()) :: term()
```

Subscribe the current process for messages about the given topic.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
