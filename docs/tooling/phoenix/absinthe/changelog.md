---
url: https://absinthe.hexdocs.pm/changelog.html
title: Changelog — absinthe v1.14.1
words: 2201
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Changelog

View Source

[](#1-14-1-2026-12-08)1.14.1 (2026-12-08)

[](#bug-fixes)Bug Fixes

- don't print integers of more than 100 digits in error messages (GHSA-73qf-4m22-hppm) (c02dd60)

[](#1-14-0-2026-12-07)1.14.0 (2026-12-07)

[](#features)Features

- include a prototype's custom directive definitions in SDL (#1501) (ee1f2af)

[](#bug-fixes-1)Bug Fixes

- accept list values for open ended scalars (#1482) (24399ca)
- add compile-time dependency for modules imported with {} (#1500) (0de969a)
- collect each fragment once per selection set when projecting (GHSA-6f54-495q-cg72) (40d96dd). Where a document puts different fields under one response key, which the spec's OverlappingFieldsCanBeMerged rule refuses but Absinthe accepts, a different one of them can now be the one resolved.
- load a module before checking it for inlinable functions (#1504) (0c88aba)
- locate a float with no fractional part at its source text (#1494) (18db897)
- make NoFragmentCycles linear in the size of the document (GHSA-jrh3-jm8g-w698) (40d96dd). A cycle of fragments now gives one error, at the first of its fragments in the document, instead of one for each fragment on it, and errors from different fragments can come in another order.
- make Phase.Schema linear in the nesting depth of selections (GHSA-42hg-ch3c-689m) (40d96dd)
- make RepeatableDirectives linear in the number of directives (GHSA-w8f8-qh97-4q77) (40d96dd)
- make the cost of a long name linear in its length (GHSA-4p7w-7mqv-vjp7) (40d96dd)
- make Validation.Result linear in the nesting depth of input values (GHSA-3574-xh5j-gmv3) (40d96dd). Where a variable sits inside a list value, its errors can now come in a different order.
- reject a schema extension as not executable instead of raising (#1497) (e8dc9d8)
- render default values of macro-defined schemas in SDL (#1474) (1420ffd)
- return a located error for a float value out of range (#1495) (bc93eb4)
- return a located error for an unknown directive location (#1496) (f4b9f9b)
- stop infinite loop validating SDL interface field types (#1484) (e8ce155)
- validate enum default values for enums defined with the values shorthand (#1473) (a89d23d)

[](#1-13-0-2026-12-03)1.13.0 (2026-12-03)

[](#features-1)Features

- Emit operation :exception telemetry event when a pipeline phase… (#1443) (786ed7e)

[](#bug-fixes-2)Bug Fixes

- handle Unicode surrogate escapes in string values (#1460) (74af95b)
- keep subscriptions on different topics apart when they share a context\_id (#1472) (dd09906)
- make document validation linear in the size of the document (GHSA-qp6v-cp4h-xg9f) (c139a6f). Undefined-variable errors are now reported only against the operations that contain the variable.
- reject integers with no finite float representation (#1457) (68486bc)
- render map scalar default values as GraphQL literals in introspection (#1471) (220106a), closes #1415
- stop escaping forward slashes when rendering string values (#1475) (e8b9773)
- Update decimal dep to address CVE and update CI to use centralized workflows and docs (#1477) (d58c058)
- widen Absinthe.Pipeline.run/2 error spec to the reason phases actually return (#1468) (f766bee), closes #1467

[](#1-12-0-2026-09-02)1.12.0 (2026-09-02)

[](#features-2)Features

- Expose oneOf via schema introspection (#1438) (112f051)

[](#bug-fixes-3)Bug Fixes

- allow nulls in nullable enum list defaults (#1436) (d4c66fa)
- compilation: mark middleware, resolve, resolve_type macro ast as runtime (#1454) (86b5158)
- ex\_doc configuration, image path (#1456) (3a4ebb0)
- Fix oneOf validation failure when used in list (#1439) (b902386)
- wrap long input objects and lists onto multiple lines (#1455) (20dacc6)

[](#performance-improvements)Performance Improvements

- Avoid rewalking the tree for suspended fields (#1450) (de0e411)

[](#1-12-0-pending)1.12.0 (Pending)

[](#features-3)Features

- Significantly Improved performance when using suspended fields (Dataloader, Batching)
- Significantly Improved memory usage when returnign lists of scalars

[](#1-11-0-2026-06-04)1.11.0 (2026-06-04)

[](#features-4)Features

- add description support for operations and fragments (#1404) (c029a61)
- PartitionSupervisor for subscription tasks (#1416) (18665af)

[](#bug-fixes-4)Bug Fixes

- elixir 1.20 redundant clause warnings (#1441) (0fd4781)
- Handle missing registry in Subscription.unsubscribe/2 during shutdown (#1411) (8f9816a)
- Prevent non-executable definitions in document pipeline (f968ddf)

[](#1-10-2-2026-05-08)1.10.2 (2026-05-08)

- Patch for CVE

[](#1-10-1-2026-04-03)1.10.1 (2026-04-03)

- Support Decimal 3.0

[](#features-5)Features

- Add :registry\partition\strategy option to Absinthe.Subscription (#1395) (f6ddcc5)

[](#bug-fixes-5)Bug Fixes

- camelize directive names in SDL render (#1419) (1e85ed2)
- only null values should also trigger error (#1394) (a035261)

[](#1-9-0-2025-11-21)1.9.0 (2025-11-21)

[](#features-6)Features

- add GQL sigil to format and lint static GraphQL docs (#1391) (3aef283)

[](#1-8-0-2025-11-05)1.8.0 (2025-11-05)

[](#features-7)Features

- spec: Add support for @oneOf directive (#1386) (01e8e4b)

[](#bug-fixes-6)Bug Fixes

- typespec: Absinthe.Phase.Subscription.SubscribeSelf.run/2 (#1384) (4230cc4)

[](#1-7-11-2025-10-29)1.7.11 (2025-10-29)

[](#bug-fixes-7)Bug Fixes

- SDL rendering for directives with input objects (#1375) (02b955c)

[](#v1-7-10)v1.7.10

- Bug Fix: Set include\_deprecated default value to true for backwards compatibility
- Bug Fix: Rename to TokenLimitEnforcementTest to fix warning
- Bug Fix: Replace regex with pattern as string to support OTP 28
- Bug Fix: Use Code.ensure\_compiled! at compile time

[](#v1-7-9)v1.7.9

- Feature: Allow config/2 to send errors in spec compliant format
- Feature: Add async option to Absinthe.Subscription
- Bug Fix: Avoid table scans on registry
- Bug Fix: Unregsiter duplicate (listening to the same topic) subscriptions individually
- POTENTIALLY BREAKING Feature: Add telemetry event on batch timeout. If you want to keep the behavior from 1.7.8, define a telemetry handler and attach it. For example:

```
defmodule MyApp.Telemetry do
  require Logger

  def log_absinthe([:absinthe, :middleware, :batch, :timeout], _, metadata, _) do
    Logger.error("Failed to get batching result in #{metadata.timeout}ms for\nfn: #{inspect(metadata.fn)}")
  end
end

# attach

:telemetry.attach("absinthe-batch-timeout", [:absinthe, :middleware, :batch, :timeout], &MyApp.Telemetry.log_absinthe/4, nil)
```

[](#1-7-8)1.7.8

- Bugfix: Fixes an issue where schemas would not find their types, or not be found at all.

[](#1-7-7)1.7.7

- POTENTIALLY BREAKING Bug Fix: Validate variable usage in nested input arguments.This could break incoming documents previously considered valid. Skip the Absinthe.Phase.Document.Arguments.VariableTypesMatch phase to avoid this check. See Absinthe.Pipeline on adjusting the document pipeline.
- #1321 resolves telemetry issues
- Various minor dependency versioning tweaks
- Handle Elixir 1.17 warnings

[](#1-7-6)1.7.6

- Bugfix: Handle non\null(list\of(:thing)) with null list elements properly
- Bugfix: More non null result handling improvements

[](#1-7-5)1.7.5

- Feature: Support Dataloader 2.0

[](#1-7-4)1.7.4

- Bug Fix: Bugfix: multiple pushes per client for subscriptions that have a context\_id

[](#1-7-3)1.7.3

- Bug Fix: OTP 26 and Elixir 1.15 tweaks
- Bug Fix: OTP 25 tweaks
- Bug Fix: Place extra error attributes in error extensions field

[](#1-7-2)1.7.2

- Bug Fix: Validate type references for invalid wrapped types
- Feature: Add specifiedBy type system directive
- Bug Fix: Object type extensions may be empty
- Bug Fix: Validate input object not being an Enum
- Bug Fix: Deduplicate directives when building schema

[](#1-7-1)1.7.1

- Breaking Bugfix: Validate repeatable directives on schemas
- Breaking Bugfix: Add "Objects must define fields" schema validation
- Bug Fix: Validate field identifier uniqueness
- Bug Fix: Validate type references for invalid wrapped types
- Bug Fix: Adds optional fix for non compliant built-in scalar Int type. use Absinthe.Schema, usespeccompliantintscalar: true in your schema to use the fixed Int type. It is also advisable to upgrade for custom types if you are leveraging the use of integers outside the GraphQl standard. #1131.
- Feature: Support custom opts in schema pipeline modifiers
- Feature: Support error tuples when scalar parsing fails
- Feature: Convert SDL Language.* structs to SDL notation
- Feature: Support passing the resolution struct to dataloader helper callbacks
- Feature: Add support for type extensions
- Bug Fix: Add type system directives to introspection results
- Bug Fix: Add private field to EnumValueDefinition
- Bug Fix: Fix bug in Schema.absinthe\_types(:all) for Persistent Term
- Bug Fix: Fix default enum value check for SDL schema's
- Feature: Add import_directives macro
- Feature: Support type extensions on schema declarations
- Bug Fix: Root objects are marked as referenced correctly
- Bug Fix: Prevent DDOS attacks with long queries
- Feature: pipeline\_modifier option to Absinthe.run/3
- Bug Fix: Add end\time\mono to telemetry :stop events

[](#1-7-0)1.7.0

- POTENTIALLY BREAKING Bug Fix: Validate variable usage in according to spec. This could break incoming documents previously considered valid. Skip the Absinthe.Phase.Document.Arguments.VariableTypesMatch phase to avoid this check. See Absinthe.Pipeline on adjusting the document pipeline.
- Feature: Add GraphQL document formatter
- Bug Fix: Fix Phase.Schema.Validation.InputOutputTypesCorrectlyPlaced not applied to SDL schema's
- Bug Fix: Use inspect/1 to safely encode bad binary samples
- Bug Fix: key :is\type\of not found on Interface
- Bug Fix: Validate object/interfaces implement all transitive interfaces
- Bug Fix: Fix check unknown types to also cover wrapped types This could break incoming documents previously considered valid. Skip the Absinthe.Phase.Validation.KnownTypeNames phase to avoid this check. See Absinthe.Pipeline on adjusting the document pipeline.
- Bug Fix: Validate field names are unique to an object, interface or an input object

[](#1-6-7-retired)1.6.7 (Retired)

Originally included the items from 1.7.0, but the spec validation fix was considered too impactful for a patch release.

[](#1-6-6)1.6.6

- Feature: Update telemetry dependency to stable ~&gt; 1.0
- Feature: Use makeup\_graphql to get GraphQL syntax highlighting in docs
- Bug Fix: Fix exception when field name contains all invalid characters

[](#1-6-5)1.6.5

- Bug Fix: Fix interface compilation behavior difference between SDL & DSL
- Bug Fix: Allow SDL syntax to contain union without member types
- Bug Fix: Account for prototype schema when rendering SDL via mix task
- Feature: Always inline functions when using persistent\_term backend.
- Feature: Support optional open ended scalars

[](#1-6-4)1.6.4

- Feature: Compress registry tables by default
- Bug Fix: Fix compilation deadlocks on type imports
- Bug Fix: Raise a better error when string serialization fails

[](#1-6-3)1.6.3

- Bug Fix: Fix unicode bug when encoding parse error

[](#1-6-2)1.6.2

- Bug Fix: Fix regression in SDL rendering for enum values

[](#1-6-1)1.6.1

- Feature: Improved serialization failure messages
- Bug Fix: Render null default values in SDL
- Bug Fix: Reduce memory usage of Schema.Manager

[](#1-6-0)1.6.0

- Feature: Interfaces can now implement Interfaces, matching the latest spec
- Feature: Support for the repeatable directive
- Feature: Enable rendering of Type System Directives in SDL based schemas.
- Feature: Correctly match Introspection type specs
- Bug Fix: Restore dynamic description support (Note: the descriptions are evaluated once --- at compile time)
- Bug Fix: Restore dynamic default\value support (Note: the defaultvalues evaluated once --- at compile time)
- Bug Fix: Restore dynamic Enum value support (Note: the value is evaluated once --- at compile time)
- Bug Fix: Interface nullability corrections
- Bug Fix: Fix field listing for Inputs that import fields
- Bug Fix: Properly trim all descriptions no matter the mechanism used to specify them
- Bug Fix: Fix incorrect specification of __TypeKind
- Bug Fix: Better match introspection schema specification
- Bug Fix: Add missing value to __DirectiveLocation
- Bug Fix: Fix compilation problems with import_types
- Bug Fix: Reduce memory consumption of Subscriptions

[](#1-5-5)1.5.5

- Bug Fix: Fix for nil in ArgumentsOfCorrectType suggestions

[](#1-5-4)1.5.4

- Feature: Ensure stable ordering in introspection results.
- Bug Fix: Fix rendering of interfaces in SDL
- Bug Fix: Properly escape single line descriptions in SDL
- Bug Fix: Fix :meta on fields
- Bug Fix: Validate that DirectivesMustBeValid
- Bug Fix: Handle default value rendering with partial field set

[](#1-5-3)1.5.3

- Bug Fix: Handle null propagation with nonnull(listof(non_null(type))) properly
- Bug Fix: Fix double escaping issue with string literal arguments.

[](#1-5-2)1.5.2

- Bug Fix: Fix issue with persistent term backend.

[](#1-5-1)1.5.1

- Bug Fix: Enable hydrating resolve\_type on unions. #938
- Bug Fix: #922

[](#v1-5-0-rc)v1.5.0 (Rc)

- Breaking Bug Fix: Variable types must align exactly with the argument type. Previously Absinthe allowed variables of different types to be used by accident as long as the data parsed.
- Feature (Experimental): :persistent_term based schema backend
- Breaking Change: telemetry event keys changed since the beta release.

[](#v1-5-0-beta)v1.5.0 (Beta)

- Feature: SDL directives, other improvements
- Feature: Output rendered SDL for a schema
- Feature: Substantially lower subscription memory usage.
- Documentation: Testing guide, numerous fixes and updates
- Breaking Change: Scalar outputs are now type checked and will raise exceptions if the result tries to send the wrong data type in the result.
- Breaking Change: telemetry event names changed from the alpha to match an emerging naming convention for tracing.
- Breaking Change: Added phase to check validity of field names according to GraphQL spec. Might break existing schema's. Remove the Absinthe.Phase.Schema.Validation.NamesMustBeValid from the schema pipeline if you want to ignore this.
- Breaking Change: To match the GraphQL spec, we no longer add a non-null error when a resolver on a non-null field explicitly returns its own error.
- Breaking Change: Removed Absinthe.Traversal module

[](#v1-5-0-alpha)v1.5.0 (Alpha)

Alpha 0 note: 1.5.0 alpha is safe to use on existing schemas. However, there are no schema validations at the moment, so when writing new ones you may get undefined behaviour if you write an invalid schema.

- COLUMN NUMBERS! The Absinthe Lexer has been rewritten using nimble_parsec and now Absinthe includes column information.
- Complete rewrite of schema internals. This fixes a number of long standing bugs, and provides a variety of new features
- Feature: SDL support
- Feature: Schema decorators
- Feature: Customizable subscription de-duplification. See: https://github.com/absinthe-graphql/absinthe/blob/main/guides/subscriptions.md#de-duplicating-updates
- Feature: Built-in telemetry instrumentation (https://github.com/beam-telemetry/telemetry)
- Breaking Change: defaultvalue: DateTime.utcnow() will have its time set at compile time. IE: DON'T DO THIS. It only worked by accident before anyway, and now it no longer works, which is correct.
- Breaking change: added node_name/0 callback to Absinthe.Subscription.PubSub behaviour. To retain old behaviour, implement this callback to return Kernel.node/0.

[](#v1-4)v1.4

For changes pre-v1.5 see the v1.4 branch.

← Previous Page Upgrading to v1.5

Hex Package Hex Preview (current file) Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
