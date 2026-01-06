# Trakt Integration

Sync your Plex watch history to Trakt and export recommendation lists.

## Setup

### Option 1: Setup Wizard

Run `./run.sh` and follow Step 6 (Trakt Integration).

### Option 2: Manual Configuration

1. Create a Trakt API app at https://trakt.tv/oauth/applications
2. Set redirect URI to `urn:ietf:wg:oauth:2.0:oob`
3. Create `config/trakt.yml`:

```yaml
enabled: true
client_id: YOUR_CLIENT_ID
client_secret: YOUR_CLIENT_SECRET
access_token: null    # Will be filled after auth
refresh_token: null   # Will be filled after auth

export:
  enabled: true
  auto_sync: true
  list_prefix: "Curatarr"
  user_mode: mapping
  plex_users: [john]

import:
  enabled: true
  exclude_watchlist: true
```

4. Run Curatarr - it will prompt you to authenticate

## Features

### Watch History Sync
Sync your Plex watch history to Trakt to:
- Keep Trakt profile up to date
- Enhance recommendations with Trakt data
- Use Trakt's social features

### List Export
Export external recommendations to Trakt lists:
- Separate lists for movies and TV
- Per-user or combined lists
- Auto-cleanup when items are acquired

## Configuration Options

### Export Settings

| Option | Description |
|--------|-------------|
| `enabled` | Enable list export |
| `auto_sync` | Automatically export on each run |
| `list_prefix` | Prefix for list names (e.g., "Curatarr") |
| `user_mode` | `mapping`, `per_user`, or `combined` |
| `plex_users` | Which users to export (for mapping mode) |

### Import Settings

| Option | Description |
|--------|-------------|
| `enabled` | Enable Trakt data import |
| `exclude_watchlist` | Don't recommend items on your Trakt watchlist |

### User Modes

- **mapping** (recommended) — Only sync users listed in `plex_users`
- **per_user** — Sync all Plex users separately
- **combined** — Merge everyone's recommendations

## How It Works

### Watch History Sync
1. Loads watched items from Plex cache
2. Converts TMDB IDs to IMDB IDs
3. Marks items as watched on Trakt
4. Skips items already in Trakt history

### List Export
1. Generates external recommendations
2. Creates/updates Trakt lists
3. Names lists like "Curatarr - John - Movies"
4. Removes items that are now in your library

## Troubleshooting

### Authentication Issues
Delete `config/trakt.yml` and re-run setup to re-authenticate.

### Lists Not Updating
- Check `export.enabled: true`
- Check `export.auto_sync: true`
- Check `plex_users` includes your username

### Items Not Syncing
- Check logs for API errors
- Trakt has rate limits - wait and retry
