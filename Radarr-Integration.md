# Radarr Integration

Automatically add external movie recommendations to Radarr for tracking and downloading.

## Setup

### Option 1: Setup Wizard

Run `./run.sh` and follow Step 8 (Radarr Integration).

### Option 2: Manual Configuration

Create `config/radarr.yml`:

```yaml
enabled: true
url: http://localhost:7878
api_key: YOUR_RADARR_API_KEY

# Sync behavior
auto_sync: true
user_mode: mapping
plex_users: [john]

# Import settings
root_folder: /movies
quality_profile: HD-1080p
minimum_availability: released

# Tagging
tag: Curatarr
append_usernames: false

# Download behavior
monitor: false
search_for_movie: false
```

## Finding Your API Key

1. Open Radarr web UI
2. Go to Settings → General
3. Copy the API Key

## Configuration Options

### Sync Behavior

| Option | Description |
|--------|-------------|
| `enabled` | Master switch for Radarr integration |
| `auto_sync` | Automatically add movies on each run |
| `user_mode` | How to handle multiple users (see below) |
| `plex_users` | Which Plex usernames to sync |

### User Modes

- **mapping** (recommended) — Only sync users listed in `plex_users`
- **per_user** — Sync all Plex users separately
- **combined** — Merge everyone's recommendations into one

### Import Settings

| Option | Description |
|--------|-------------|
| `root_folder` | Where to store movies |
| `quality_profile` | Quality profile name (must match exactly) |
| `minimum_availability` | `announced`, `inCinemas`, `released`, `preDB` |

### Tagging

| Option | Description |
|--------|-------------|
| `tag` | Tag applied to all added movies (default: `Curatarr`) |
| `append_usernames` | If true, tag becomes `Curatarr-John` |

### Download Behavior

| Option | Description |
|--------|-------------|
| `monitor` | Monitor movie for download |
| `search_for_movie` | Search for movie immediately |

## Safe Defaults

By default, movies are added but:
- Not monitored for downloads
- No automatic searching
- Tagged for easy identification and cleanup

You control when downloads happen.

## How It Works

1. Curatarr generates external movie recommendations
2. Uses TMDB IDs directly (no conversion needed)
3. Checks if movie already exists in Radarr
4. Adds new movies with configured settings
5. Applies `Curatarr` tag for easy management

## Cleaning Up

To remove all Curatarr-added movies:

1. In Radarr, go to Mass Editor
2. Filter by tag: `Curatarr`
3. Select all and delete

## Troubleshooting

### "Quality profile not found"
The profile name must match exactly (case-insensitive). Check available profiles in Radarr → Settings → Profiles.

### "Root folder not found"
The path must match exactly. Check available folders in Radarr → Settings → Media Management → Root Folders.

### Movies not being added
- Check `auto_sync: true` is set
- Check `plex_users` includes your username (for mapping mode)
- Check logs for errors
