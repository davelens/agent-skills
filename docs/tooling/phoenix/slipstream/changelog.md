---
url: https://slipstream.hexdocs.pm/changelog.html
title: Changelog — Slipstream v1.3.0
words: 1706
---
Search documentation of Slipstream

Settings

View Source Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog, and this project adheres to Semantic Versioning.

[](#1-3-0-2026-10-26)1.3.0 - 2026-10-26

[](#added)Added

- Added an upgradetimeoutmsec configuration option which limits how long the connection waits for the server to respond to the WebSocket upgrade request (#88)
  
  - Previously a server which accepted the TCP connection but never responded to the upgrade request would cause the connection to wait forever.
  - The timeout defaults to ten seconds. When it elapses, the connection is closed and Slipstream.handledisconnect/2 is invoked with {:error, :upgrade_timeout}. Set the option to 0 to disable the timeout.

[](#fixed)Fixed

- Fixed a CaseClauseError crash in the connection process when the server sends a WebSocket close frame after the HTTP/1 request has completed (#86)
  
  - The error is now handled as a disconnect and passed to Slipstream.handledisconnect/2.

[](#1-2-2-2025-12-15)1.2.2 - 2025-12-15

[](#fixed-1)Fixed

- Added topic's join ref to pushed messages.
  
  - This fixes compatibility with Phoenix 1.8.3+.

[](#1-2-1-2025-12-08)1.2.1 - 2025-12-08

[](#fixed-2)Fixed

- Fixed sample code in c:Slipstream:init/1 (#77)
- Fixed struct update compatibility with Elixir 1.19+ (#82)

[](#1-2-0-2025-02-04)1.2.0 - 2025-02-04

[](#added-1)Added

- Added support for {:binary, binary()} types in the serializer encode callback for pushing binary WebSocket frames to the server.

[](#1-1-3-2024-12-04)1.1.3 - 2024-12-04

[](#fixed-3)Fixed

- Fixed callback return types to include {:noreply, newsocket} and {:noreply, newsocket, rest} (for returning timeouts or triggering handlecontinue/2 for example). These return types were always supported but not declared in the callback, so the dialyzer would complain if these values were returned.
  
  - Slipstream.handleconnect/1
  - Slipstream.handledisconnect/2
  - Slipstream.handlejoin/3
  - Slipstream.handlemessage/4
  - Slipstream.handlereply/3
  - Slipstream.handletopicclose/3
  - Slipstream.handleleave/2

[](#1-1-2-2024-09-26)1.1.2 - 2024-09-26

[](#added-2)Added

- Clarified and enhanced Slipstream.push/4 docs
- Clarified and enhanced Slipstream module docs around retries

[](#fixed-4)Fixed

- Fixed a type error on Elixir 1.17+ about an unknown .message key.

[](#1-1-1-2024-01-26)1.1.1 - 2024-01-26

[](#fixed-5)Fixed

- Added deserialization clauses to the default (de)serializer for binary broadcast messages.
  
  - Broadcasts like MyAppWeb.Endpoint.broadcast!(topic, event, {:binary, <<1, 2, 3>>}) improperly arrived as a message in Slipstream.handleinfo/2 prior to this fix.

[](#1-1-0-2023-06-12)1.1.0 - 2023-06-12

[](#added-3)Added

- Added configuration for a serializer module with the default module implementing Phoenix.Socket.V2.JSONSerializer (Phoenix's default serializer).
- Added support for sending and receiving binary data.

[](#changed)Changed

- The :json_parser key previously required a module that exported encode!/1 and decode/1. This key now requires a module that implements encode!/1 and decode!/1.
  
  - This was previously documented as requiring encode/1 but this was a typo in the documentation.
  - Note that many popular JSON parser/generator libraries share these function signatures (encode/1, encode!/1, decode/1 and decode!/1), so it is unlikely that you will need to make any changes in your code.

[](#1-0-4-2023-04-02)1.0.4 - 2023-04-02

[](#fixed-6)Fixed

- Added the joinref to the phxleave message.
  
  - This fixes compatibility with Phoenix 1.6.16+ when using Slipstream.leave/2.

[](#1-0-3-2023-03-06)1.0.3 - 2023-03-06

[](#fixed-7)Fixed

- nimble_options is now allowed at ~> 1.0 or ~> 0.1.
  
  - NimbleOptions' v1.0.0 release contains no breaking changes from the 0.x release series.

[](#1-0-2-2023-03-06)1.0.2 - 2023-03-06

[](#fixed-8)Fixed

- Fixed a memory growth issue that could occur when a socket failed to join a channel repeatedly.
  
  - Memory usage of the Slipstream.Connection process and the client process could grow sharply as the socket tried to rejoin the failed topic, with higher memory usage per retry and per unjoined topic.

[](#1-0-1-2022-06-22)1.0.1 - 2022-06-22

[](#fixed-9)Fixed

- Any Mint.TransportErrors received will now close the WebSocket connection

[](#1-0-0-2022-05-11)1.0.0 - 2022-05-11

This release represents stability in the API. There are no functional changes between this release and v0.8.5.

[](#0-8-5-2022-04-26)0.8.5 - 2022-04-26

[](#changed-1)Changed

- Widened compatibility with mintwebsocket to ~> 1.0 or ~> 0.2

[](#0-8-4-2022-02-17)0.8.4 - 2022-02-17

[](#fixed-10)Fixed

- Fixed compatibility with mintwebsocket v0.2.0

[](#0-8-3-2021-10-07)0.8.3 - 2021-10-07

[](#fixed-11)Fixed

- Fixed connection closing when Mint.HTTP.stream/2 returns errors
  
  - #42 thanks @parallel588!

[](#0-8-2-2021-10-01)0.8.2 - 2021-10-01

[](#changed-2)Changed

- Expanded dependency on :telemetry to allow ~> 1.0
  
  - #41 thanks @fhunleth!

[](#0-8-1-2021-07-06)0.8.1 - 2021-07-06

[](#fixed-12)Fixed

- Properly emit the channel-closed event when Mint.HTTP.stream/2 returns an error tuple about the connection being closed

[](#0-8-0-2021-07-01)0.8.0 - 2021-07-01

[](#changed-3)Changed

- Switched out :gun for Mint.WebSocket as the low-level websocket client

[](#removed)Removed

- Removed the :gunopenoptions key from configuration
  
  - Use the new :mint_opts key instead to configure TLS options

[](#added-4)Added

- Added the :mint_opts key to configuration for controlling the options passed to Mint.HTTP.connect/4
- Added the :extensions key to configuration for specifying Mint.WebSocket.Extension configuration passed to Mint.WebSocket.upgrade/4

[](#0-7-0-2021-06-21)0.7.0 - 2021-06-21

[](#added-5)Added

- Added Slipstream.handleleave/2
  
  - This is invoked when the server acknowledges that the client has left the topic
  - This was previously invoked as the more generic Slipstream.handletopicclose/3

[](#changed-4)Changed

- Topic leaves are now handled not in Slipstream.handletopicclose/3 but Slipstream.handleleave/2
  
  - this is a breaking change

In order to migrate existing code, change any implementations of Slipstream.handletopicclose/3 with the reason of :left from

```
def handle_topic_close(_topic, :left, socket)
```

To

```
def handle_leave(_topic, socket)
```

Note that this callback has a default behavior of performing a no-op.

[](#fixed-13)Fixed

- Failures to connect (via an :error return from Phoenix.Socket.connect/3) now correctly trigger a Slipstream.Events.ChannelConnectFailed event
  
  - when using the synchronous API, this will result in an error tuple with Slipstream.awaitconnect/2 in the format of {:error, {:connectfailure, %{respheaders: respheaders, statuscode: statuscode}}} where statuscode will be 403.
  - when using the module-based API, this will invoke the Slipstream.handledisconnect/2 callback with the same error tuple

[](#0-6-2-2021-03-01)0.6.2 - 2021-03-01

[](#fixed-14)Fixed

- awaitjoin!/2 and awaitleave!/2 have been changed to awaitjoin!/3 and awaitleave!/3 matching their intended usage
  
  - the topic parameter has been added which coincides with the API of awaitjoin/3 and awaitleave/3

[](#0-6-1-2021-02-27)0.6.1 - 2021-02-27

[](#fixed-15)Fixed

- Fixed dialyzer warnings arising from some code macro-injected by Slipstream.using/1
  
  - thanks @jjcarstens!

[](#0-6-0-2021-02-24)0.6.0 - 2021-02-24

[](#removed-1)Removed

- Removed dependency on Phoenix

[](#0-5-4-2021-02-22)0.5.4 - 2021-02-22

[](#fixed-16)Fixed

- Slipstream will now gracefully handle failures from :gun.open/3
  
  - errors will result in an invocation of a client's Slipstream.handledisconnect/2 callback (if the client is a module) or return an error tuple from await_connect/2 in the case of a synchronous client

[](#0-5-3-2021-02-11)0.5.3 - 2021-02-11

[](#changed-5)Changed

- Synchronous functions are now grouped under "Synchronous Functions" in the documentation

[](#0-5-2-2021-02-10)0.5.2 - 2021-02-10

[](#fixed-17)Fixed

- The timer reference for the heartbeat interval is now properly matched upon in the connection process
  
  - this fixes some behavior where the timer reference would not be canceled (with :timer.cancel/1) upon disconnection
  - this has not manifested itself as a bug as far as we are aware, but this fix should properly clean up the timer when it is no longer needed

[](#0-5-1-2021-02-08)0.5.1 - 2021-02-08

[](#added-6)Added

- Added an example guide on how to use GenServer operations for a client
- Added an example on using Slipstream to script interactions with remote Phoenix.Channels

[](#0-5-0-2021-02-07)0.5.0 - 2021-02-07

[](#added-7)Added

- Added Slipstream.Socket.update/3 which emulates Phoenix.LiveView.update/3
- Added an example on the rejoin-after-reconnect pattern for clients which dynamically join topics

[](#0-4-4-2021-02-07)0.4.4 - 2021-02-07

[](#fixed-18)Fixed

- Link to post-cutover-metrics image made absolute

[](#0-4-3-2021-02-07)0.4.3 - 2021-02-07

[](#added-8)Added

- Added examples to the documentation
  
  - "Graceful Startup" and "Repeater-style Client"
- Added a note about post-cutover performance changes after we (NFIBrokerage) cutover to Slipstream in our stack
  
  - This is a new section in the "Why :gun?" guide
- Added documentation on counting the number of Slipstream connection processes to Slipstream.ConnectionSupervisor

[](#0-4-2-2021-02-05)0.4.2 - 2021-02-05

[](#fixed-19)Fixed

- Added channel config to socket on Slipstream.connect/2 or Slipstream.connect!/2
  
  - this fixes an issue reconnecting when faking a connection through Slipstream.SocketTest.acceptconnect/1

[](#0-4-1-2021-02-04)0.4.1 - 2021-02-04

[](#fixed-20)Fixed

- Changed the default behavior of Slipstream.terminate/2 to disconnect gracefully with Slipstream.disconnect/1

[](#added-9)Added

- Added better documentation on the Slipstream.terminate/2 callback and how to disconnect in it to leave a connection gracefully

[](#0-4-0-2021-02-04)0.4.0 - 2021-02-04

[](#added-10)Added

- Added telemetry support for clients
  
  - see the telemetry guide for more details

[](#0-3-4-2021-02-04)0.3.4 - 2021-02-04

[](#fixed-21)Fixed

- Fixed spelling and grammar mistakes in the implementation guide

[](#0-3-3-2021-02-04)0.3.3 - 2021-02-04

[](#added-11)Added

- increased documentation around retry mechanisms
- added a page on the choice of :gun as the low-level webscket client

[](#0-3-2-2021-02-03)0.3.2 - 2021-02-03

[](#fixed-22)Fixed

- Fixed edge case where the remote server shutting down would not emit a ChannelClosed event
  
  - this and heartbeats caused the odd :gun_error atom from #12

[](#0-3-1-2021-02-03)0.3.1 - 2021-02-03

[](#fixed-23)Fixed

- The telemetry event for message handles in the connection process should now correctly publish the :events key, not the :event key
- The telemetry guide now correctly states that the :start_state key holds the connection state for handle-style events

[](#added-12)Added

- Published the connection state at the end of the message handle for handle-type telemetry events in the connection process
  
  - this is published in the :end_state key

[](#0-3-0-2021-02-03)0.3.0 - 2021-02-03

[](#added-13)Added

- :telemetry events are executed for each message handled by the Slipstream.Connection process
  
  - this should aide in debugging in scenarios in which one wants to see the full event history of a connection

[](#0-2-4-2021-02-02)0.2.4 - 2021-02-02

[](#fixed-24)Fixed

- Emit ChannelClosed event on HTTP close from remote websocket server
  
  - See #11

[](#0-2-3-2021-02-02)0.2.3 - 2021-02-02

[](#changed-6)Changed

- docs: the main page now shows the Slipstream module
  
  - frankly, I just want people to see the Basic Usage section as soon as possible so they get a taste for the library

[](#0-2-2-2021-02-01)0.2.2 - 2021-02-01

[](#fixed-25)Fixed

- The connection now properly disconnects when the server's heartbeat replies timeout with requests
  
  - disconnects for this reason will send have :heartbeattimeout as the reason referenced in Slipstream.handledisconnect/2

[](#0-2-1-2021-02-01)0.2.1 - 2021-02-01

[](#fixed-26)Fixed

- Connection now correctly emits ChannelClosed events for :gun events which occur when a service's network access is terminated

[](#0-2-0-2021-02-01)0.2.0 - 2021-02-01

[](#added-14)Added

- Added a testing framework Slipstream.SocketTest

[](#0-1-4-2021-01-31)0.1.4 - 2021-01-31

[](#fixed-27)Fixed

- Published license to hex

[](#0-1-3-2021-01-30)0.1.3 - 2021-01-30

[](#changed-7)Changed

- Widened dependency on :gun from ~> 1.3 to ~> 1.0
  
  - as far as I can tell, there aren't any real changes to the websocket interface, so any of these versions should be OK

[](#0-1-2-2021-01-30)0.1.2 - 2021-01-30

[](#added-15)Added

- More documentation
  
  - including a Basic Usage section with a minimalistic example

[](#0-1-1-2021-01-30)0.1.1 - 2021-01-30

[](#removed-2)Removed

- Removed direct dependency on :telemetry
  
  - see #4

[](#0-1-0-2021-01-30)0.1.0 - 2021-01-30

[](#added-16)Added

- Initial implementation and initial publish

[](#0-0-0-2021-01-22)0.0.0 - 2021-01-22

[](#added-17)Added

- This project was generated by Gaas

← Previous Page API Reference

Next Page → Telemetry

Hex Package Hex Preview (current file) Search HexDocs

Built using ExDoc (v0.34.2) for the Elixir programming language
