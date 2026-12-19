## wistia media-pages update

Update Media Page Settings

### Synopsis

Applies a partial update to the settings for a media's public share page,
the page viewers see at its share link. Only the settings supplied are
changed.

If any setting sent isn't included in the account's plan, the request is
rejected with a 403 that names those settings, and nothing is saved.

## Requires api token with one of the following permissions
```
Read, update & delete anything
Upload videos
```

Tokens with the "Act with a team member's permissions" permission
(`all:delegate_to_contact_permissions` scope) can also be used. Requests
made with such a token are authorized using the permissions of the
contact assigned to the token.

An [expiring access token](https://docs.wistia.com/reference/post_expiring-token)
created with the `all:delegate_to_contact_permissions` scope and an
authorization granting the `edit` permission on this media can also be used.

```
wistia media-pages update [media-id] [flags]
```

### Examples

```
  wistia media-pages update --media-id <id>
```

### Options

```
      --body string                        Request body as JSON (alternative to individual flags). Can also be provided via stdin; @path reads a file, @- reads stdin to EOF.
  -h, --help                               help for update
  -l, --link-preview-video                 Play a muted video preview where the share link is unfurled, such as in Slack. Only applies to videos that aren't password protected or gated, once their preview file is ready.
  -m, --media-id string                    The hashed ID of the media. (or pass it as the [media-id] argument)
  -p, --public-comments-selection string   Comments on the share page. 'none' turns them off. 'team' shows the
                                           current comments (tag teammates, resolve threads), including comments
                                           left through review links or inside the account. 'audience' is the legacy
                                           audience comments.
                                           (options: none, team, audience)
      --should-show-description            Show or hide the media's description on the share page. Image share pages always show it.
      --should-show-speakers               Show or hide speaker labels on the share page.
      --should-show-title                  Show or hide the media's title on the share page. Image share pages always show it.
      --should-show-transcript             Show or hide the transcript on the share page.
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

* [wistia media-pages](wistia_media-pages.md)	 - Operations for media-pages

### Machine interface

* `wistia media-pages update --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `wistia media-pages update --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
