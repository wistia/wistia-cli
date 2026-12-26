## wistia embed-codes get

Show embed code

### Synopsis

Returns the embed code or embed link for a single video or audio media,
built with the media's saved customizations, as the Embed dialog in
Wistia produces it.

## Requires api token with one of the following permissions
```
Read all folder and media data
```

Tokens with the "Act with a team member's permissions" permission
(`all:delegate_to_contact_permissions` scope) can also be used. Requests
made with such a token are authorized using the permissions of the
contact assigned to the token.

```
wistia embed-codes get [media-id] [flags]
```

### Examples

```
  wistia embed-codes get --media-id <id>
```

### Options

```
      --email-auto-play          Whether the video starts playing when the recipient lands on the
                                 linked page, the Embed dialog's Autoplay Media box. Only for the
                                 'email' type. (default true)
      --email-provider string    The email tool the code will be pasted into. The link then carries
                                 that tool's merge tag for the recipient's email address, so plays are
                                 tied to recipients; for 'mail_chimp' the code is a Mailchimp merge
                                 tag. 'none' adds no merge tag. 'connected' uses the account's primary
                                 email integration, and 'none' if it has none; the response says which.
                                 Only for the 'email' type.
                                 (options: connected, none, accrisoft, active_campaign, a_weber, blue_hornet, campaign_monitor, constant_contact, convert_kit, dotmailer, drip, email_contact, emma, get_response, hub_spot, i_contact, infusionsoft, klaviyo, lyris, mad_mimi, mail_chimp, marketo, ontraport, pardot, sendible, smart_focus, vertical_response, what_counts) (default "connected")
      --height int               Height in pixels of a fixed-size embed.
  -h, --help                     help for get
      --legacy                   The Embed dialog's "Use legacy embed code" box. When true, 'standard',
                                 'link' and 'popover' use the older async JavaScript embed and
                                 'fallback' the older iframe, instead of the '<wistia-player>' web
                                 component. Legacy embeds are slower, but can suit custom code written
                                 against them. The 'email' type has no legacy code and is the same
                                 either way.
      --link-url string          The full http or https address of the page the email thumbnail links
                                 to, such as a landing page the video is embedded on. Defaults to the
                                 media's share link, which is created if the media has none, when the
                                 caller may share the media, and to the media's page otherwise. The
                                 link starts the video when the page opens unless 'emailAutoPlay' is
                                 false.
                                 Only for the 'email' type.
  -m, --media-id string          The hashed ID of the media. (or pass it as the [media-id] argument)
      --popover-content string   What opens the popover: 'thumbnail' shows the video's thumbnail, and
                                 'link' shows a text link, which needs 'popoverText' and ignores
                                 'width' and 'height'. Only for the 'popover' type.
                                 (options: thumbnail, link) (default "thumbnail")
      --popover-text string      The text of the link that opens the video. Required when
                                 'popoverContent' is 'link', and only used then.
  -r, --responsive               When true, the embed fills the width of its container and 'width'
                                 and 'height' are ignored. Set to false for a fixed-size embed. (default true)
  -t, --type string              Which embed to return: 'standard' is the '<wistia-player>' web
                                 component, 'fallback' is an iframe, 'link' is an oEmbed URL for
                                 platforms that only accept a link, 'popover' opens a video in an
                                 overlay from a thumbnail or a text link, and 'email' is a thumbnail
                                 for an email campaign that links to the page the video plays on.
                                 'popover' and 'email' are for video only.
                                 (options: standard, fallback, link, popover, email) (default "standard")
  -w, --width int                Width in pixels of a fixed-size embed. When only one of 'width' and
                                 'height' is given, the other is derived from the media's aspect ratio,
                                 and the request is refused if the derived side would pass 10000.
                                 A 'popover' thumbnail is responsive by default too; with 'responsive'
                                 false this is its width, 150 when no size is given. An 'email'
                                 thumbnail is never responsive: it is 450 wide unless 'responsive' is
                                 false, when this is its width, capped at 1920, and its height follows
                                 its width.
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

* [wistia embed-codes](wistia_embed-codes.md)	 - Operations for embed-codes

### Machine interface

* `wistia embed-codes get --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `wistia embed-codes get --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
