# Fork Maintenance & Troubleshooting Guide (`dancoto/embyToLocalPlayer`)

This document captures how this Linux/KDE Plasma 6 Wayland HDR setup works, what this fork modifies on top of `kjtsune/embyToLocalPlayer`, and where to look first if an Emby or `mpv` update breaks something.

---

## 1. Architecture & Environment Overview

- **OS / Compositor:** Bazzite (Fedora atomic) / KDE Plasma 6 Wayland
- **Player:** Flatpak `io.mpv.Mpv` (`/var/lib/flatpak/exports/bin/io.mpv.Mpv`)
  - Flatpak user overrides: `org.freedesktop.Flatpak=talk` and `ENABLE_HDR_WSI=1`
  - Auto-loaded MPV config: `~/.var/app/io.mpv.Mpv/config/mpv/mpv.conf`, `input.conf`, `scripts/hdr-toggle.lua`
  - Host HDR toggle helper: `~/code/hdr/hdr-control.sh` (uses `kscreen-doctor`)
- **Service:** `~/.config/systemd/user/embyToLocalPlayer.service`
  - Runs `/usr/bin/python3 ~/code/hdr/embyToLocalPlayer/embyToLocalPlayer.py` (pure Python stdlib — resilient to OS Python upgrades).
  - Listens on `http://127.0.0.1:58000` only.
  - Local config lives in gitignored `embyToLocalPlayer-Linux.ini` (`chmod 600`, takes precedence over `embyToLocalPlayer_config.ini`).
- **Browser Extension:** Violentmonkey running `user_script/embyToLocalPlayer.user.js`
  - Custom `@match` restricted in Violentmonkey **Settings** tab to local Emby `http://<ip>:<port>/*`.
  - Auth token (`dev[api_token]`) stored in Violentmonkey's private `GM_setValue('etlpAuthToken')` store, sent via `X-ETLP-Token`.

---

## 2. What This Fork Modifies (Keep Preserved Across Rebases)

All fork changes live in a single commit on branch `audio-track-sync` (never merged into `main`):

| File | Purpose |
| --- | --- |
| `utils/data_parser.py` | Reads `AudioStreamIndex` from Emby `PlaybackInfo`, builds `audio_stream_map`/`sub_stream_map` (mpv 1-based `aid`/`sid` <-> Emby `MediaStreams` `Index`), preserves selections in `list_episodes`. |
| `utils/players.py` | Passes `--aid=<n>` to `mpv`, rejects media/subtitle args starting with `-` (option injection guard). |
| `utils/player_manager.py` | Polls live `aid`/`sid` from `mpv` IPC in `realtime_playing_feedback_loop` and sends `AudioTrackChange` / `SubtitleTrackChange` events on mid-video switches. |
| `utils/emby_api_thin.py` | Attaches `AudioStreamIndex` & `SubtitleStreamIndex` to `Sessions/Playing`, `Sessions/Playing/Progress`, and `Sessions/Playing/Stopped`. |
| `utils/http_server.py` | Removes wildcard CORS & Private Network Access headers (`OPTIONS` -> `403`), enforces `Host` check (`127.0.0.1:58000` / `localhost:58000`), requires `X-ETLP-Token` (`hmac.compare_digest` against `dev[api_token]`) on all `POST` requests, disables `/openFolder` & `/playMediaFile` unless `dev[enable_local_file_actions] = yes`, blocks `/send_media_file` when `http_server_token` is unset. |
| `utils/tools.py` | Replaces `os.system()` in `open_local_folder` with shell-free `subprocess.Popen([...])`. |
| `user_script/embyToLocalPlayer.user.js` | Sends `X-ETLP-Token` via `GM_getValue('etlpAuthToken')`, adds `"Set Local Server Auth Token"` menu item, handles `401`/`403` alerts, replaces `innerHTML +=` on `.strm` path with `createTextNode`. |
| `.gitignore` | Ignores `__pycache__/` and `*.pyc`. |
| `README.md`, `MAINTENANCE.md` | Fork setup, rebase workflow, and this maintenance guide. |

---

## 3. Likely Breaking Points After Emby / MPV Updates

Historical upstream fixes across Emby `4.8 -> 4.9 -> 4.10` show breakages happen roughly 1–2 times per major Emby release and cluster in these spots:

