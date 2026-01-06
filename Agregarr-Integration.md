# Agregarr Integration

Curatarr works with [Agregarr](https://agregarr.org) to display your personalized recommendations as Plex collections with **placeholders** for items not yet in your library.

## How It Works

Agregarr is a Plex Collections manager that pulls lists from various sources (Trakt, MDBList, IMDB, etc.) and creates Plex collections. It can show "placeholders" for items you don't have yet, making it easy to see what to acquire.

Since Curatarr already exports to MDBList, and Agregarr supports MDBList as a source, you can connect them:

```
Curatarr → MDBList → Agregarr → Plex Collection (with placeholders)
```

## Setup

### Step 1: Enable MDBList Export in Curatarr

Run the setup wizard or manually configure `config/mdblist.yml`:

```yaml
enabled: true
api_key: YOUR_MDBLIST_API_KEY

auto_sync: true
user_mode: mapping
plex_users: [your_username]

list_prefix: Curatarr
replace_existing: true
```

Run Curatarr once to create your MDBList lists.

### Step 2: Get Your MDBList URLs

1. Go to [mdblist.com](https://mdblist.com) and log in
2. Navigate to your lists
3. Find the lists Curatarr created (e.g., "Curatarr Movies", "Curatarr TV")
4. Copy the list URL (e.g., `https://mdblist.com/lists/yourusername/curatarr-movies`)

### Step 3: Configure Agregarr

1. Open Agregarr (default: `http://localhost:7171`)
2. Create a new collection
3. Select **MDBList** as the source type
4. Paste your MDBList URL
5. Configure collection settings:
   - Enable placeholders for missing items
   - Set refresh interval (daily recommended)
   - Choose where to display (Home, Recommended, Library)

### Step 4: Enjoy

Your personalized recommendations now appear as a Plex collection. Items in your library show normally; items you don't have show as placeholders with posters and metadata.

## Benefits

- **Visual discovery** - See recommendations directly in Plex UI
- **Placeholder support** - Items not in library show what you're missing
- **Auto-updating** - Curatarr updates MDBList, Agregarr updates Plex
- **Radarr/Sonarr integration** - Agregarr can auto-add missing items

## Tips

- Set Curatarr's `replace_existing: true` to keep lists fresh
- Schedule both Curatarr and Agregarr to run daily
- Use separate MDBList lists for movies vs TV for cleaner collections

## Why MDBList Bridge?

Direct Agregarr API integration would require maintaining compatibility with a self-hosted app's API. Using MDBList as an intermediary is more stable since:

1. MDBList has a well-documented, stable API
2. Agregarr already supports MDBList natively
3. MDBList lists work with other tools too (Kometa/PMM, etc.)
