# gh-starlog

A [`gh` CLI extension](https://cli.github.com/manual/gh_extension) for browsing your GitHub stars from the terminal: starred repos by date, your star **lists** (collections), and the repos inside any list — including views the GitHub web UI doesn't give you.

## Install

From inside this directory:

```bash
gh extension install .
```

## Usage

```bash
gh starlog                        # 10 newest stars (table)
gh starlog -n 25                  # 25 newest
gh starlog --asc -n 5             # 5 oldest
gh starlog --all                  # every starred repo
gh starlog --json -n 5            # JSON for piping into jq
gh starlog --sort=pushed -n 10    # most-recently-pushed of your last 100 stars
gh starlog --sort=updated --all   # all stars, sorted by repo last-update
gh starlog --search "cli rust"    # stars whose name/desc match BOTH terms
gh starlog -q rust --all          # every matching star (not just top N)
gh starlog --full-desc            # show complete descriptions in the table

gh starlog lists                  # all your star lists (a→z by name)
gh starlog lists --sort=updated   # most recently updated list first
gh starlog lists --sort=added     # most recently had a repo added first
gh starlog lists --asc            # z→a (or oldest-first with a date sort)
gh starlog lists --json
gh starlog lists --search dev     # only lists whose name/desc match "dev"

gh starlog list dev-game          # repos in "dev-game", newest-starred first
gh starlog list "Dev - Game"      # same — display name also works
gh starlog list ai-coding -n 5 --sort=updated
gh starlog list tool-ai --all --json
gh starlog list tool-dev -q git   # repos in "tool-dev" matching "git"
gh starlog list dev-game --refresh   # rebuild the star-date cache first
```

## Options

| Flag | Default | Description |
|---|---|---|
| `-n N`, `--limit N` | 10 | Rows to show (max 100 without `--all`) |
| `--asc` | off | Oldest first |
| `--all` | off | Fetch every row (paginates) |
| `--json` | off | Raw JSON instead of a table |
| `--full-desc` | off | Show complete descriptions in table output instead of truncating them to 60 characters. |
| `--refresh` | off | Rebuild the cached star-date map used by `list` (see [Star dates in `list`](#star-dates-in-list)). |
| `--sort FIELD` | `starred` (default cmd & `list`) / `name` (`lists`) | Default cmd & `list`: `starred`, `pushed` (last commit), `updated` (any change). `lists`: `name`, `updated` (list metadata change), `added` (last repo added). |
| `-q`, `--search QUERY` | off | Keep only rows matching **all** whitespace-separated terms (case-insensitive substring) against owner/name + description. Works on every subcommand. |
| `-h`, `--help` | — | Show help |

## Subcommands

- `gh starlog` — list starred repos, sorted by star date by default.
- `gh starlog lists` — list your star lists with slug, repo count, name, and description.
- `gh starlog list <slug|name>` — list repos in a star list, with a `STARRED` column and sorted by star date (newest first) by default. Accepts the slug (e.g. `dev-game`) or display name (e.g. `"Dev - Game"`); name match is case-insensitive. If a name matches multiple lists, the script prints the candidate slugs and exits.

## Notes on `--sort`

The GitHub GraphQL API only orders `starredRepositories` by `STARRED_AT`. `--sort=pushed` and `--sort=updated` re-order client-side. Without `--all`, the script fetches the most-recently-starred 100 then re-sorts that window — useful for "of my recent stars, which are most active?" Pass `--all` to sort the full set.

## Star dates in `list`

`list` shows a `STARRED` column and sorts by it by default. GitHub exposes your star *timestamp* only on the full star feed — there is no per-repo "when did I star this" field — so `list` joins its repos against your entire star set. That set is fetched once and cached at `${XDG_CACHE_HOME:-~/.cache}/gh-starlog/starmap.json` for ~12h, so the first `list` of the session pays a few seconds to build it and the rest are instant. Star dates of already-starred repos never change, so the cache is safe; pass `--refresh` to rebuild it after starring something new (or after switching `gh` accounts).

## Notes on `--search`

`-q`/`--search` filters client-side (GitHub's GraphQL has no text search over stars). The query is split on whitespace; a row is kept only if **every** term appears (case-insensitive substring) somewhere in `owner/name` or the **full** description — so the match can be on text the table truncates.

Unlike `--sort`, `--search` always scans your **entire** star set (it auto-paginates), so results are complete regardless of how many you've starred. `-n`/`--limit` still caps how many *matches* are displayed (default 10) and a `note:` reports the total found; pass `--all` to print every match. For `list <slug|name>` the search runs over that list's repos; for `lists` it filters your collections by their name/description.

## Clickable repo links

In table output, the `REPO` column (`owner/repo`) is a terminal hyperlink (OSC 8) to the repo's full GitHub URL — click/⌘-click it in a supporting terminal (iTerm2, modern Terminal.app, WezTerm, etc.) to open it. Links are emitted only when output is a TTY; piping or redirecting yields a plain table, and `--json` always includes the raw `url` field.

## How it works

Mostly `gh api graphql` calls — no scraping, no extra deps beyond `gh`, `jq`, and `awk`.

- Stars: `viewer.starredRepositories` with `orderBy: STARRED_AT`.
- Lists: `viewer.lists` (a real GraphQL field — despite older docs claiming otherwise).
- List contents: `node(id: <UserList id>) { ... on UserList { items } }`, paginated.
- Star dates for `list`: the REST `GET /user/starred` endpoint with the `star+json` media type (the only API that returns `starred_at`). Pages are fetched a few at a time — serial pagination over thousands of stars is slow, and firing every page at once trips GitHub's secondary rate limit — with a serial retry of any throttled page, then cached (see [Star dates in `list`](#star-dates-in-list)).

Auth inherits from `gh auth`. No tokens, no config.

## Uninstall

```bash
gh extension remove starlog
```
