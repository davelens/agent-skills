---
url: https://telemetry-poller.hexdocs.pm/changelog.html
title: Changelog — telemetry_poller v1.3.0
words: 566
---
Search documentation of telemetry\_poller

Settings

Changelog

View Source

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog, and this project adheres to Semantic Versioning.

[](#1-3-0)1.3.0

[](#added)Added

- Add atomlimit, processlimit, and portlimit measurements to the [vm, systemcounts] event. (#79)

[](#1-2-0)1.2.0

[](#added-1)Added

- Support persistent_term measurements.
- Require Erlang/OTP 24+.

[](#1-1-0)1.1.0

[](#added-2)Added

- Add the init_delay configuration option. (#70)

[](#1-0-0)1.0.0

This release marks stability of the API. The library now requires Telemetry ~&gt; 1.0.

[](#fixed)Fixed

- Fix disabling the default poller via application environment.

[](#changed)Changed

- Drop support for OTP 20.

[](#0-5-1)0.5.1

[](#added-3)Added

- Support {:global, atom()} and {:via, module(), term()} names for the poller process.

[](#0-5-0)0.5.0

[](#added-4)Added

- system_counts measurement

[](#0-4-1)0.4.1

[](#changed-1)Changed

- Improve docs
- No longer add a default name to telemetry processes

[](#0-4-0)0.4.0

Telemetry Poller has been rewritten in Erlang so it can be used by the overall Erlang community. Therefore, the Telemetry.Poller module must now be accessed as telemetrypoller. A new processinfo measurement has also been added and the vm_measurements and measurements keys have been merged into a single measurements key for simplicity.

[](#added-5)Added

- :process_info measurement

[](#changed-2)Changed

- vm_measurements and measurements have been merged into measurements
- Telemetry.Poller has been rewritten to telemetry_poller

[](#0-3-0)0.3.0

This release marks the upgrade to Telemetry 0.4.0. This means that Poller measurements can emit a map of values now instead of a single one, making it less "noisy" when it comes to number of emitted events.

All specific memory measurements have been replaced with a single :memory measurement sending all the values that were emitted by old measurements at once.

:runqueuelengths VM measurement has been removed for now, as we believe that as detailed data as it provided is not necessary to effectively debug the system. :totalrunqueue_lengths VM measurement has been changed so that it reports a :total length of run queues, length of :cpu run queues (including dirty CPU run queue), and length of (dirty) :io run queue.

[](#added-6)Added

- :memory VM measurement reporting all the data returned by :erlang.memory/0 call.

[](#changed-3)Changed

- :totalrunqueue_lengths VM measurement is reporting a :total, :cpu and :io run queue lengths now. See documentation for more details.

[](#removed)Removed

- :totalmemory, :atommemory, :atomusedmemory, :processesmemory, :processesusedmemory, :binarymemory, :etsmemory, :codememory and :system_memory VM measurements have been removed. Please use the :memory measurement now instead.

[](#0-2-0)0.2.0

[](#added-7)Added

- Added :totalrunqueuelengths and :runqueue_lengths memory measurements;

[](#changed-4)Changed

- :totalrunqueue_lengths is now included in the set of default VM measurements;
- A default Poller process, with a default set of VM measurements, is started when :telemetry_poller application starts (configurable via :telemetry.poller, :default application environment).
- VM measurements are now provided to Poller's :vm_measurements option. Passing atom :default to this option makes the Poller use a default set of VM measurements;
- Telemetry has been upgraded to version 0.3, meaning that VM measurements now use this version to emit the events.

[](#removed-1)Removed

- Telemetry.Poller.vmmeasurements/0 function has been removed in favor of :vmmeasurements option.

[](#fixed-1)Fixed

- Fixed the type definition of Telemetry.Poller.measurement/0 type - no Dialyzer warnings are emitted when running it on the project.

[](#0-1-0)0.1.0

[](#added-8)Added

- The Poller process periodically invoking registered functions which emit Telemetry events. It supports VM memory measurements and custom measurements provided as MFAs.

← Previous Page telemetry\_poller

Next Page → LICENSE

Hex Package Hex Preview (current file) Search HexDocs Download ePub version

Built using ExDoc (v0.38.2) for the Erlang programming language
