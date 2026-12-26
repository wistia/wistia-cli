## wistia channels get-embed-code

Show Channel Embed Code

### Synopsis

Returns the embed code for a channel, as the channel's Embed dialog in
Wistia produces it. Only someone who can edit the channel can get it,
and only on a plan that includes embedding channels.

## Requires api token with one of the following permissions
```
Read all folder and media data
```

Tokens with the "Act with a team member's permissions" permission
(`all:delegate_to_contact_permissions` scope) can also be used. Requests
made with such a token are authorized using the permissions of the
contact assigned to the token.

```
wistia channels get-embed-code [channel-hashed-id] [flags]
```

### Examples

```
  wistia channels get-embed-code --channel-hashed-id <id>
```

### Options

```
  -c, --channel-hashed-id string   Channel Hashed ID (or pass it as the [channel-hashed-id] argument)
      --height int                 Height in pixels of a fixed-size embed, 360 when not given. Not used for 'playlist'.
  -h, --help                       help for get-embed-code
  -r, --responsive                 When true, the embed fills the width of its container and 'width'
                                   and 'height' are ignored. Set to false for a fixed-size embed. (default true)
  -t, --type string                Which embed to return: 'inline' shows the channel in the page,
                                   'popover' opens it in an overlay, and 'playlist' shows its published
                                   videos as a playlist. 'playlist' needs at least one published video
                                   in the channel.
                                   (options: inline, popover, playlist) (default "inline")
  -w, --width int                  Width in pixels of a fixed-size embed: 360 when not given, or 800 for
                                   'playlist'.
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

* [wistia channels](wistia_channels.md)	 - Operations for channels

### Machine interface

* `wistia channels get-embed-code --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `wistia channels get-embed-code --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
