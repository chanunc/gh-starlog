# gh-starlog

A [`gh` CLI extension](https://cli.github.com/manual/gh_extension) that lists your starred repos ordered by when you starred them — the view GitHub's web UI doesn't give you.

## Install

From inside this directory:

```bash
gh extension install .
```

## Usage

```bash
gh starlog              # 10 newest stars (table)
gh starlog -n 25        # 25 newest
gh starlog --asc -n 5   # 5 oldest
gh starlog --all        # every starred repo
gh starlog --json -n 5  # JSON for piping into jq
```

## Options

| Flag | Default | Description |
|---|---|---|
| `-n N`, `--limit N` | 10 | Rows to show (max 100 without `--all`) |
| `--asc` | off | Oldest first |
| `--all` | off | Fetch every starred repo (paginates) |
| `--json` | off | Raw JSON instead of a table |
| `-h`, `--help` | — | Show help |

## How it works

Single `gh api graphql` call against `viewer.starredRepositories` with `orderBy: {field: STARRED_AT, direction: DESC|ASC}`. Auth is inherited from `gh auth`. No tokens, no config.

## Uninstall

```bash
gh extension remove starlog
```
