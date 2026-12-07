# Planned – Media Composer bin locks over Syncthing

Status: idea, not started (owner, 2026-12-07). Nothing below is built or tested.

Goal: share a Media Composer project (bins) between workstations through Syncthing. Bin locking (Media Composer Enterprise) must work across machines:
when one user opens a bin, every other user should see it locked as fast as possible. When two users open the
same bin before the lock arrives, both get a warning and must agree at once who keeps writing.

## What Syncthing offers (docs read 2026-12-07)

- `POST /rest/db/scan?folder=<id>&sub=<path>` – immediate scan of one path; the index update goes out to the other
  devices right after the scan. Scanning a path that no longer exists is valid and makes Syncthing notice the deletion.
- `fsWatcherDelayS` – the built-in watcher collects changes for 10 s (default) before scanning; can be lowered,
  no minimum documented. Deletions are delayed a further 1 min by the watcher – this would delay unlocking.
- `POST /rest/db/prio?folder=<id>&file=<path>` – moves a file to the top of the local download queue (receiving side only).
- Folder option `order` (pull order): `smallestFirst` makes tiny `.lck` files arrive before anything else.
- No per-file push or priority on the sending side.
- Syncthing writes to `.syncthing.<name>.tmp` and renames over the target – a bin is never half written.
- Conflicts: when two devices change the same file concurrently, the one with the older mtime is renamed to
  `<name>.sync-conflict-<date>-<time>-<deviceID>.<ext>`. Conflict copies are synced like normal files, so they
  reach every device. `maxConflicts` (default 10) limits copies per file.
- No file locking. A Syncthing lock is only a fast notice, never an atomic lock.

Expected latency on a LAN: about 1–3 s (estimate, not measured); more over relays or the internet.

## Design

1. **Fast lock propagation.** An FSEvents watcher on the project folder sees a new or deleted `*.lck` and calls
   `/rest/db/scan?sub=<path>` at once. This also skips the 1 min deletion delay, so unlocking is fast too.
   Optionally `order=smallestFirst` and `/rest/db/prio` on the receiving side.
2. **Detect double opens.** If A and B open the same bin within the latency window, both write `Bin.lck` with different
   content (different machine). Syncthing sees a concurrent change and renames one to `Bin.sync-conflict-…-<deviceID>.lck`.
   The conflict copy reaches both machines. Each Mountpoint instance watches its local folder for `*.sync-conflict-*.lck`
   and warns on its own – no coordination between machines needed.
   If the lock from A arrives before B opens the bin, Media Composer opens it read-only on B – no conflict, no warning. So the
   check covers exactly the race case.
3. **Warning content.** Bin name, both workstations, "both of you have write access to this bin – agree now who keeps
   writing". The other machine's name comes from the device ID in the conflict file name (map via `/rest/config/devices`)
   or from the `.lck` content itself (Media Composer shows "locked by …", so the name is probably in the file – to check).
   Same floating panel as the other guard alerts (`hidesOnDeactivate = false`), all four languages.
4. **Second stage: bin conflicts.** Also watch `*.sync-conflict-*.avb`. If both saved anyway, warn with the path of the
   conflict copy so nobody loses work (merge by hand in Media Composer).
5. **Clean-up.** When the bin is closed on both sides (no matching `.lck` left), remove the orphaned conflict `.lck`,
   otherwise the next open warns again. Note: the CLAUDE.md rule "never delete files" – this needs an owner decision
   (exception like `Sidebar.purge`, or move to trash).

## Limits

- The warning comes after a few seconds, not at once. It reports, it does not prevent. Usually enough because time
  passes between opening and saving – check the Media Composer autosave interval.
- An offline machine sees no lock and learns about the conflict only after reconnecting; by then there may already be an
  `.avb` conflict (stage 4 catches it).
- Stale locks: if Media Composer crashes, its `.lck` stays and is synced to everyone – the bin is locked everywhere until removed.
- Not equal to Avid NEXIS / shared storage: no atomic lock.

## Open questions – test with two machines before building

1. Does Media Composer create `.lck` files on a Mountpoint volume at all (network-drive mode, `alldrives 1`)?
2. What is in a Media Composer `.lck` (machine/user name, format)?
3. Does Media Composer check the lock only when opening a bin?
4. How does Media Composer react when Syncthing renames its own `.lck` while the bin is open?
5. Does Media Composer reload a read-only open bin when Syncthing replaces the `.avb` by rename?
6. Real latency LAN / internet with the scan call vs. the default watcher.
7. Where does Mountpoint get the Syncthing API key and folder ID (config.xml, or a setting)?
