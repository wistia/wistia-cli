## wistia channels update-customizations

Update Channel Customizations

### Synopsis

Updates only the supplied Channel customization fields and returns the same
representation as GET on this resource.

Send at least one field. Omitted fields keep their values, including nested
signup and featured-episode fields. Null removes an override where allowed.
Selecting a hero image replaces the background video and vice versa.
Logo, hero, and social image URLs must be Wistia deliveries. Recognized
non-image extensions such as `.mp4` return 400. Generic `.bin` URLs,
extensionless URLs, and unrecognized extensions are accepted.
If a carousel is active, switch to the default header in Channel Customize
before setting a trailer, hero image, or background video.
Settings are validated together and committed atomically. The response
includes the effective settings. A brand configured to replace local styling can
take precedence over a saved override.

## Requires api token with one of the following permissions
```
Read, update & delete anything
Upload media (media:upload)
```

Tokens with the "Act with a team member's permissions" permission
(`all:delegate_to_contact_permissions` scope) can also be used. The contact
assigned to the token must be able to update this Channel. To set a trailer
or background video, the contact must also be able to share that video.

An [expiring access token](https://docs.wistia.com/reference/post_expiring-token)
created with the `all:delegate_to_contact_permissions` scope and an
authorization granting the `update` permission on this Channel can also be
used. To set a trailer or background video, the token also needs an
authorization granting the `share` permission on that media.

A featured episode must be published on this Channel. A missing Channel,
video, or published episode returns 404.

```
wistia channels update-customizations [channel-hashed-id] [flags]
```

### Examples

```
  wistia channels update-customizations --channel-hashed-id <id>
```

### Options

```
  -b, --background-color string              Page background. Supply a hex color or a named preset.
      --body string                          Request body as JSON (alternative to individual flags). Can also be provided via stdin; @path reads a file, @- reads stdin to EOF.
  -c, --channel-hashed-id string             The Channel's hashed ID. (or pass it as the [channel-hashed-id] argument)
      --color-param string                   Three- or six-digit accent color with an optional leading hash.
      --content-type-label string            Word the viewer page uses for episodes. (options: episode, video, media, course, webinar)
      --contrast-icons string                Use accessible player icon colors. Only enabling this setting requires the feature to be available.
      --description string                   Viewer-facing header description. May include basic HTML formatting.
      --featured string                      Updates the featured episode or its presentation.
      --footer-alignment string              Footer text alignment. (options: left, center)
      --footer-enabled string                Show the footer.
      --footer-size-in-px string             Footer text size in pixels.
      --footer-text string                   Footer body text. May include basic HTML formatting.
      --footer-title string                  Footer heading.
      --footer-title-font string             Font family name for the footer heading.
      --header-enabled string                Show the Channel header.
      --header-font-size-multiplier string   Scale of the header text.
  -h, --help                                 help for update-customizations
      --hero-alignment string                Header text alignment. (options: left, center)
      --hero-image-url string                Hero image. Selecting it replaces the video background on a default header. Supply an existing Wistia delivery URL.
      --logo-alt-text string                 Logo alternative text.
      --logo-enabled string                  Show the configured logo. Enabling it requires a local or inherited image and a valid destination if one is set.
      --logo-size-multiplier string          Scale of the header logo.
      --logo-target-url string               HTTP or HTTPS destination when a viewer follows the logo.
      --logo-url string                      Header logo image. Supply an existing Wistia delivery URL. To clear the image while the logo is enabled, also set 'logo_enabled' to false unless the Channel inherits a logo image from its brand.
      --opaque-controls string               Use opaque player controls. Only enabling this setting requires the feature to be available.
  -r, --rounded-channel string               Episode card corner radius in pixels.
      --should-auto-advance string           Play the next episode automatically.
      --should-show-search string            Show the episode search box.
      --should-show-transcript string        Show the transcript next to the playing episode.
      --social-image-url string              Social sharing preview image. Supply an existing Wistia delivery URL.
      --subscribe string                     Updates the supplied email signup options.
      --title string                         Viewer-facing header title. When present this is also the Channel display name.
      --trailer-id string                    Hashed ID of a video the caller can share. Requires an enabled default header to set.
      --video-background-hashed-id string    Hashed ID of a video the caller can share. Selecting it replaces the hero image on a default header.
      --video-cards-layout string            Episode card layout on the Channel page. (options: grid, list, carousel)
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

* `wistia channels update-customizations --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `wistia channels update-customizations --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
