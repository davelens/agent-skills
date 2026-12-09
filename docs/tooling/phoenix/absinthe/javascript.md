---
url: https://absinthe.hexdocs.pm/javascript.html
title: Using with JavaScript — absinthe v1.14.1
words: 164
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Using with JavaScript

View Source

You can interact with an Absinthe GraphQL server via HTTP (thanks to absintheplug) and websockets (thanks to absinthephoenix):

We also have special support for configuring and working with specific JavaScript frameworks. You can see the guides here:

- Apollo Client
- Relay

[](#over-http)Over HTTP

To integrate a JavaScript application via HTTP, any standard GraphQL HTTP request (GET/POST) will do.

Here's an example using isomorphic-fetch:

```
require('isomorphic-fetch');

fetch('http://localhost:4000/graphql', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ query: '{ posts { title } }' }),
})
  .then(res => res.json())
  .then(res => console.log(res.data));
```

[](#over-websockets)Over Websockets

See the @absinthe/socket NPM package for special support for Absinthe's use of Phoenix channels for GraphQL over websockets, including support for subscriptions.

← Previous Page Testing

Next Page → Using with Apollo Client

Hex Package Hex Preview (current file) Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
