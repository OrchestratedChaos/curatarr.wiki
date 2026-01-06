# Installation

## macOS / Linux

```bash
git clone https://github.com/OrchestratedChaos/curatarr.git
cd curatarr
./run.sh
```

The setup wizard runs automatically on first launch and guides you through configuration.

## Windows (PowerShell)

```powershell
git clone https://github.com/OrchestratedChaos/curatarr.git
cd curatarr
.\run.ps1
```

## Docker

```bash
git clone https://github.com/OrchestratedChaos/curatarr.git
cd curatarr
cp config/config.example.yml config/config.yml
# Edit config/config.yml with your details
docker compose up --build
```

For one-time runs:
```bash
docker compose run --rm curatarr
```

## Requirements

### Plex
- Plex Media Server with admin access
- [Plex Token](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/)

### TMDB
- Free API key from [TMDB](https://www.themoviedb.org/settings/api)

### Optional Integrations
- **Trakt** - Watch history import, discovery, list export
- **Sonarr** - Auto-add TV recommendations
- **Radarr** - Auto-add movie recommendations
- **MDBList** - Export to shareable lists (works with Agregarr/Kometa)
- **Simkl** - Anime-focused tracking and discovery

## First Run

First run takes 5-10 minutes to analyze your library. After that, runs are fast (using cached data).

The setup wizard will prompt you for:
1. TMDB API key
2. Plex URL
3. Plex token
4. Plex usernames
5. Library names
6. Optional: Trakt integration
7. Optional: Sonarr integration
8. Optional: Radarr integration
9. Optional: MDBList integration
10. Optional: Simkl integration

## Scheduling

For automatic daily updates, set up a cron job:

```bash
# Edit crontab
crontab -e

# Add this line (runs daily at 3 AM)
0 3 * * * cd /path/to/curatarr && ./run.sh >> logs/cron.log 2>&1
```

The setup wizard offers to configure this for you.

## Updating

Curatarr checks for updates automatically on each run. To update manually:

```bash
cd curatarr
git pull
./run.sh
```
