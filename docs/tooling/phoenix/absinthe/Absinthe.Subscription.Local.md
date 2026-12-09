---
url: https://absinthe.hexdocs.pm/Absinthe.Subscription.Local.html
title: Absinthe.Subscription.Local — absinthe v1.14.1
words: 91
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Subscription.Local (absinthe v1.14.1)

View Source

This module handles broadcasting documents that are local to this node

[](#summary)Summary

Functions

pipeline(doc, mutation\_result)

publish\mutation(pubsub, mutation\result, subscribed\fields)

Publish a mutation to the local node only.

[](#functions)Functions

[](#pipeline/2)

pipeline(doc, mutation\_result)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/local.ex#L62)

[](#publish_mutation/3)

publish\mutation(pubsub, mutation\result, subscribed\_fields)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/subscription/local.ex#L23)

```
@spec publish_mutation(
  Absinthe.Subscription.Pubsub.t(),
  term(),
  [Absinthe.Subscription.subscription_field_spec()]
) :: :ok
```

Publish a mutation to the local node only.

See also Absinthe.Subscription.publish/3

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
