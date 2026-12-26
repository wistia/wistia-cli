## wistia customizations update-lead-capture-form

Update Lead Capture Form

### Synopsis

Updates the text and fields of the video's own Wistia lead capture form.
The update merges: omitted text keys keep their value, and fields that are
not listed are left as they are.

Each entry in `form_fields` is one of:

- an edit, addressed by the `id` of an existing field;
- a deletion, `{"id": 123, "delete": true}`, for a custom field;
- a new custom field, when no `id` is given. `label` and `input_type` are
  required.

The first and last name fields accept only `enabled` and `required`, and
must be enabled or disabled together. The email field cannot be changed.
`label`, `placeholder`, `options` and `default_value` apply to custom
fields only. Custom fields cannot be disabled, only
deleted, and their `input_type` cannot change after creation. A form holds
at most 20 custom fields.

Deleting a field hides the answers already collected for it, and changing
a label also changes it on past answers.

The form must exist: enable the `wistia_form` provider through the lead
capture customizations endpoint first, otherwise this returns a 404.

## Requires api token with one of the following permissions
```
Read, update & delete anything
```

Tokens with the "Act with a team member's permissions" permission
(`all:delegate_to_contact_permissions` scope) can also be used. Requests
made with such a token are authorized using the permissions of the
contact assigned to the token.

An [expiring access token](https://docs.wistia.com/reference/post_expiring-token)
created with the `all:delegate_to_contact_permissions` scope and an
authorization granting the `update` permission on this media can also be used.

```
wistia customizations update-lead-capture-form [media-id] [flags]
```

### Examples

```
  wistia customizations update-lead-capture-form --media-id <id>
```

### Options

```
      --body string          Request body as JSON (alternative to individual flags). Can also be provided via stdin; @path reads a file, @- reads stdin to EOF.
  -b, --button-text string   The text of the submit button, at most 20 characters.
  -f, --form-fields string   The field changes to apply. Fields that are not listed are left as they are. (JSON array)
  -h, --help                 help for update-lead-capture-form
  -l, --lower-text string    The text shown under the submit button.
  -m, --media-id string      The hashed ID of the video whose form is updated. (or pass it as the [media-id] argument)
  -t, --title string         The text shown above the fields.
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

* [wistia customizations](wistia_customizations.md)	 - Operations for customizations

### Machine interface

* `wistia customizations update-lead-capture-form --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `wistia customizations update-lead-capture-form --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
