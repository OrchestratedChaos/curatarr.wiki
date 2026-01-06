# Configuration

All configuration files live in the `config/` directory.

## Config Files

| File | Purpose |
|------|---------|
| `config.yml` | Main config (Plex, TMDB, users) |
| `tuning.yml` | Scoring weights and display options |
| `trakt.yml` | Trakt integration settings |
| `sonarr.yml` | Sonarr integration settings |
| `radarr.yml` | Radarr integration settings |

## config.yml (Required)

```yaml
plex:
  url: http://192.168.1.100:32400
  token: YOUR_PLEX_TOKEN
  movie_library: Movies
  tv_library: TV Shows

tmdb:
  api_key: YOUR_TMDB_API_KEY

users:
  list: john, sarah, kids
  preferences:
    kids:
      excluded_genres: [Horror, Thriller]

general:
  plex_only: true          # Only show Plex-available content
  auto_update: true        # Check for updates on run
  log_retention_days: 7    # Keep logs for 7 days
```

### User Preferences

You can customize recommendations per user:

```yaml
users:
  preferences:
    kids:
      excluded_genres: [Horror, Thriller, Crime]
    john:
      excluded_genres: [Animation]
```

## tuning.yml (Optional)

Fine-tune the recommendation algorithm:

```yaml
weights:
  genre: 0.30
  cast: 0.25
  director: 0.15
  keywords: 0.15
  language: 0.10
  year: 0.05

display:
  movie_limit: 50          # Max movies per collection
  tv_limit: 20             # Max shows per collection
  collection_prefix: ""    # Prefix for collection names

scoring:
  recency_boost: true      # Boost recent watches
  recency_half_life: 180   # Days for recency decay
  min_relevance_score: 0.5 # For external recommendations
```

### Scoring Weights

Weights must sum to 1.0:
- **genre** - How much genre matching matters
- **cast** - Actor/actress matching
- **director** - Director matching
- **keywords** - TMDB keyword matching
- **language** - Original language preference
- **year** - Release year similarity

## trakt.yml (Optional)

See [[Trakt Integration]] for details.

## sonarr.yml (Optional)

See [[Sonarr Integration]] for details.

## radarr.yml (Optional)

See [[Radarr Integration]] for details.

## Environment Variables

For Docker or CI environments:

```bash
PLEX_URL=http://plex:32400
PLEX_TOKEN=xxx
TMDB_API_KEY=xxx
```
