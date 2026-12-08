# 🕐 Timestamp Converter

Convert Unix timestamps to human dates and back — with automatic seconds-vs-milliseconds detection.

## What it does

Timestamp Converter works in both directions. Give it a Unix timestamp and
it shows you the moment it represents in your local time, in UTC, and in
ISO 8601 form. Give it a date and time and it gives you the Unix seconds
and milliseconds to use in code, a database, or an API call.

The annoying part of timestamp work is usually figuring out whether a
number is in seconds or milliseconds — guess wrong and your date lands in
1970 or the year 56000. This tool detects the unit for you (values at or
above one trillion are treated as milliseconds) and tells you which one it
detected, so there is no silent guessing.

## Features

- **Timestamp → Date** — paste seconds or milliseconds and get local time,
  UTC, ISO 8601, plus the value normalized to both Unix seconds and Unix
  milliseconds.
- **Date → Timestamp** — pick a date and time in a standard picker
  (interpreted in your local timezone) and get Unix seconds, Unix
  milliseconds, ISO 8601, and UTC back.
- **Automatic unit detection** — seconds vs. milliseconds is detected from
  the magnitude of the number, and the detected unit is displayed.
- **Now button** — fills in the current timestamp and converts it
  immediately. The page also runs it once on load, so you always open to
  a live example.
- **Copy button on every result row** — grab exactly the representation
  you need.
- **Enter key support** — press Enter in the timestamp field to convert.
- Invalid input gets a clear error message instead of a wrong date.

## How to use

**Timestamp → Date**

1. Paste a Unix timestamp into the field (seconds or milliseconds — it
   does not matter which).
2. Click **Convert**, or press **Enter**.
3. Read the rows: local time, UTC, ISO 8601, and the normalized seconds
   and milliseconds values. Click **Copy** on the one you need.
4. Click **Now** any time you need the current moment converted.

**Date → Timestamp**

1. Pick a date and time in the **Date & time** picker.
2. Click **Convert**.
3. Copy the Unix seconds or milliseconds value from the results.

## Example

Input:

```
1000000000
```

Detected unit: **seconds**. Results include:

- **ISO 8601:** `2001-09-09T01:46:40.000Z`
- **UTC:** Sun, 09 Sep 2001 01:46:40 GMT
- **Unix milliseconds:** `1000000000000`

(The local-time row shows the same moment in your own timezone.)

## Run it

This tool is **one self-contained `index.html` file**. There is nothing to
install and nothing to build:

- Download or clone this repo and open `index.html` in any modern browser.
- Or just double-click the file — it works from `file://` too.

It works **fully offline**, has **no dependencies**, and **no data ever
leaves your device**.

**Live demo:** https://sensicode99.github.io/timestamp-converter/

Project demos are also linked from the author's site:
https://sensicode99.com

## Tech note

Vanilla HTML, CSS, and JavaScript in a single file. Zero external assets —
no frameworks, no CDNs, no fonts, no trackers. Conversions use the
browser's built-in `Date`; unit detection compares the value's magnitude
against 10¹², the standard threshold between second- and
millisecond-scale timestamps.

## License

MIT — see [LICENSE](LICENSE).

Copyright (c) 2026 SensiCode99 — https://github.com/SensiCode99
