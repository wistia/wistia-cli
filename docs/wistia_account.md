## wistia account

Operations for account

### Synopsis

Operations for account

```
wistia account [flags]
```

### Options

```
  -h, --help   help for account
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
* [wistia account get](wistia_account_get.md)	 - Get Current Account
* [wistia account get-brand-kit-colors](wistia_account_get-brand-kit-colors.md)	 - Get Brand Kit Colors
* [wistia account get-brand-preload](wistia_account_get-brand-preload.md)	 - Get Brand Preload
* [wistia account get-credit-balance](wistia_account_get-credit-balance.md)	 - Get Credit Balance
* [wistia account get-invoice](wistia_account_get-invoice.md)	 - Get Account Invoice
* [wistia account get-plan](wistia_account_get-plan.md)	 - Get Account Plan
* [wistia account get-token-details](wistia_account_get-token-details.md)	 - Get Current Token
* [wistia account get-transcript-settings](wistia_account_get-transcript-settings.md)	 - Get Transcript Settings
* [wistia account get-upcoming-invoice](wistia_account_get-upcoming-invoice.md)	 - Get Upcoming Invoice
* [wistia account get-usage](wistia_account_get-usage.md)	 - Get Account Usage
* [wistia account list-connected-account-integrations](wistia_account_list-connected-account-integrations.md)	 - List Connected Account Integrations
* [wistia account list-credit-usage](wistia_account_list-credit-usage.md)	 - List Credit Usage
* [wistia account list-invoices](wistia_account_list-invoices.md)	 - List Account Invoices
* [wistia account list-usage-history](wistia_account_list-usage-history.md)	 - List Usage History
* [wistia account update-brand-preload](wistia_account_update-brand-preload.md)	 - Update Brand Preload
* [wistia account update-transcript-settings](wistia_account_update-transcript-settings.md)	 - Update Transcript Settings

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
