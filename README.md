# @shreyasdevadiga/pi-claude-style-tools

A [pi](https://pi.dev) extension with slim Claude Code–style tool rendering: compact built-in tool rows, generic/`ctx_*` rendering, edit/write Shiki diffs, grouping, message/thinking styling, theme-adaptive outlines, and spinner.

Forked and slimmed from [`pi-claude-style-tools`](https://github.com/FammasMaz/pi-cc-tools) for my-workflow session patterns (drops unused MCP / RTK / `apply_patch` / Task* / image paths).

## Install

### From local path (development)

```bash
pi install /absolute/path/to/pi-claude-style-tools
# or via my-workflow helper (prefers this sibling package):
./scripts/install-pi-claude-style-tools.sh
```

### From git (any machine)

```bash
pi install git:github.com/Shreyasd10/pi-claude-style-tools
# pinned:
pi install git:github.com/Shreyasd10/pi-claude-style-tools@v0.1.0
# SSH:
pi install git:git@github.com:Shreyasd10/pi-claude-style-tools
```

### From npm (after publish)

```bash
pi install npm:@shreyasdevadiga/pi-claude-style-tools
```

Verify:

```bash
pi list
# then in an interactive session: /reload
```

To migrate off upstream `npm:pi-claude-style-tools`, remove that package entry after installing this one (the my-workflow helper does this).

## Uninstall

```bash
pi remove /absolute/path/to/pi-claude-style-tools
# or
pi remove git:github.com/Shreyasd10/pi-claude-style-tools
pi remove npm:@shreyasdevadiga/pi-claude-style-tools
```

## Requirements

- [pi](https://pi.dev) / `@earendil-works/pi-coding-agent`
- Node **≥ 20**
- Runtime deps: `@shikijs/cli`, `diff` (installed with the package)

## What it keeps

- Compact built-in tools: `read`, `bash`, `grep`, `find`, `ls`, `edit`, `write`
- Generic / OpenAI-style rows for `ctx_*`, todo, ask-user, and other custom tools
- Edit/write Shiki diffs, tool grouping, message/thinking styling
- Theme-adaptive outlines, memory notification restyle, spinner
- Bash live output preview (independent of RTK)

## What it drops

- Image read expansion
- RTK rewrite badges / notices
- MCP-specific output modes
- `apply_patch` previews
- Legacy `subagent-notification` framing
- Web / research / alpha / plan / Task* special-case summaries

## Configuration

Useful settings in `.pi/settings.json` or `~/.pi/settings.json`:

```json
{
  "toolBackground": "outlines",
  "previewLines": 8,
  "expandedPreviewMaxLines": 4000,
  "extraExpandedPreviewMaxLines": 12000,
  "extraToolOutputExpanded": false,
  "groupToolCalls": true,
  "bashCollapsedLines": 8,
  "liveToolPreview": true,
  "liveToolPreviewLines": 5,
  "themeAdaptive": true
}
```

## Development

```bash
cd pi-claude-style-tools
npm install
npm run typecheck
```

my-workflow keeps a **dev mirror** at `my-workflow/extensions/pi-claude-style-tools/`. Prefer editing this sibling package (`src/`), then sync into the mirror before committing my-workflow changes.

## License

MIT
