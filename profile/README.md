<p align="center">
  <img src="h0m3lab-logo.jpg" alt="H0m3Lab logo" width="160">
</p>

```
> H0m3Lab
> WHERE CURIOSITY MEETS COMPUTE._
```

**H0m3Lab builds small, practical, self-hosted software for people who run their own servers.**

Every project here started as a real problem on a real homelab: a TV history that kept getting lost,
a media library that kept growing, a daily wall of update and CVE noise. Each one was then cleaned up,
documented, and published so anyone who runs a home server can use it.

## Projects

| Project | What it does | Stack |
|---|---|---|
| [**Seenarr**](https://github.com/H0m3Lab/seenarr) | A permanent, self-hosted TV watch history. A Trakt replacement fed by Plex and Sonarr, stored in one SQLite file you own. | TypeScript, Fastify, React, SQLite |
| [**Leanarr**](https://github.com/H0m3Lab/leanarr) | Seed-aware library shrinker. Re-encodes old video to HEVC without touching any file a torrent still needs. Optional remote GPU/CPU workers. | Python (stdlib only), ffmpeg |
| [**Stackbrief - Powered by AI**](https://github.com/H0m3Lab/stackbrief) | A daily Docker update and CVE scan, sorted by AI into a short brief: what an agent can do, what needs you, and what nobody can fix yet. | Shell, Trivy, regclient, Claude Code |
| [**Codebrief**](https://github.com/H0m3Lab/codebrief) | A daily security brief for your own code: secrets in the git history, vulnerable dependencies, risky patterns from a real audit checklist, and unpinned or failing CI, marked new / still open / fixed. Only reads. | Python, gitleaks, osv-scanner, semgrep |
| [**Claude gateway**](https://github.com/H0m3Lab/claude-gateway) | Claude Code as one shared service for your self-hosted apps: any app posts a job and gets text back, while Claude keeps one memory of your setup. No shell, no host access. | Node.js, Claude Code |
| [**Twinarr**](https://github.com/H0m3Lab/twinarr) | Seed the torrents you already have on more trackers. Searches your other indexers daily for exact twins of what you seed and adds them on the same files, checked by qBittorrent before anything seeds. | Python (stdlib only), SQLite |
| [**map-drive**](https://github.com/H0m3Lab/map-drive) | "Map network drive" for Linux: connect a Windows or NAS share by its UNC path to a drive letter that reconnects after every restart and shows in the file manager sidebar. Needs only cifs-utils, no Samba. | Bash, systemd, cifs-utils |
| [**qbit-send**](https://github.com/H0m3Lab/qbit-send) | Send .torrent files from your Linux desktop to a remote qBittorrent: everything saved to Downloads goes by itself, or right-click "Send to qBittorrent" in Dolphin or GNOME Files. | Bash, systemd, curl |
| [**Splitarr**](https://github.com/H0m3Lab/splitarr) | Paste a YouTube link or upload a song, get the voice and the instrumental as two files in your synced folder. A Docker server plus a Windows GPU worker that splits with BS-RoFormer and falls back to the CPU. | Python, FastAPI, yt-dlp, audio-separator |
| [**Scribe-YT**](https://github.com/H0m3Lab/scribe-yt) | Paste a YouTube link or upload a video or audio file, get a word-for-word transcript with timestamps in your synced folder. A Docker server plus a Windows GPU worker running faster-whisper; a Careful mode marks the places a second model heard differently, never changing a word. | Python, FastAPI, yt-dlp, faster-whisper |
| [**Echo-VC**](https://github.com/H0m3Lab/echo-vc) | A voice clone at home: make a voice from a few of your own recordings, then type text and get it read in that voice, from a note to audiobook length, with pause and mood tags. A Docker server plus a Windows GPU worker running Qwen3-TTS; can also change a recording into the voice with Seed-VC. | Python, FastAPI, Qwen3-TTS, Seed-VC |
| [**Guardian for Unraid**](https://github.com/H0m3Lab/guardian) | An Unraid plugin: read-only hardware health of all your servers on one page, plus scripts and a page for a warm standby server you promote by hand, with previews, dry runs and failover drills. | Go, PHP, Bash, ZFS |
| [**S3 Container Manager**](https://github.com/H0m3Lab/s3-container-manager) | Your own S3 backup storage at home, on an Unraid server or a WD PR4100: uploads are locked against deletion, every app gets its own key, and a small web page shows the health. The page can only ask; the storage side decides. | Python (stdlib only), Shell, Versity S3 Gateway |
| [**GhostGate**](https://github.com/H0m3Lab/ghostgate) | *Experimental.* Tor for your home network: one browser through a proxy, or a whole computer through a gateway that never falls back to the normal connection. With an HTTPS dashboard. | Python (stdlib only), Bash, Tor, nftables |

## What we care about

- **Your data stays yours.** Plain files and SQLite on your own disk. No accounts, no telemetry, no cloud dependency unless you choose one.
- **Safe by default.** Report modes before write modes, fail-closed checks, backups before imports, append-only history.
- **Small and boring.** Few dependencies. Most apps start with one `docker compose up` and keep their settings in `.env`. Simple beats clever.
- **AI as a tool, not a pilot.** AI helps sort, explain, and write code. It does not act on your systems on its own.

## Contributing

Issues and pull requests are welcome on every project. Please read the
[contribution guide](https://github.com/H0m3Lab/.github/blob/main/CONTRIBUTING.md) first, and report
security problems privately through the **Security** tab of the affected repository
([security policy](https://github.com/H0m3Lab/.github/blob/main/SECURITY.md)).

All projects are MIT licensed.
