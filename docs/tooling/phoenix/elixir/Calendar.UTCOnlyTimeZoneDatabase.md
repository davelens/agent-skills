# `Calendar.UTCOnlyTimeZoneDatabase`
[🔗](https://github.com/elixir-lang/elixir/blob/v1.20.5/lib/elixir/lib/calendar/time_zone_database.ex#L80)

Built-in time zone database that works only in the `Etc/UTC` timezone.

For all other time zones, it returns `{:error, :utc_only_time_zone_database}`.

---

*Consult [api-reference.md](api-reference.md) for complete listing*
