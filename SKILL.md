---
name: everything-search
description: "Instant file/folder search on this Windows machine via the Everything SDK (Everything64.dll through ctypes). Use for ANY request to find, locate, or list files or folders by name, extension, size, date, path, or duplicates (e.g. 找檔案, 哪裡有, 昨天下載的, 最大的影片, where is X, find all *.log) — prefer it over Glob, find, Get-ChildItem -Recurse or dir /s when the search is outside the current project or spans whole drives. Not for searching file contents."
---

# Everything Search

Search files and folders on Windows instantly by calling the Everything SDK DLL directly via ctypes — no MCP server, no recursive disk scan. **165s recursive scan → ~1s.**

It searches names/paths only (Everything's index), not file contents. For text inside files in a project, use Grep.

## Paging

Each call returns 10 results by default, because long listings fill the context.

- `-n` / `--max-results`: raise it when the task needs the full list, and redirect the output to a file instead of printing it
- `-o` / `--offset`: page 1 = 0, page 2 = 10, …
- The output shows `Found X of TOTAL`; tell the user the total when you show only part of it

## Usage

Run with the Bash tool (works the same from PowerShell). If the skill is installed elsewhere (e.g. a project's `.claude/skills/`), adjust the path:

```bash
python "~/.claude/skills/everything-search/scripts/everything_search.py" "QUERY" [-n 10] [-o 0] [-s SORT] [--json]
```

Examples:

```bash
# Basic
python "~/.claude/skills/everything-search/scripts/everything_search.py" "config.yaml" -n 10

# Page 2 (results 11-20)
python "~/.claude/skills/everything-search/scripts/everything_search.py" "config.yaml" -n 10 -o 10

# Python files modified today, newest first
python "~/.claude/skills/everything-search/scripts/everything_search.py" "ext:py dm:today" -n 5 -s modified-desc

# Biggest videos on C:
python "~/.claude/skills/everything-search/scripts/everything_search.py" "path:C:\ size:>500mb ext:mp4|mkv|avi|mov" -n 10 -s size-desc

# JSON (path, filename, extension, size, created, modified, accessed, attributes, run_count)
python "~/.claude/skills/everything-search/scripts/everything_search.py" "test" -n 10 --json
```

Other flags: `--match-path`, `--case`, `--whole-word`, `--regex` (same as the `path:`, `case:`, `ww:`, `regex:` modifiers in the query).

Quoting: wrap the whole query in double quotes for Bash. If the query itself contains `"` (e.g. `path:"My Documents"`), wrap it in single quotes instead: `'path:"My Documents"\ invoice'`. Chinese and other non-ASCII queries work; output is forced to UTF-8.

## Search Syntax (Everything SDK — full power)

### Basic Operators
- Space = AND, `|` = OR, `!` = NOT
- `"exact phrase"` for phrases
- `*` wildcard, `?` single char

### Functions
- **Size:** `size:>100mb`, `size:<1kb`, `size:1..10mb`
- **Date:** `datemodified:today`, `dm:2024-01-01`, `datecreated:yesterday`
- **Type:** `ext:py`, `ext:py|js|ts`, `type:Folder`
- **Path:** `path:C:\Projects`, `nosubfolders:C:\Temp`
- **Name:** `startwith:config`, `endwith:.log`
- **Duplicates:** `sizedupe`, `dmdupe`, `namepartdupe`
- **Folders:** `child:readme.txt`, `empty`

### Modifiers
- `case:`, `nocase:` — case sensitivity
- `file:`, `folder:` — file or folder only
- `path:`, `nopath:` — match full path or filename
- `regex:`, `noregex:` — regex mode
- `wholeword:`, `ww:` — whole words only

### Sort Options (`-s` / `--sort`)
- `name` / `name-desc` (1 / 2)
- `path` / `path-desc` (3 / 4)
- `size` / `size-desc` (5 / 6)
- `created` / `created-desc` (11 / 12)
- `modified` / `modified-desc` (13 / 14)
- Any other raw SDK sort number also works (e.g. `22` = recently changed, newest first)

## Translating requests into queries

- File names here may be Chinese or English. Search the user's own word together with its likely translation: `發票|invoice ext:xlsx|xls`.
- `|` is a plain character in a query; do not escape it.
- Match the date range the user asked for. "The last 7 days" is not the same range as `thisweek`; when no keyword fits, give an explicit date such as `dm:>=2026-12-16`.

## ⚠️ Slow Queries (date created / unindexed properties)

By default Everything indexes **date modified** but not **date created**. A bare `dc:` / `datecreated:` query (or `-s created-desc` on a big result set) makes Everything read every file's metadata from disk (network shares included) and can hang for minutes.

- Always pre-filter `dc:` with an indexed term: `dm:>=2026-10-27 dc:2026-10-27` (a file created on day X was modified on or after X) → ~2s
- Prefer `-s modified-desc` over `created-desc` unless the result set is already small
- Add a timeout when unsure: `timeout 30 python ...`
- "New files on day X" returns tens of thousands of cache/log files; exclude noise:
  `'file: dm:>=X dc:X !AppData\ !gecko-profile\ !C:\Windows\ !C:\ProgramData\ !$RECYCLE.BIN\ !\.git\ !node_modules\ !__pycache__\ !C:\Program'`

## Troubleshooting

- **"Cannot load Everything SDK DLL"** — The DLL is looked up in this order: `$EVERYTHING_SDK_PATH` → `scripts/Everything64.dll` (next to the script). Get the DLL from the Everything SDK: https://www.voidtools.com/support/everything/sdk/
- **"IPC failed"** — Everything is not running. Check `sc query Everything` (should be RUNNING) or start Everything.exe
- **Empty results** — The drive may not be indexed. Everything → Tools → Options → Folders/NTFS → add the drive
- **Odd regex results** — The script converts `/` to `\` in the query, so avoid forward slashes in `regex:` patterns
