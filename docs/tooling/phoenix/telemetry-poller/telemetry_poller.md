---
url: https://telemetry-poller.hexdocs.pm/telemetry_poller.html
title: telemetry_poller — telemetry_poller v1.3.0
words: 215
---
Search documentation of telemetry\_poller

Settings

telemetry\poller (telemetry\poller v1.3.0)

View Source

[](#summary)Summary

Types

init\delay/0

measurement/0

option/0

options/0

period/0

state/0

t/0

Functions

child\spec(Opts)

code\change(OldVsn, State, Extra)

handle\call(Request, From, State)

handle\cast(Msg, State)

handle\info(\, State)

init(Args)

list\measurements(Poller)

start\link(Opts)

terminate(Reason, State)

[](#types)Types

[](#t:init_delay/0)

init\_delay/0

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L342)

```
-type init_delay() :: non_neg_integer().
```

[](#t:measurement/0)

measurement/0

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L326)

```
-type measurement() ::
          memory | total_run_queue_lengths | system_counts | persistent_term |
          {process_info, [{name, atom()} | {event, [atom()]} | {keys, [atom()]}]} |
          {module(), atom(), list()}.
```

[](#t:option/0)

option/0

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L317)

```
-type option() ::
          {name, atom() | gen_server:server_name()} |
          {period, period()} |
          {init_delay, init_delay()} |
          {measurements, [measurement()]}.
```

[](#t:options/0)

options/0

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L312)

```
-type options() :: [option()].
```

[](#t:period/0)

period/0

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L337)

```
-type period() :: pos_integer().
```

[](#t:state/0)

state/0

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L344)

```
-type state() :: #{measurements => [measurement()], period => period()}.
```

[](#t:t/0)

t/0

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L307)

```
-type t() :: gen_server:server_ref().
```

[](#functions)Functions

[](#child_spec/1)

child\_spec(Opts)

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L388)

```
-spec child_spec(options()) -> supervisor:child_spec().
```

[](#code_change/3)

code\_change(OldVsn, State, Extra)

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L505)

[](#handle_call/3)

handle\_call(Request, From, State)

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L485)

[](#handle_cast/2)

handle\_cast(Msg, State)

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L491)

[](#handle_info/2)

handle\info(\, State)

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L494)

[](#init/1)

init(Args)

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L379)

```
-spec init(map()) -> {ok, state()}.
```

[](#list_measurements/1)

list\_measurements(Poller)

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L374)

```
-spec list_measurements(t()) -> [measurement()].
```

[](#start_link/1)

start\_link(Opts)

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L361)

```
-spec start_link(options()) -> gen_server:start_ret().
```

[](#terminate/2)

terminate(Reason, State)

[](https://github.com/beam-telemetry/telemetrypoller/blob/v1.3.0/src/telemetrypoller.erl#L502)

Hex Package Hex Preview Search HexDocs Download ePub version

Built using ExDoc (v0.38.2) for the Erlang programming language
