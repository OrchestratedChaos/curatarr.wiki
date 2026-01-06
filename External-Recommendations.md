# External Recommendations

External recommendations are content you **don't own** that your users would love based on their watch history.

## How It Works

1. Analyzes each user's Plex watch history
2. Queries TMDB for similar content
3. Filters out content already in your library
4. Groups by streaming service availability
5. Generates HTML reports and optional integrations

## Output

### HTML Reports

Generated in `output/external/`:
- `external_recs_combined.html` - All users combined
- `external_recs_[username].html` - Per-user reports

Reports show:
- Movie and TV recommendations
- Streaming availability (Netflix, Disney+, etc.)
- Relevance scores
- Direct links to TMDB

### Integrations

External recommendations can be pushed to:
- [[Trakt Integration]] - Export as Trakt lists
- [[Sonarr Integration]] - Auto-add TV shows
- [[Radarr Integration]] - Auto-add movies
- [[MDBList Integration]] - Export to shareable lists
- [[Simkl Integration]] - Export to Simkl watchlist
- [[Agregarr Integration]] - Plex collections with placeholders (via MDBList)

## Configuration

In `config/tuning.yml`:

```yaml
external:
  enabled: true
  movie_limit: 50           # Max movies per user
  tv_limit: 30              # Max shows per user
  min_relevance_score: 0.5  # Minimum score (0.0-1.0)
  exclude_owned: true       # Skip content in library
```

## Relevance Score

The `min_relevance_score` setting (0.0-1.0) controls how strictly personal recommendations are:

- **0.3** - Cast a wide net, more variety
- **0.5** - Balanced (default)
- **0.7** - Highly personalized, fewer results

### How Score Works

Each recommendation is scored based on how many of your watched items "recommend" it:
- Watch a movie → TMDB suggests similar movies
- More of your watches suggest the same title → higher score
- Score normalized to 0.0-1.0

## Streaming Availability

Recommendations are grouped by where they're available:
- Netflix, Disney+, Amazon Prime, etc.
- "Need to Acquire" for unavailable content

Availability data comes from TMDB's watch providers.

## Cache

External recommendation data is cached in `cache/`:
- `external_recs_[username]_movies.json`
- `external_recs_[username]_shows.json`

Cache auto-refreshes when watch history changes.

## Customization

### Per-User Exclusions

Exclude genres for specific users in `config/config.yml`:

```yaml
users:
  preferences:
    kids:
      excluded_genres: [Horror, Thriller]
```

### Adjusting Limits

More recommendations = longer runtime but more choices:

```yaml
external:
  movie_limit: 100  # More movies
  tv_limit: 50      # More shows
```

## Tips

1. **Start with defaults** - They work well for most setups
2. **Check HTML reports** - See what's being recommended before enabling auto-sync
3. **Use mapping mode** - Only sync YOUR recommendations, not family members'
4. **Review periodically** - Adjust `min_relevance_score` based on quality
