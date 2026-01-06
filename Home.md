# Curatarr

**Personalized Plex recommendations powered by your watch history.**

Curatarr analyzes what you and your users have watched, then generates tailored recommendations that appear as Plex collections. It also creates external watchlists for content you don't own yet.

## Quick Links

- [[Installation]] - Get up and running
- [[Configuration]] - All config options explained
- [[External Recommendations]] - How the "What to Get" lists work

### Integrations
- [[Sonarr Integration]] - Auto-add TV recommendations
- [[Radarr Integration]] - Auto-add movie recommendations
- [[Trakt Integration]] - Sync watch history & export lists
- [[MDBList Integration]] - Export to shareable lists (Kometa/PMM)
- [[Simkl Integration]] - Anime-focused tracking & discovery
- [[Agregarr Integration]] - Plex collections with placeholders (via MDBList)

## Features

### For Your Library (What to Watch)
- **Per-user recommendations** — Each Plex user gets their own collection
- **Smart scoring** — Weighs genres, actors, directors, keywords, language
- **Recency boost** — Recent favorites influence recommendations more
- **Negative signals** — Dropped shows and poorly-rated content penalized

### For Acquisition (What to Get)
- **External watchlists** — Content NOT in your library that users would love
- **Streaming service grouping** — "Available on Netflix" vs "Need to acquire"
- **Sonarr/Radarr integration** — Push recommendations directly for download
- **Auto-cleanup** — Items removed when they appear in your library

## How It Works

1. **Analyzes** your Plex watch history per user
2. **Builds profiles** based on genres, cast, keywords, ratings
3. **Scores** unwatched library items against each profile
4. **Creates** Plex collections with top matches
5. **Generates** external watchlists for content you don't own
6. **Optionally syncs** to Trakt, Sonarr, Radarr

## Requirements

- Plex Media Server (admin access required)
- TMDB API key (free)
- Python 3.8+ (or Docker)

## Support

- [GitHub Issues](https://github.com/OrchestratedChaos/curatarr/issues) - Bug reports
- [GitHub Discussions](https://github.com/OrchestratedChaos/curatarr/discussions) - Questions & ideas
