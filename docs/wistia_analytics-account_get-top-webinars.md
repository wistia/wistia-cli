## wistia analytics-account get-top-webinars

Show Account Top Webinars

### Synopsis

Rank the account's webinars by a chosen metric. Returns the top webinars
with their lifetime registration, attendance and on-demand analytics,
answering questions like "which of my webinars had the most
registrations?" in a single request.

`start_date` and `end_date` select which webinars are ranked: webinars
that ended in the range, plus webinars that have not ended and are
scheduled to start in it. They do not limit the metrics, which cover each
webinar's whole lifetime. When omitted, the last 730 days are used.

Optionally pass `hashed_ids` to rank a specific set of webinars instead;
the dates are then ignored for selection.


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
wistia analytics-account get-top-webinars [flags]
```

### Examples

```
  wistia analytics-account get-top-webinars
```

### Options

```
  -e, --end-date string          Include webinars that ended (or, if not ended, are scheduled to start) before this date, in ISO 8601 format (YYYY-MM-DD). Must be on or after 'start_date' and no more than 730 days after it. Defaults to tomorrow (UTC), so webinars ending today are included; pass a later date to include upcoming webinars.
      --hashed-ids stringArray   Rank these specific webinars' hashed IDs instead of every webinar in the date range.
  -h, --help                     help for get-top-webinars
  -p, --per-page int             Number of webinars to return. Defaults to the number of hashed_ids requested, or 10 when hashed_ids is not given.
      --sort-by string           The metric to rank webinars by. (options: registrations, attendance, registration_rate, attendance_rate, impressions, media_plays) (default "registrations")
      --sort-direction string    The sort direction. (options: asc, desc) (default "desc")
      --start-date string        Include webinars that ended (or, if not ended, are scheduled to start) on or after this date, in ISO 8601 format (YYYY-MM-DD). Must be no more than 730 days before 'end_date'. Defaults to 730 days before 'end_date'.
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

* `wistia analytics-account get-top-webinars --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `wistia analytics-account get-top-webinars --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
