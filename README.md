# Audiobookshelf Stack (ThinkCentre)

[Audiobookshelf](https://www.audiobookshelf.org) audiobook/ebook server running on the
ThinkCentre (`192.168.1.126`) via Komodo. Migrated from the NUC's `utilities_stack`
in July 2026.

| Service | Port | URL |
|---|---|---|
| Audiobookshelf | 13378 | https://listen.apps.hematic.net |

**Container paths are kept identical to the old NUC deployment** (`/config`,
`/metadata`, `/ebooks`) so the ABS database's library paths stay valid — do not
rename them.

## Data

| Mount | Contents |
|---|---|
| `/mnt/containers/audiobookshelf/config` → `/config` | ABS database/config (shared NAS mount — was a named docker volume on the NUC, converted during migration) |
| `${AUDIOBOOKS}/.metadata` → `/metadata` | Covers, cache, backups |
| `${AUDIOBOOKS}` → `/ebooks` | Audiobook/ebook library |

## Environment (`stack.env`)

| Variable | Description |
|---|---|
| `TZ` | Timezone |
| `PUID` / `PGID` | User/group IDs (match the old NUC deployment's values) |
| `AUDIOBOOKS` | Path to the audiobooks library mount on the ThinkCentre |

## Traefik

`listen.apps.hematic.net` → `http://192.168.1.126:13378` in
`traefik_stack/config/dynamic/combined-services.yml` (middlewares: `default-headers`).

## Migration runbook (NUC → ThinkCentre)

1. **Pre-checks on the NUC** (no downtime):
   ```bash
   # Where is the library mounted from, and what is $AUDIOBOOKS?
   docker inspect audiobookshelf --format '{{json .Mounts}}' | python3 -m json.tool
   findmnt <the /ebooks source path>
   # Size of the config volume (expect small)
   docker system df -v | grep audiobookshelf
   ```
2. **Pre-checks on the ThinkCentre**: port free + library mount present:
   ```bash
   ss -tlnp | grep 13378 || echo "13378 free"
   # If the audiobooks share isn't mounted yet (likely 192.168.1.90:/volume1/audiobooks):
   mkdir -p /mnt/audiobooks
   echo "192.168.1.90:/volume1/audiobooks /mnt/audiobooks nfs defaults,_netdev 0 0" >> /etc/fstab
   mount /mnt/audiobooks
   ```
   Set `AUDIOBOOKS` in this stack's Komodo env to that mount path.
3. **Stop on the NUC** — from here until step 6 the service is down (clients keep
   local progress and re-sync later):
   ```bash
   docker stop audiobookshelf
   ```
4. **Move the config volume onto the shared NAS mount** (run on the NUC — no ssh
   needed, the target is the shared mount):
   ```bash
   mkdir -p /mnt/containers/audiobookshelf/config
   docker run --rm \
     -v utilities_stack_audiobookshelf-config:/from \
     -v /mnt/containers/audiobookshelf/config:/to \
     alpine sh -c "cp -a /from/. /to/"
   ls /mnt/containers/audiobookshelf/config   # expect absdatabase.sqlite, etc.
   ```
5. **Deploy** this stack via Komodo on the ThinkCentre, then verify:
   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' http://192.168.1.126:13378   # expect 200
   ```
6. **Flip Traefik** (staged uncommitted in `traefik_stack`):
   `audiobookshelf` service `http://audiobookshelf:80` → `http://192.168.1.126:13378`.
   Commit, push, redeploy traefik.
7. **Verify**: log in at https://listen.apps.hematic.net, confirm libraries list and
   playback; check a mobile client syncs; Homepage widget (public URL + key) needs
   no change.
8. **Decommission** (after soak): remove the `audiobookshelf` service and the
   `audiobookshelf-config` external volume block from `utilities_stack/docker-compose.yml`,
   redeploy on the NUC, then `docker volume rm utilities_stack_audiobookshelf-config`.
   Unmount the audiobooks share on the NUC if nothing else uses it.

## Notes

- Never run both instances at once — same `/metadata` directory on the NAS.
- `.metadata` living inside the library share means covers/backups are already on
  the NAS — only the small config volume moves.
