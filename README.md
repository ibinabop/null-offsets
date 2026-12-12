# NULL offsets

Per-game offset packs for the NULL multi-mod, served as static files.

```
manifest.json          version + SHA-256 for every pack
offsets/<game>.json    one pack per game id
```

## Client

`RemoteOffsets` resolves the base URL in this order:

1. `NULL_OFFSETS_URL` environment variable
2. `offsets_server.txt` next to the exe
3. `http://127.0.0.1:8787`

For GitHub Pages use:

```
https://ibinabop.github.io/null-offsets
```

At startup the client reads its cache, then refreshes `manifest.json` and only
promotes a pack whose SHA-256 matches. A bad download can never replace a good
cache.

## Games

| id | game | pack |
| --- | --- | --- |
| `free-fire-max` | Free Fire MAX (catalog id) | `free-fire-max.json` |
| `freefiremax` | Free Fire MAX (module id) | `free-fire-max.json` |
| `beachbuggy` | Beach Buggy Racing | `beachbuggy.json` |
| `streetchaser` | Street Chaser | `streetchaser.json` |

## Update a pack

1. Replace `offsets/<game>.json`.
2. Recompute its SHA-256 and update `manifest.json`.
3. Commit both files. Clients pick it up on the next refresh.

`127.0.0.1:8787` only works while the local Python server is running on the
same machine. It is not reachable from other users.
