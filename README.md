# tmux2k-opencode-quota

A tmux2k plugin to display OpenCode provider quotas (OpenAI and GitHub Copilot) in the tmux status bar.

## Features

- Displays OpenAI (ChatGPT) quota percentage and next reset time
- Displays GitHub Copilot quota percentage
- Reads authentication tokens directly from OpenCode's auth.json
- No additional API keys required (uses existing OpenCode authentication)

## Requirements

- tmux with tmux2k theme installed
- [jq](https://stedolan.github.io/jq/) for JSON parsing
- curl for API requests
- OpenCode with configured providers (OpenAI and/or GitHub Copilot)

## Installation

### 1. Add the plugin to tmux2k

Copy `opencode-quota.sh` to your tmux2k plugins directory:

```bash
cp opencode-quota.sh ~/.config/tmux/plugins/tmux2k/plugins/
```

### 2. Configure tmux.conf

Add the plugin to your right plugins list:

```bash
set -g @tmux2k-right-plugins "network opencode-quota time"
```

### 3. Reload tmux configuration

Press `prefix` + `I` (default prefix is `Ctrl+b`) to install the new plugin, or reload your config:

```bash
tmux source-file ~/.config/tmux/tmux.conf
```

## Configuration

The following tmux options can be customized:

| Option | Default | Description |
|--------|---------|-------------|
| `@tmux2k-openai-icon` | `󰎳` | Icon for OpenAI |
| `@tmux2k-copilot-icon` | `󰊤` | Icon for GitHub Copilot |
| `@tmux2k-quota-error-icon` | `󰅤` | Icon shown on error |
| `@tmux2k-opencode-quota-colors` | `light_green text` | Color scheme |

Example:

```bash
set -g @tmux2k-openai-icon "󰎳"
set -g @tmux2k-copilot-icon "󰊤"
set -g @tmux2k-opencode-quota-colors "light_green text"
```

## Output Format

```
󰎳 99% @ 1:29am  󰊤 64%
```

- OpenAI: Shows percentage remaining and reset time
- Copilot: Shows percentage remaining

## How It Works

The plugin reads authentication tokens from OpenCode's `auth.json` file (`~/.local/share/opencode/auth.json`) and uses them to query:

- **OpenAI**: Queries `https://chatgpt.com/backend-api/wham/usage` for quota information
- **Copilot**: Uses GitHub's internal Copilot API with OAuth token exchange

No additional configuration is needed if you already have OpenCode configured with these providers.

### Copilot API Token Configuration (Optional)

For more reliable Copilot quota reporting, you can create a fine-grained PAT:

1. Create a fine-grained PAT at GitHub with **Account permissions > Plan > Read** access
2. Create `~/.config/opencode/copilot-quota-token.json`:

```json
{
  "token": "github_pat_...",
  "username": "your-username",
  "tier": "pro"
}
```

Tier options: `free`, `pro`, `pro+`, `business`, `enterprise`

## Troubleshooting

If quotas are not showing:

1. Ensure OpenCode is installed and you have active provider subscriptions
2. Verify `~/.local/share/opencode/auth.json` exists and contains provider tokens
3. Check that `jq` is installed: `which jq`
4. Test the API manually:
   ```bash
   curl -s -H "Authorization: Bearer $(jq -r '.openai.access' ~/.local/share/opencode/auth.json)" \
     "https://chatgpt.com/backend-api/wham/usage"
   ```

## License

MIT
