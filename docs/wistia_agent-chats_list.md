## wistia agent-chats list

List Agent Chats

### Synopsis

Lists the Wistia agent chats that belong to the user the token names, most
recently active first. Only the token's own user's chats are returned;
other team members' chats are never listed.


## Requires api token with one of the following permissions
```
Read your Wistia agent chats
```

The `agent_chats:read` scope must be granted by name: `all:read` and
`all:all` do not include it, so an OAuth connection authorized before this
endpoint existed gets a 401 until the user authorizes `agent_chats:read`.
Only an OAuth token the user authorized (or the Wistia agent's own session
token) may read chats. User-generated API tokens, including ones with the
"Act with a team member's permissions" permission, expiring access tokens
minted from any token, and account-level tokens are refused: a 401 when the
token lacks `agent_chats:read` (as ordinary API tokens do), else a 403. A token for a user who is not an account owner
or manager also needs the `all:delegate_to_contact_permissions` scope;
with only `agent_chats:read` it gets a 401. Users who cannot use the Wistia agent (for
example viewers) get an empty list.

```
wistia agent-chats list [flags]
```

### Examples

```
  wistia agent-chats list
```

### Options

```
  -h, --help                    help for list
      --page int                The page number to retrieve. This cannot be combined with 'cursor',
                                pagination.
      --per-page int            The number of chats per page. Defaults to 10, maximum 100. (default 10)
      --sort-by string          Field to order by. The default is updated. (options: updated, created, id)
      --sort-direction string   Direction to order by. (0 = desc, 1 = asc; default is 0) (options: 0, 1)
      --source string           Restrict the results to chats started from this surface. (options: web, ask_wistia, slack, automation)
  -t, --title string            Restrict the results to chats whose title contains this value.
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

* [wistia agent-chats](wistia_agent-chats.md)	 - Operations for agent-chats

### Machine interface

* `wistia agent-chats list --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `wistia agent-chats list --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
