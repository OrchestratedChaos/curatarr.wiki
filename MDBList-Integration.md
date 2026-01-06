# MDBList Integration

Export your recommendations to MDBList for use with Kometa/PMM and other tools.

## Why MDBList?

- **Shareable lists** — Share your recommendations with others
- **Kometa/PMM integration** — Auto-populate Plex collections from MDBList
- **Backup** — Keep a copy of your recommendations outside Plex
- **Cross-platform** — Access your lists from anywhere

## Setup

### 1. Get API Key

1. Create an account at [mdblist.com](https://mdblist.com)
2. Go to [Preferences](https://mdblist.com/preferences/)
3. Copy your API key

### 2. Run Setup Wizard

```bash
./run.sh
```

Follow Step 9 (MDBList Integration).

### 3. Or Manual Configuration

Create `config/mdblist.yml`:

```yaml
enabled: true
api_key: YOUR_API_KEY_HERE

# Sync behavior
auto_sync: true
user_mode: mapping
plex_users: [your_plex_username]

# List naming
list_prefix: Curatarr

# Replace list contents on each run (true) or append (false)
replace_existing: true
```

## Configuration Options

### `enabled`
Master switch. Set to `true` to enable MDBList integration.

### `api_key`
Your MDBList API key from [preferences](https://mdblist.com/preferences/).

### `auto_sync`
- `true` — Export to MDBList automatically after each run
- `false` — Disabled (manual mode)

### `user_mode`
How to handle multiple Plex users:

| Mode | Description | Lists Created |
|------|-------------|---------------|
| `mapping` | Only export users in `plex_users` list | `Curatarr Movies - {user}`, `Curatarr TV - {user}` |
| `per_user` | Create separate lists per Plex user | `Curatarr Movies - {user}`, `Curatarr TV - {user}` |
| `combined` | All users merged into one list | `Curatarr Movies`, `Curatarr TV` |

### `plex_users`
List of Plex usernames to export (for `mapping` mode):

```yaml
plex_users: [john]           # Just John
plex_users: [john, jane]     # John and Jane
```

### `list_prefix`
Prefix for list names. Default: `Curatarr`

Lists are named: `{prefix} Movies` and `{prefix} TV`

### `replace_existing`
- `true` — Clear list before adding (recommended)
- `false` — Append new items to existing list

## How It Works

1. After external recommendations are generated, MDBList export runs
2. Gets or creates lists named `{prefix} Movies` and `{prefix} TV`
3. If `replace_existing: true`, clears the list first
4. Adds all recommendations using TMDB IDs
5. Reports count of added items

## Using with Kometa/PMM

Once your lists are on MDBList, you can use them in Kometa/PMM:

```yaml
collections:
  Curatarr Movies:
    mdblist_list: https://mdblist.com/lists/username/curatarr-movies
    collection_order: custom
```

## Troubleshooting

### "Invalid API key"
Check your API key is correct. Copy it from [mdblist.com/preferences](https://mdblist.com/preferences/).

### Lists not updating
1. Check `auto_sync: true` in your config
2. Check `enabled: true`
3. Check logs for errors

### Empty lists
1. Make sure external recommendations are running
2. Check `plex_users` includes your username (for mapping mode)
3. Run manually to see output: `python3 recommenders/external.py`
