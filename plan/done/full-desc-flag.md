# Plan: Add `--full-desc` flag to show full descriptions

Add an opt-in flag to `gh-starlog` that prints the complete repo/list
description in table output instead of the current 60-character truncation.

## Overview

This document covers:

- **Context** — why the flag is needed and why it's alignment-safe.
- **Changes** — the four edits in `gh-starlog` (flag var, arg parse, usage
  text, three jq table builders) plus the `README.md` update.
- **Files** — what gets touched.
- **Verification** — commands to confirm the flag works and the default is
  unchanged.

## Context

All table views in `gh-starlog` truncate the repo/list description to 60
characters (`.[0:60]`) so the `DESCRIPTION` column stays readable. The user
wants an opt-in flag to print the **entire** description untruncated. Because
`DESCRIPTION` is always the last column in every table, long text simply
extends to the right with no alignment impact (the `render_table` awk renderer
already leaves the last visible column unpadded).

The flag is named `--full-desc` (boolean, default off; truncate as today).

## Changes — all in `gh-starlog`

1. **Flag variable** — add `full_desc=0` alongside the other option vars
   (near `search_query=""`, ~line 49).

2. **Arg parsing** — in the `while` loop (~line 51-64) add:
   `--full-desc) full_desc=1; shift ;;`

3. **Usage text** — add a `--full-desc` entry to the `usage()` heredoc options
   list, noting it shows the complete description instead of the 60-char
   truncation.

4. **Apply in the three jq table builders.** Each currently hard-codes
   `.[0:60]`. Pass the flag into jq with `--argjson full "$full_desc"` and make
   the truncation conditional. Pattern:
   `((.description // "") | if $full then . else .[0:60] end)`

   - `format_default_table` (~line 92): description cell.
   - `format_list_table` (~line 105): description cell.
   - `cmd_lists`, the `name`-sort branch (~line 206): `(.description | .[0:60])`
     → conditional form. (The `updated`/`added` branches show no description
     column, so they need no change.)

   `--json` output is unaffected — it already emits the full untruncated
   `description` field.

## Files

- `gh-starlog` — flag var, arg parse, usage text, three jq expressions.
- `README.md` — add `--full-desc` row to the Options table and a usage example
  (e.g. `gh starlog --full-desc`); it pairs naturally with `--search`/`--all`.

## Verification

```bash
bash -n gh-starlog                       # syntax
./gh-starlog -n 3                        # default: descriptions cut at 60
./gh-starlog --full-desc -n 3            # full descriptions printed
./gh-starlog lists --full-desc           # full desc in lists (name sort)
./gh-starlog list <slug> --full-desc -n 3
./gh-starlog --json -n 1 | jq '.[0].description'   # unchanged full text
```

Confirm: with `--full-desc`, descriptions exceeding 60 chars show in full;
without it, output is identical to today (truncated). Combined flags
(`--full-desc --search foo`) still work.
