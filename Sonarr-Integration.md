# Sonarr Integration

Automatically add external TV recommendations to Sonarr for tracking and downloading.

## Setup

### Option 1: Setup Wizard

Run `./run.sh` and follow Step 7 (Sonarr Integration).

### Option 2: Manual Configuration

Create `config/sonarr.yml`:

```yaml
enabled: true
url: http://localhost:8989
api_key: YOUR_SONARR_API_KEY

# Sync behavior
auto_sync: true
user_mode: mapping
plex_users: [john]

# Import settings
root_folder: /tv
quality_profile: HD-1080p
series_type: standard
season_folder: true

# Tagging
tag: Curatarr
append_usernames: false

# Download behavior
monitor: false
monitor_option: none
search_missing: false
```

## Finding Your API Key

1. Open Sonarr web UI
2. Go to Settings → General
3. Copy the API Key

## Configuration Options

### Sync Behavior

| Option | Description |
|--------|-------------|
| `enabled` | Master switch for Sonarr integration |
| `auto_sync` | Automatically add shows on each run |
| `user_mode` | How to handle multiple users (see below) |
| `plex_users` | Which Plex usernames to sync |

### User Modes

- **mapping** (recommended) — Only sync users listed in `plex_users`
- **per_user** — Sync all Plex users separately
- **combined** — Merge everyone's recommendations into one

### Import Settings

| Option | Description |
|--------|-------------|
| `root_folder` | Where to store TV shows |
| `quality_profile` | Quality profile name (must match exactly) |
| `series_type` | `standard`, `daily`, or `anime` |
| `season_folder` | Organize by season folders |

### Tagging

| Option | Description |
|--------|-------------|
| `tag` | Tag applied to all added shows (default: `Curatarr`) |
| `append_usernames` | If true, tag becomes `Curatarr-John` |

### Download Behavior

| Option | Description |
|--------|-------------|
| `monitor` | Monitor shows for new episodes |
| `monitor_option` | `none`, `all`, `future`, `missing`, `pilot` |
| `search_missing` | Search for episodes immediately |

## Safe Defaults

By default, shows are added but:
- Not monitored for new episodes
- No automatic searching/downloading
- Tagged for easy identification and cleanup

You control when downloads happen.

## How It Works

1. Curatarr generates external TV recommendations
2. Converts TMDB IDs → IMDB IDs → Sonarr lookup → TVDB IDs
3. Checks if show already exists in Sonarr
4. Adds new shows with configured settings
5. Applies `Curatarr` tag for easy management

## Cleaning Up

To remove all Curatarr-added shows:

1. In Sonarr, go to Mass Editor
2. Filter by tag: `Curatarr`
3. Select all and delete

## Troubleshooting

### "Quality profile not found"
The profile name must match exactly (case-insensitive). Check available profiles in Sonarr → Settings → Profiles.

### "Root folder not found"
The path must match exactly. Check available folders in Sonarr → Settings → Media Management → Root Folders.

### Shows not being added
- Check `auto_sync: true` is set
- Check `plex_users` includes your username (for mapping mode)
- Check logs for errors
