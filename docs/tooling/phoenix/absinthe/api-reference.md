---
url: https://absinthe.hexdocs.pm/api-reference.html
title: API Reference — absinthe v1.14.1
words: 698
---
Search documentation of absinthe

Default

Default In-browser search

Settings

API Reference absinthe v#1.14.1

View Source

Modules

Absinthe

Documentation for the Absinthe package, a toolkit for building GraphQL APIs with Elixir.

Absinthe.Adapter

Absinthe supports an adapter mechanism that allows developers to define their schema using one code convention (eg, snake_cased fields and arguments), but accept query documents and return results (including names in errors) in another (eg, camelCase).

Absinthe.Adapter.LanguageConventions

This defines an adapter that supports GraphQL query documents in their conventional (in JS) camelcase notation, while allowing the schema to be defined using conventional (in Elixir) underscore (snakecase) notation, and transforming the names as needed for lookups, results, and error messages.

Absinthe.Adapter.Passthrough

The default adapter, which makes no changes to incoming query document ASTs or outgoing results.

Absinthe.Adapter.StrictLanguageConventions

Strict version of Absinthe.Adapter.LanguageConventions that will reject improperly formatted external names.

Absinthe.Adapter.Underscore

Underscores external input and leaves external input alone. Unlike the Absinthe.Adapter.Passthrough this does not break introspection (because introspection relies on underscoring incoming introspection queries which we still do).

Absinthe.AnalysisError

An error during analysis.

Absinthe.Blueprint

Represents the graphql document to be executed.

Absinthe.Blueprint.Execution

Blueprint Execution Data

Absinthe.Complexity

Extra metadata passed to aid complexity analysis functions, describing the current field's environment.

Absinthe.ExecutionError

An error during execution.

Absinthe.Formatter

Formatter task for graphql

Absinthe.Introspection

Introspection support.

Absinthe.Lexer

Absinthe.Logger

Handles logging of Absinthe-specific events.

Absinthe.Middleware

Middleware enables custom resolution behaviour on a field.

Absinthe.Middleware.Async

This plugin enables asynchronous execution of a field.

Absinthe.Middleware.Batch

Batch the resolution of multiple fields.

Absinthe.Middleware.Dataloader

Absinthe.Middleware.MapGet

This is the default middleware. It assumes the the object it receives is a map and uses Map.get/2 to get the value for this field. If this field is already marked as resolved, then this middleware does not touch it.

Absinthe.Middleware.PassParent

Middleware that just passes the parent down to the children.

Absinthe.Middleware.Telemetry

Gather and report telemetry about an individual field resolution

Absinthe.Phase

Behaviour for Absinthe Phases.

Absinthe.Phase.Document.Context

Pass on context and root value to document.

Absinthe.Phase.Document.Validation.ExecutableDefinitions

Implements GraphQL spec §5.1.1 "Executable Definitions": a document submitted for execution must contain only OperationDefinition and FragmentDefinition. Any TypeSystemDefinition or TypeSystemExtension is invalid for execution and is rejected here.

Absinthe.Phase.Telemetry

Gather and report telemetry about an operation.

Absinthe.Pipeline

Execute a pipeline of phases.

Absinthe.Plugin

Plugin Behaviour

Absinthe.Resolution

Information about the current resolution. It is created by adding field specific information to the more general %Absinthe.Blueprint.Execution{} struct.

Absinthe.Resolution.Helpers

Handy functions for returning async or batched resolution functions

Absinthe.Schema

Build GraphQL Schemas

Absinthe.Schema.Error

Exception raised when a schema is invalid

Absinthe.Schema.Hydrator

Absinthe.Schema.Manager

Absinthe.Schema.Notation

Provides a set of macros to use when creating a schema. Especially useful when moving definitions out into a different module than the schema itself.

Absinthe.Schema.Notation.Error

Exception raised when a schema is invalid

Absinthe.Schema.PersistentTerm

Experimental: Persistent Term based Schema Backend

Absinthe.Schema.Prototype

Provides the directives available for SDL schema definitions.

Absinthe.Schema.Provider

Experimental: Behaviour for providing schema data

Absinthe.SerializationError

An error during serialization.

Absinthe.Sigil

Provides the ~GQL sigil

Absinthe.Subscription

Real time updates via GraphQL

Absinthe.Subscription.Local

This module handles broadcasting documents that are local to this node

Absinthe.Subscription.PipelineSerializer

Serializer responsible for packing and unpacking pipeline stored in the Elixir registry.

Absinthe.Subscription.Pubsub

Pubsub behaviour expected by Absinthe to power subscriptions

Absinthe.Test

Absinthe.Type.Argument

Used to define an argument.

Absinthe.Type.Custom

This module contains the following additional data types

Absinthe.Type.Directive

Used by the GraphQL runtime as a way of modifying execution behavior.

Absinthe.Type.Enum

Used to define an enum type, a special scalar that can only have a defined set of values.

Absinthe.Type.Enum.Value

A possible value for an enum.

Absinthe.Type.Field

Used to define a field.

Absinthe.Type.InputObject

Defines a GraphQL input object

Absinthe.Type.Interface

A defined interface type that represent a list of named fields and their arguments.

Absinthe.Type.List

A wrapping type which declares the type of each item in the list.

Absinthe.Type.NonNull

A type that wraps an underlying type, acting identically to that type but adding a non-null constraint.

Absinthe.Type.Object

Represents a non-leaf node in a GraphQL tree of information.

Absinthe.Type.Scalar

Represents a primitive value.

Absinthe.Type.Union

A unions is an abstract type made up of multiple possible concrete types.

Absinthe.Utils

Absinthe.Utils.Suggestion

Mix Tasks

mix absinthe.schema.json

Generate a schema.json file

mix absinthe.schema.sdl

Generate a schema.graphql file.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
