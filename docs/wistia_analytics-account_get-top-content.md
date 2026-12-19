## wistia analytics-account get-top-content

Show Account Top Content

### Synopsis

Rank the account's content by a chosen metric over a date range. Returns the top
media, channels, or folders (controlled by `group_by`) with their analytics,
answering questions like "what were my most-played videos last month?".

Optionally pass `hashed_ids` to scope the ranking to a specific set of media
instead of the whole account — useful for fetching analytics for a known list
of videos, still sorted by `sort_by`.

The date range between `start_date` and `end_date` must not exceed 2 years.


## Requires api token with one of the following permissions
```
Read detailed stats
```

Tokens with the "Act with a team member's permissions" permission
(`all:delegate_to_contact_permissions` scope) can also be used. Requests
made with such a token are authorized using the permissions of the
contact assigned to the token.

An [expiring access token](https://docs.wistia.com/reference/post_expiring-token)
created with the `all:delegate_to_contact_permissions` scope and an
`account` authorization granting the `view-stats` permission can also
be used.

```
wistia analytics-account get-top-content [flags]
```

### Examples

```
  wistia analytics-account get-top-content --start-date 2025-12-19 --end-date 2024-11-20
```

### Options

```
  -e, --end-date string          End date for the analytics period in ISO 8601 format (YYYY-MM-DD). Exclusive — the range ends before the beginning of this date. Must be on or after 'start_date' and no more than 730 days after it. [required]
  -g, --group-by string          The type of content to rank. (options: media, channel, project) (default "media")
      --hashed-ids stringArray   Scope the ranking to these specific media's hashed IDs, rather than the whole account. Only valid with group_by=media.
  -h, --help                     help for get-top-content
  -m, --media-type string        Rank only media of this type. Only valid with group_by=media. With hashed_ids, media of other types are left out. (options: Video, Audio)
  -p, --per-page int             Number of results to return. Defaults to the number of hashed_ids requested, or 10 when hashed_ids is not given.
      --sort-by string           The metric to rank content by. (options: plays, loads, play_rate, engagement_rate, played_time, unique_visitors) (default "plays")
      --sort-direction string    The sort direction. (options: asc, desc) (default "desc")
      --start-date string        Start date for the analytics period in ISO 8601 format (YYYY-MM-DD). Inclusive — the range starts at the beginning of this date. Must be no more than 730 days before 'end_date'. [required]
```

### Options inherited from parent commands

```
      --agent-mode             Enable structured errors and default TOON output for AI coding agents. Automatically enabled when a known agent environment is detected (CLAUDECODE, CURSOR_AGENT, etc.). Use --agent-mode=false to disable.
      --bearer-auth string     HTTP Bearer
      --color string           Control colored output: auto (color when output is a TTY), always, or never. Respects NO_COLOR and FORCE_COLOR env vars. (default "auto")
  -d, --debug                  Log request and response diagnostics to stderr
      --dry-run                Preview API requests without sending them (no network, no OS keychain). Human preview on stderr; with -o json or --jq, one JSON object per request on stdout. Local mutation commands (auth login, auth logout and configure) make no request: they skip prompts and writes and report a no-op (stderr, or one JSON object on stdout in the machine form)
  -H, --header stringArray     Set a custom HTTP request header (format: "Key: Value"). Can be specified multiple times.
      --include-headers        Include HTTP response headers in the output
      --interactive            Prompt for missing inputs and open guided configure/auth forms (forms fall back to line prompts on stdin off-TTY) (default true)
  -q, --jq string              Filter and transform output using a jq expression (e.g., '.name', '.items[] | .id')
      --no-interactive         Disable all interactive features (auto-prompting, explorer auto-launch, TUI forms)
      --no-keyring             Never read or write the OS keychain; store secrets in the config file instead (env: WISTIA_CLI_NO_KEYRING)
  -o, --output-format string   Specify the output format. Options: pretty, json, yaml, table, toon. (default "pretty")
      --raw-output             Write --jq string results as raw text instead of JSON strings (like jq -r); non-string results stay JSON
      --server string          Select a server by index (for indexed servers) or name (for named servers)
      --server-url string      Override the default server URL
      --timeout string         HTTP request timeout (e.g., 30s, 5m, 100ms)
      --usage                  Print the CLI Usage schema in KDL format
```

### SEE ALSO

* [wistia analytics-account](wistia_analytics-account.md)	 - Operations for analytics-account

### Machine interface

* `wistia analytics-account get-top-content --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `wistia analytics-account get-top-content --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
