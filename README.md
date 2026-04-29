# Snowflake Editor

A small, dependency-free HTML tool for inspecting and editing snowflake-style IDs.

Open `index.html` in a browser and edit any value: the Snowflake BigInt, timestamp, UTC date, machine ID, sequence, full bit array, and individual bit sections stay synchronized.

## Features

- Single-file HTML/CSS/JavaScript app
- No build step and no external libraries
- Configurable timestamp, machine ID, and sequence bit sizes
- Optional leading unsigned/positive bit
- 64-bit total indicator
- UTC timestamp/date handling
- Editable full bit array
- Editable per-section bit arrays
- Copy buttons for each field
- “Now” button for setting the timestamp to the current UTC time

## Usage

Clone or download the repo, then open:

```text
index.html
```

No server is required.

## Snowflake Layout

The generated ID is composed in this order:

```text
[positive bit?][timestamp][machine id][sequence]
```

Timestamp values are stored as milliseconds after the configured epoch.

## Notes

- Date inputs are treated as UTC, even though browsers render native date pickers without an explicit timezone.
- The app is intended as a simple local utility, not a packaged library.
