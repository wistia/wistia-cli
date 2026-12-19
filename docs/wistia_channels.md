## wistia channels

Operations for channels

### Synopsis

Operations for channels

```
wistia channels [flags]
```

### Options

```
  -h, --help   help for channels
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
* [wistia channels channel-episodes](wistia_channels_channel-episodes.md)	 - Operations for channel-episodes
* [wistia channels create](wistia_channels_create.md)	 - Create Channel
* [wistia channels delete](wistia_channels_delete.md)	 - Delete Channel
* [wistia channels get](wistia_channels_get.md)	 - Show Channel
* [wistia channels get-customizations](wistia_channels_get-customizations.md)	 - Show Channel Customizations
* [wistia channels get-embed-code](wistia_channels_get-embed-code.md)	 - Show Channel Embed Code
* [wistia channels list](wistia_channels_list.md)	 - List Channels
* [wistia channels update](wistia_channels_update.md)	 - Update Channel
* [wistia channels update-customizations](wistia_channels_update-customizations.md)	 - Update Channel Customizations

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
