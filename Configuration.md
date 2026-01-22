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
| `mdblist.yml` | MDBList export settings |
| `simkl.yml` | Simkl integration settings |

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
      exclude_genres: [Horror, Thriller, Crime]
      max_rating: PG  # Only G and PG content
    john:
      exclude_genres: [Animation]
    home:
      max_rating: PG-13  # Filters out R, NC-17
```

### Content Rating Filter

The `max_rating` setting filters out content above the specified rating:

**Movies:** `G` < `PG` < `PG-13` < `R` < `NC-17`

**TV:** `TV-Y` < `TV-Y7` < `TV-G` < `TV-PG` < `TV-14` < `TV-MA`

Set `max_rating: PG` to only allow G and PG movies. Set `max_rating: TV-PG` to only allow TV-Y through TV-PG shows.

## tuning.yml (Optional)

Fine-tune the recommendation algorithm:

```yaml
movies:
  limit_results: 50
  weights:
    keyword: 0.50          # Most specific signal
    genre: 0.25            # Baseline preference
    actor: 0.20            # Cast matching
    director: 0.05         # Style indicator

tv:
  limit_results: 20
  weights:
    keyword: 0.50
    genre: 0.25
    actor: 0.20
    studio: 0.05           # Network/studio preference

collections:
  private_collections: true  # Each user only sees their own recommendations (default)

recency_decay:
  enabled: true
  days_0_30: 1.0           # Recent: full weight
  days_31_90: 0.75         # 1-3 months: 75%
  days_91_180: 0.50        # 3-6 months: 50%
```

### Private Collections

By default, each user only sees their own recommendations—not other users'. This uses Plex's label restriction feature with exclude mode.

**How it works:**
- Each user's recommendations get labeled (e.g., `Recommended_Jason`)
- Plex restrictions exclude other users' labels from each user's view
- Users see their full library + their own recs, just not other users' recs

**Caveats:**
- Server admin always sees all (Plex limitation)
- Only works on Library tab—Home/Recommended screens ignore restrictions (Plex bug)

Set `private_collections: false` to allow users to see each other's recommendation collections.

### Scoring Weights

Default weights (must sum to 1.0):
- **keyword** (0.50) - TMDB keywords, themes, topics (most specific)
- **genre** (0.25) - Genre matching
- **actor** (0.20) - Cast/actor matching
- **director/studio** (0.05) - Director (movies) or studio (TV)

## trakt.yml (Optional)

See [[Trakt Integration]] for details.

## sonarr.yml (Optional)

See [[Sonarr Integration]] for details.

## radarr.yml (Optional)

See [[Radarr Integration]] for details.

## mdblist.yml (Optional)

See [[MDBList Integration]] for details.

## simkl.yml (Optional)

See [[Simkl Integration]] for details.

## Environment Variables

For Docker or CI environments:

```bash
PLEX_URL=http://plex:32400
PLEX_TOKEN=xxx
TMDB_API_KEY=xxx
```
