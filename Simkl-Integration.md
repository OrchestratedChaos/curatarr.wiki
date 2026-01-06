# Simkl Integration

Full integration with Simkl for anime/TV/movie tracking. Simkl has an excellent anime database with connections to MyAnimeList, AniDB, AniList, Crunchyroll, and more.

## Why Simkl?

- **Best for anime** — Superior anime database compared to Trakt/TMDB
- **Cross-platform tracking** — Track what you watch on Crunchyroll, Funimation, etc.
- **Enhance recommendations** — Import Simkl watch history to improve anime recs
- **Discovery** — Use Simkl's trending/popular anime for better candidates

## Setup

### 1. Create Simkl App

1. Go to [simkl.com/settings/developer](https://simkl.com/settings/developer/)
2. Click "New Application"
3. Enter any name (e.g., "Curatarr")
4. Copy your Client ID

### 2. Run Setup Wizard

```bash
./run.sh
```

Follow Step 10 (Simkl Integration). The wizard will:
1. Ask for your Client ID
2. Give you a PIN code to enter at simkl.com/pin
3. Automatically get your access token
4. Configure export settings

### 3. Or Manual Configuration

Create `config/simkl.yml`:

```yaml
enabled: true
client_id: YOUR_CLIENT_ID
access_token: YOUR_ACCESS_TOKEN  # Get via PIN auth

# Import watch history
import:
  enabled: true
  include_anime: true

# Discovery from Simkl
discovery:
  enabled: true
  anime_focus: true
  include_tv: true
  include_movies: false

# Export to Simkl watchlist
export:
  enabled: true
  auto_sync: false
  user_mode: mapping
  plex_users: [your_plex_username]
```

## Configuration Options

### `enabled`
Master switch. Set to `true` to enable Simkl integration.

### `client_id`
Your Simkl application Client ID from [developer settings](https://simkl.com/settings/developer/).

### `access_token`
OAuth access token. The setup wizard fills this automatically via PIN authentication.

### Import Settings

#### `import.enabled`
Enable importing watch history from Simkl to enhance user profiles.

#### `import.include_anime`
Include anime watch history (recommended for anime fans).

### Discovery Settings

#### `discovery.enabled`
Use Simkl's trending/popular content for recommendation candidates.

#### `discovery.anime_focus`
Prioritize anime content in discovery (recommended).

#### `discovery.include_tv`
Include TV shows from Simkl discovery.

#### `discovery.include_movies`
Include movies from Simkl discovery.

### Export Settings

#### `export.enabled`
Enable exporting recommendations to Simkl watchlist.

#### `export.auto_sync`
- `true` — Export automatically after each run
- `false` — Manual mode

#### `export.user_mode`
How to handle multiple Plex users:

| Mode | Description |
|------|-------------|
| `mapping` | Only export users in `plex_users` list |
| `combined` | All users merged into one export |

#### `export.plex_users`
List of Plex usernames to export (for `mapping` mode).

## How It Works

### Import Flow
1. Fetches your Simkl watch history (movies, shows, anime)
2. Converts to TMDB IDs for matching
3. Adds to user profile for better recommendations

### Discovery Flow
1. Queries Simkl trending/popular endpoints
2. Focuses on anime if `anime_focus: true`
3. Adds candidates to recommendation pool

### Export Flow
1. After external recommendations generate
2. Converts TMDB IDs to Simkl format
3. Adds to your "Plan to Watch" list on Simkl

## Benefits for Anime Users

1. **Better anime database** — Simkl tracks anime better than TMDB
2. **Cross-platform history** — Import what you watched on Crunchyroll
3. **Anime-specific discovery** — Find trending anime from Simkl
4. **MAL/AniList IDs** — Supports anime-specific ID systems

## Troubleshooting

### "Invalid or expired token"
1. Re-run setup wizard to get new token
2. Or manually do PIN auth at simkl.com/pin

### Recommendations not improving
1. Make sure `import.enabled: true`
2. Check that you have anime watch history on Simkl
3. Run Curatarr to import the data

### Export not working
1. Check `export.auto_sync: true`
2. Verify `plex_users` includes your username
3. Check logs for errors