| Symptom | Most Likely Cause | Where to Inspect & Fix |
| --- | --- | --- |
| Clicking **Play** opens Emby's web player instead of `mpv` | Emby Web changed the `/PlaybackInfo?UserId` URL/method (e.g., POST JSON body instead of query params, or switched `fetch` -> `XHR`), or Violentmonkey `@match` no longer matches | `user_script/embyToLocalPlayer.user.js` (`unsafeWindow.fetch` / `dealWithPlaybackInfo` / `XMLHttpRequest.prototype.send`); check browser DevTools Network tab |
| `mpv` launches, but an error popup stays stuck on Emby Web | Emby Web renamed the "No compatible streams" dialog classes or button text | `user_script/embyToLocalPlayer.user.js` (`removeErrorWindows`) |
| `mpv` fails to open stream or picks wrong media version / external sub | Emby changed direct stream URL format (e.g. `4.8.0.40+` moved `stream` -> `original`), `MediaSources` layout (e.g. `4.9.5` non-admin multi-version change), or subtitle `DeliveryUrl` | `utils/data_parser.py` (`parse_received_data_emby`, `subtitle_checker`, `list_episodes`) and `log.txt` |
| `mpv` plays fine, but **Continue Watching / Watched** doesn't update | Emby tightened `Sessions/Playing*` payload validation or required fields, or `mpv` IPC failed to connect (`/tmp/pipe_name*.pipe`) | `utils/emby_api_thin.py` (`realtime_playing_request_sender`, `update_playing`, `update_stop`), `utils/player_manager.py`, and `log.txt` (`stop_sec=...`) |
| Emby **HTTP 401 / 403** alert on clicking Play | Missing or mismatched `dev[api_token]` between `embyToLocalPlayer-Linux.ini` and Violentmonkey `GM_getValue('etlpAuthToken')` | `grep api_token embyToLocalPlayer-Linux.ini` -> Violentmonkey menu -> **Set Local Server Auth Token** |
| Audio/subtitle dropdown selection in Emby ignored, or Now Playing shows wrong track | Emby changed `AudioStreamIndex` / `SubtitleStreamIndex` query param name or `MediaStreams` ordering | `utils/data_parser.py` (`build_stream_maps`, `parse_received_data_emby`), `utils/players.py` (`--aid`/`--sid`), `utils/player_manager.py` (`_sync_live_tracks`) |
| Stream fails with auth error in `mpv` | Future Emby update dropped `?api_key=` query auth on `/videos/...` | Pass `--http-header-fields=X-Emby-Token:...` in `utils/players.py` (`mpv_player_start`) |
| Playlist next-episode fails after Flatpak `mpv` update | `mpv` changed IPC `loadfile` command signature (happened in mpv 0.38) | `utils/players.py` (`playlist_add_mpv`) |
| Video plays in SDR / HDR doesn't toggle | Flatpak override lost, KDE `kscreen-doctor` output format changed, or `hdr-toggle.lua` not loading | Check `flatpak override --user --show io.mpv.Mpv`, `~/code/hdr/hdr-control.sh`, and `~/.var/app/io.mpv.Mpv/config/mpv/scripts/hdr-toggle.lua` |

---

## 4. Rebase & Update Workflow

Keep `main` untouched as a mirror of `upstream/main`; always work on `audio-track-sync`:

```bash
cd ~/code/hdr/embyToLocalPlayer

# 1. Fetch upstream and replay our custom commit onto upstream/main
git fetch upstream
git rebase upstream/main

# 2. Push rebased branch to fork
git push --force-with-lease origin audio-track-sync

# 3. Restart the background service
systemctl --user restart embyToLocalPlayer.service
systemctl --user status embyToLocalPlayer.service --no-pager
```

### Expected Rebase Conflict Hotspots
- Most upstream updates (Windows/PotPlayer, `.strm`, Bangumi/Simkl/Trakt) will rebase cleanly with zero conflicts.
- If a conflict occurs, it will most likely be in `utils/data_parser.py`, `utils/emby_api_thin.py`, or `user_script/embyToLocalPlayer.user.js`. When resolving:
  - Keep upstream's Emby compatibility fixes.
  - Keep our `AudioStreamIndex` -> `--aid` + live `aid`/`sid` sync, and **never drop** the security checks in `utils/http_server.py` (`X-ETLP-Token`, no wildcard CORS, `Host` check, non-empty `http_server_token`) or `utils/tools.py` (no `os.system()`).
- If `user_script/embyToLocalPlayer.user.js` changed, copy the updated file back into Violentmonkey's **Code** tab (your custom `@match` in **Settings** and your token in `GM_setValue` are preserved automatically).

---

## 5. Quick Health & Security Verification Commands

```bash
# 1. Service & logs
systemctl --user status embyToLocalPlayer.service --no-pager
tail -n 40 ~/code/hdr/embyToLocalPlayer/log.txt

# 2. Verify Flatpak mpv HDR overrides
flatpak override --user --show io.mpv.Mpv
# Expected: org.freedesktop.Flatpak=talk and ENABLE_HDR_WSI=1

# 3. Verify security hardening on 127.0.0.1:58000 (should print: ALL 6 SECURITY CHECKS PASSED: 403 401 401 403 403 200)
/usr/bin/python3 -c "
import urllib.request, urllib.error
def req(method, path, headers=None, data=None):
    r = urllib.request.Request(f'http://127.0.0.1:58000{path}', data=data, headers=headers or {}, method=method)
    try:
        with urllib.request.urlopen(r, timeout=3) as resp: return resp.status, dict(resp.headers)
    except urllib.error.HTTPError as e: return e.code, dict(e.headers)
s1, h1 = req('OPTIONS', '/openFolder', {'Origin': 'https://evil.example'})
s2, h2 = req('POST', '/openFolder', {'Content-Type': 'application/json'}, b'{\"full_path\": \"/tmp\"}')
s3, _  = req('POST', '/openFolder', {'Content-Type': 'application/json', 'X-ETLP-Token': 'wrong'}, b'{\"full_path\": \"/tmp\"}')
s4, _  = req('GET', '/send_media_file?file_path=/tmp/test.txt')
s5, _  = req('GET', '/', {'Host': 'evil.example:58000'})
s6, _  = req('GET', '/')
assert (s1, s2, s3, s4, s5, s6) == (403, 401, 401, 403, 403, 200)
assert 'Access-Control-Allow-Origin' not in h1 and 'Access-Control-Allow-Origin' not in h2
print('ALL 6 SECURITY CHECKS PASSED:', s1, s2, s3, s4, s5, s6)
"
```
