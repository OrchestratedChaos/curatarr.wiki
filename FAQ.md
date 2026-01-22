# FAQ & Troubleshooting

## General

### How long does the first run take?
5-10 minutes depending on library size. It needs to analyze your entire watch history and fetch metadata from TMDB. Subsequent runs are much faster (1-2 minutes) using cached data.

### How often should I run Curatarr?
Daily is recommended. Set up a cron job to run it overnight. The setup wizard can configure this for you.

### Does it work with Plex shares?
No. You need admin access to the Plex server to read watch history and create collections. It won't work with libraries shared to you.

### Can multiple users have different recommendations?
Yes! Each Plex user gets their own personalized collection based on their individual watch history.

### Can users see each other's recommendations?
No! By default, private collections are enabled—each user only sees their own recommendations in the Library tab, not other users'. The admin/server owner always sees all collections (Plex limitation). Note that Home/Recommended screens ignore restrictions (Plex bug). Disable with `private_collections: false` in tuning.yml if you want shared visibility.

## Configuration

### Where are the config files?
All config files are in the `config/` directory:
- `config.yml` - Main configuration
- `tuning.yml` - Scoring weights
- `trakt.yml` - Trakt integration
- `sonarr.yml` - Sonarr integration
- `radarr.yml` - Radarr integration
- `mdblist.yml` - MDBList integration
- `simkl.yml` - Simkl integration

### How do I exclude genres for a user?
In `config/config.yml`:
```yaml
users:
  preferences:
    kids:
      excluded_genres: [Horror, Thriller, Crime]
```

### How do I change the number of recommendations?
In `config/tuning.yml`:
```yaml
movies:
  limit_results: 50  # Movies per user

tv:
  limit_results: 20  # Shows per user
```

## Plex

### Collections aren't appearing
1. Check that `plex.movie_library` and `plex.tv_library` match your library names exactly
2. Ensure your Plex token is valid
3. Check logs for errors

### "Could not connect to Plex"
1. Verify your Plex URL is accessible
2. Check your Plex token hasn't expired
3. Try using IP address instead of hostname

### Recommendations aren't updating
1. Run Curatarr manually to force refresh
2. Check that you have enough watch history (need 10+ items)
3. Clear cache: `rm -rf cache/`

## Integrations

### Trakt authentication failed
1. Delete `config/trakt.yml`
2. Re-run setup wizard
3. Re-authenticate with Trakt

### Sonarr/Radarr not adding shows
1. Check `auto_sync: true` in config
2. Check `plex_users` includes your username
3. Verify API key is correct
4. Check that quality profile and root folder exist

### "Quality profile not found"
Profile names must match exactly (case-insensitive). Check your Sonarr/Radarr settings for exact profile names.

### MDBList "Invalid API key"
1. Verify your API key from [mdblist.com/preferences](https://mdblist.com/preferences/)
2. Check for extra spaces or quotes in the config
3. Re-run setup wizard to reconfigure

### Simkl "Invalid or expired token"
1. Re-run setup wizard (Step 10) to re-authenticate
2. Or manually get new token via PIN auth at simkl.com/pin
3. Update `access_token` in simkl.yml

## Performance

### Curatarr is slow
1. First run is always slow - subsequent runs use cache
2. Reduce `limit_results` in movies/tv sections of tuning.yml
3. Reduce number of users being processed

### High memory usage
Large libraries can use significant memory. Consider:
1. Running during off-peak hours
2. Using Docker with memory limits
3. Processing fewer users at once

## Errors

### "TMDB rate limit exceeded"
TMDB has API rate limits. Curatarr handles this automatically with delays, but if you see this error:
1. Wait a few minutes and retry
2. Check you're not running multiple instances

### "Cache version mismatch"
Cache format changed between versions. Safe to ignore - cache will rebuild automatically.

### Import errors after update
1. Pull latest code: `git pull`
2. Clear cache: `rm -rf cache/`
3. Re-run: `./run.sh`

## Docker

### Container won't start
1. Check `config/config.yml` exists and is valid
2. Check Docker logs: `docker compose logs`
3. Verify volume mounts are correct

### "Update check failed" in Docker
This is normal - Docker containers should be rebuilt to update, not use git pull. The message is informational only.

## Still Stuck?

1. Check [GitHub Issues](https://github.com/OrchestratedChaos/curatarr/issues) for similar problems
2. Ask in [GitHub Discussions](https://github.com/OrchestratedChaos/curatarr/discussions)
3. Include your logs (in `logs/` directory) when reporting issues
