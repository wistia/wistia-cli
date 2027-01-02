## wistia analytics-media

Operations for analytics-media

### Synopsis

Operations for analytics-media

```
wistia analytics-media [flags]
```

### Options

```
  -h, --help   help for analytics-media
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

* [wistia](wistia.md)	 - Data API: Wistia Data API
* [wistia analytics-media get](wistia_analytics-media_get.md)	 - Show Media Analytics
* [wistia analytics-media get-audience](wistia_analytics-media_get-audience.md)	 - Show Media Audience
* [wistia analytics-media get-conversions](wistia_analytics-media_get-conversions.md)	 - Show Media Form Conversions
* [wistia analytics-media get-embed-locations](wistia_analytics-media_get-embed-locations.md)	 - Show Media Embed Locations
* [wistia analytics-media get-embed-locations-timeseries](wistia_analytics-media_get-embed-locations-timeseries.md)	 - Show Media Embed Locations Timeseries
* [wistia analytics-media get-languages](wistia_analytics-media_get-languages.md)	 - Show Media Languages
* [wistia analytics-media get-reaction-moments](wistia_analytics-media_get-reaction-moments.md)	 - Show Media Reaction Moments
* [wistia analytics-media get-reactions](wistia_analytics-media_get-reactions.md)	 - Show Media Reactions
* [wistia analytics-media get-timeseries](wistia_analytics-media_get-timeseries.md)	 - Show Media Analytics Timeseries
* [wistia analytics-media get-traffic](wistia_analytics-media_get-traffic.md)	 - Show Media Traffic Breakdown

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
