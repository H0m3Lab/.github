# H0m3Lab app blueprint

How H0m3Lab apps are designed: what matters, and what every app has in common. [STANDARDS.md](STANDARDS.md)
covers the repository (files, CI, releases, security review) and [AUDIT.md](AUDIT.md) the audit. This document
is the layer above: the product and the architecture.

It was written in 2026-12 from a review of every app the org has built: web apps, media tools, a sync service,
desktop installers, server plugins, an AI gateway and a family home app. Each rule here exists because at
least one app needed it, and most because something went wrong without it.

**MUST** = every new app, and existing apps when they are next changed. **SHOULD** = the default; leave it out
only with a reason written in the app's CLAUDE.md.

## 1. What matters (product principles)

1. **The user's data is the product.** Watch history, files, notes, settings: losing or silently changing them
   is the worst bug an app can have. Every other rule bends before this one.
2. **Keep both, never discard.** On a conflict, keep both versions and let the person choose. A restored or
   older copy never wins over newer data. Anything an import or sync is unsure of goes to a review queue, never
   to a guess.
3. **Look before you act.** Apps that change things outside themselves start in a *report* (dry-run) mode. Acting
   is a setting the owner turns on after the reports look right.
4. **Honest status.** "Unknown", "stale" and "unreachable" are their own states, never shown as OK. An unknown
   value is "not counted", never 0. A check that did not run never reports "fixed". A failure always leaves a
   record, so an old success never stays on screen.
5. **Explain, don't hide.** Every skipped, excluded or refused item carries a reason the owner can read.
   Anything unexplained is shown as a problem.
6. **Written for a non-technical owner.** Plain English, one clear sentence first, technical detail folded away,
   every error says what to do next.
7. **Small and boring.** As few dependencies as the job allows, one process per container, one version constant,
   no cleverness that the next maintainer (person or model) has to reverse-engineer.
8. **Reuse, don't duplicate.** A new feature uses the app's existing building blocks (people, tasks, reminders,
   trash, audit log) before it adds its own.
9. **Safe without a firewall.** Apps are public and run on networks we know nothing about. Defaults are safe with
   no reverse proxy in front.
10. **AI advises, code and people decide.** AI output is untrusted input. The part with privileges has no AI, and
    the AI has no privileges.

## 2. The common feature set

What a typical H0m3Lab app ships with. A new app SHOULD have all of these that fit.

| Feature | Notes |
|---|---|
| **Status page** | One plain sentence, next and last run, a **Run now** button, recent items with status words, run history |
| **Settings page** | Behaviour settings, with pick-lists filled live from the connected apps and help text per field |
| **Built-in login** | First visitor creates the admin login, then everyone signs in (section 6.1) |
| **Built-in backup** | The app backs itself up to S3 storage or a folder, and can prove the backup restores (section 5.4) |
| **Report mode** | Default for anything that acts on other systems or files |
| **Run history** | A `runs` table (start, finish, trigger, counts, error) shown on the status page |
| **`/health`** | Open, no secrets, touches the database; used by the container healthcheck and uptime monitors |
| **CLI verbs** | `status`, `once` (one run now), `reset-login`, plus admin verbs (`set-password`, `user ...`) run inside the container |
| **Version in the footer** | `App X.Y.Z · by H0m3Lab`, from the one version constant |
| **Dark mode** | `prefers-color-scheme` CSS variables |
| **Example config** | `.env.example` and `docker-compose.example.yml` with placeholders; the real files are git-ignored |
| **Status file (optional)** | A small JSON contract (`<app>-status/1`: kind, generated_at, state, headline, lines) other apps may read; an unknown or missing file gives one line, never a hard dependency |

## 3. Shape and stack

- One language per app, chosen by the job. Today: Python 3.12+ standard library for small services and tools,
  Node 22 + TypeScript + Fastify (+ React/Vite) for larger web apps, bash for desktop tools, Go for host
  plugins, .NET for desktop sync clients.
- Small apps are **one file** with commented sections (`# ---- config`, `db`, `web`, `jobs`). Larger apps have
  one module per domain or integration (`services/<name>`), one config file, one db file, one routes file.
- Heavy work goes to **pinned external tools** (ffmpeg, scanners, CLIs) run as child processes or throwaway
  containers, not to large libraries.
- Keep the **internal name stable** when the display name changes (package, database file, container name).
- Scripts are sourceable for tests: `if [ "${BASH_SOURCE[0]}" = "$0" ]; then main "$@"; fi`.

## 4. Configuration

- **Environment variables** for deployment and secrets: URLs, ports, paths, tokens, keys. Read in **one place**
  (`config.ts`, `Config` class, top of the script), each with a safe default.
- **Settings saved in the database** for behaviour the owner tunes (mode, run time, targets, windows). Saved
  values **win over the environment**; the environment is only the starting default. Secrets stay in env or
  in sealed form (below).
- **One table drives the settings**: key → (default, type, label, help). The same table builds the form,
  validates input (`enum`, `int:lo:hi`, `bool`, `text`) and supplies defaults. Saving keeps the valid fields
  and says "Saved, except: ..." for the rest.
- **Fail closed at start-up.** A missing required secret, a short key, a malformed time, a too-wide proxy range:
  the app refuses to start with a clear message. A bad value never silently falls back to something else.
  An app that is not set up yet shows a "Not set up" page, never a crash.
- **Off by default**: new features, optional integrations (hidden when unset), destructive automation, anything
  experimental. With a lab flag off, the code path is unchanged.
- Secrets entered in the UI are stored **sealed** (AES-GCM with a key from env), are write-only in the UI and are
  never sent back to the browser.
- Values Compose would mangle (`$`) are passed base64-encoded (`*_B64`).
- Every new setting gets: a default in code, a line in `.env.example`, a README row, a CHANGELOG line.

## 5. Data and database design

### 5.1 Engine and files

- **SQLite** for single-user apps (WAL, `foreign_keys=ON`, `busy_timeout`, connection timeout 30 s+).
  **Postgres** when there are many users or households. Plain **JSON files** for small tools.
- One data folder per app (`/data` or `/config`), documented as "back this up". Scratch space (`/work`) is
  separate and needs no backup.
- **Atomic writes**: temp file next to the target, fsync, rename. Refuse symlinks for output paths.
- One run at a time: a lock (`flock -n`, a non-blocking run lock, a lease) wherever two triggers could overlap.

### 5.2 Schema and migrations

- Numbered SQL migrations (`NNN_name.sql`), each in a transaction, recorded in `schema_migrations`, run at start
  before anything else touches the database. Small apps may use `CREATE TABLE IF NOT EXISTS` plus additive
  `ALTER TABLE ADD COLUMN` steps tagged with the version that added them.
- **Never edit a released migration**, only add one. Each migration starts with a comment: why it exists, the
  date, and the access rule it implies.
- **Additive releases**: new tables and nullable columns; no renames, moves or rewrites of existing data in the
  same release. Old columns are removed in a later clean-up release. This keeps a code-only rollback possible.
- The migration runner **tolerates a newer schema** (rows with no file are ignored), so the previous image still
  starts after an upgrade.

### 5.3 Modelling

- **IDs**: UUIDs for records in multi-user apps; natural keys where the world provides one (info-hash, file path
  + size + mtime, external provider ID). Never match on titles.
- **Timestamps**: `created_at` / `updated_at` in UTC, one ISO format everywhere (string ordering depends on it);
  `created_by` / `updated_by` where several people write.
- **Idempotency keys** make every import and action safe to repeat: `UNIQUE(source, source_key)` with
  insert-or-ignore, `legacy_id` on imported rows, `client_event_id` for client/server pairs. "Already exists"
  is success on a retry.
- **Append-only events, derived state.** Where history matters, store events (`watch_events`) and compute the
  current state in a view with an explicit precedence rule (e.g. a manual change beats a later import of old
  data). Snapshots of other systems are kept apart from the app's own history.
- **History tables**: `runs` for jobs, revisions for edited content (one snapshot per author per 10 minutes),
  trimmed to a fixed size or age.
- **Soft delete and tombstones**: `deleted_at` (partial indexes `WHERE deleted_at IS NULL`), a trash with
  retention, a full JSON snapshot for big deletes so they can be undone, and a tombstone list so a sync never
  re-creates what the owner deleted. Items gone from a source are flagged (`orphaned`), not deleted.
- **Foreign keys protect history**: `ON DELETE RESTRICT` toward history tables, so a bug cannot cascade it away.
  Links to optional records are nullable with `ON DELETE SET NULL` plus a name snapshot. Composite
  `(tenant_id, id)` keys stop cross-tenant links.
- **Optimistic locking** on edited content: a `version` column checked against the client's base version;
  a mismatch is 409 and the UI offers "Load theirs / Keep mine".
- **Single-row tables** (`id INTEGER PRIMARY KEY CHECK (id = 1)`) for one-of-a-kind state such as the login,
  which makes "first one wins" atomic.
- **Money** as `numeric(12,2)` (never float), one authoritative total, breakdowns labelled as breakdowns, each
  item counted once.
- **Audit log** with no foreign keys (it outlives what it describes): who, session, client (web, mobile, AI,
  system), item, action. Private items are logged without their name. Kept for a fixed period.
- **Secrets at rest** only as hashes: passwords (PBKDF2-SHA256 600k, scrypt or argon2), session tokens and API
  keys (SHA-256), with `last_used` and `enabled` on keys.
- **Integrity** for data that must not drift: content hashes on files, a hash-chained journal with a scheduled
  audit, a marker that proves the right storage is mounted.

### 5.4 Built-in backup

**MUST** for every app that keeps data its owner cannot easily recreate: the app can back itself up, without help
from a script on the host. An app that keeps nothing worth saving (a cache, a converter, a gateway) says so in one
line in its CLAUDE.md instead. Every review asks this question.

- **Where to**: any **S3-compatible storage** (address, bucket, key) or a **folder** (a mounted share or disk). An
  app offers at least one; S3 is preferred, because its storage can lock copies against deletion. Never one fixed
  vendor or address.
- **Everything needed to rebuild**: a consistent database copy (the database's own dump or online backup, never a
  plain copy of a live file), checked after it is made; the user's files; the settings. Not scratch space or caches.
- **Encrypted before it leaves the app** when it goes to S3 or off the machine. The passphrase is kept by the owner
  outside the app and the backup, and the app says so when it is set.
- **Own bucket or folder and own key per app**, so one app cannot read or damage another's backups. The key cannot
  permanently delete locked copies. Recommend a bucket with versioning and Object Lock.
- **Test before save**: the destination is tried when it is entered. For a folder, also check that the share is
  really mounted: a missing mount must fail, not fill the local disk.
- **Schedule, Back up now, and how long copies are kept**, on the settings page. Old copies are removed only after a
  new one has succeeded.
- **Honest status**: last good backup, its size and where it went; "no backup set up" and "last backup failed" are
  shown plainly, and an old success never hides a newer failure.
- **A backup counts only once it has been restored**: a restore test the owner can run from the app, which never
  touches live data, plus written steps to rebuild the app on an empty machine.

The app's own backup comes on top of a whole-server backup; it does not replace one.

## 6. Security model

The pattern checklist in [STANDARDS.md](STANDARDS.md#security-review) applies in full. These are the designs
that satisfy it.

### 6.1 Login

- **Every page except `/health` (and `/version`) needs a login.** No app ships with an open UI.
- **First-run setup**: with no login yet, every page redirects to `/setup`, where the **first visitor creates the
  admin login** (user name + password of at least 12 characters, typed twice). The insert is atomic (single-row
  table); a second attempt goes to `/login`. While no login exists, `/setup` answers only under an IP,
  `localhost` or a configured name, so a DNS-rebinding page cannot claim it. Release notes say "create the login
  right after updating".
- **Recovery**: a `reset-login` CLI verb inside the container clears the login; the next visitor creates a new one.
- **Passwords**: slow hash (PBKDF2-SHA256 600k / scrypt / argon2), constant-time compare of user name *and*
  password as bytes, one shared error message for a wrong user or password.
- **Sessions**: an HMAC-signed cookie keyed by a per-login secret, or a random token stored only as its hash.
  `HttpOnly`, `SameSite=Strict` (or Lax with the custom-header CSRF rule), `Secure` when the request came over
  https, 30 days. **Sign-out and every security change (password change or reset, 2FA off, account disabled)
  rotate the key or end all other sessions.**
- **Attempt limit**: check and count in **one locked step before the slow hash**; 10 attempts per address per
  15 minutes. Behind a proxy, opening the app by IP still works during a lockout.
- Multi-user apps add roles per tenant (admin, editor). Admins manage accounts but cannot read private content.

### 6.2 Requests

- The auth check runs **before** the handler, on the route the router actually matched, never on the raw path
  (encoded paths such as `/%61pi/` bypassed a raw-path check).
- Keep a **route list** in the code: each route and the check it passes (none, login, token, same-origin).
- **CSRF**: every state-changing request checks same-origin (`Origin`/`Referer` against `Host`) or requires a
  custom header (`X-<App>: 1`) that a cross-site page cannot send without CORS. CORS is never enabled.
- **Host check**: without a login, and on `/setup`, answer only under an IP, `localhost` or `ALLOWED_HOSTS`
  (421/403 otherwise). When a new proxy name is added, it is added to `ALLOWED_HOSTS` in the same change.
- **Forwarded headers** (`X-Forwarded-For` and `X-Forwarded-Proto`) are trusted only from proxies named by IP or
  CIDR (`TRUSTED_PROXIES`); `true` and hop counts are refused at startup. The scheme used for the `Secure` cookie
  and the same-origin check comes from one `scheme()` helper; the same-origin check compares scheme and host.
  Rate limits key on something the client cannot choose. Every login path (including legacy Basic auth) shares
  the attempt limit.
- **Limits**: body size per route (forms 64 KB, uploads by need); a missing, negative or oversized
  `Content-Length` is refused (413, connection closed), never truncated; a **chunked body is refused (411)** unless
  the route streams it with a byte cap; a server read timeout (30 s) so a slow client cannot hold a thread.
- **Secret before body**: a route whose credential is in the URL or a header (webhooks) checks it in a
  pre-body hook, so a wrong URL costs nothing.
- **Transport**: anything that carries a credential (workers, clients, install one-liners) uses HTTPS by default.
  Plain HTTP only with an explicit `--allow-http` style opt-in and a warning; an `https://` URL never falls back.
- **Headers**: CSP, `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Cache-Control: no-store` on pages
  with private data. Framework doc pages (`/docs`, OpenAPI) off.
- **Errors**: one JSON error shape; 5xx shows a generic message and logs the detail.
- **Uploads**: stored under generated keys, not user file names; served inline only for an allow-list of types.

### 6.3 Secrets

- Only in `.env`, a 0600 file, the OS keyring, or sealed in the database. Never in git, never on a command line
  (`curl -K -`, stdin, `password@-`, an environment variable for a child), never in a URL that gets logged (send
  tokens in headers). **Capability URLs** (webhook, heartbeat, ntfy topic) are secrets: same rules.
- Log redaction matches the decoded path in any case (an encoded `/%61pi/.../webhooks/<secret>` was logged in full).
- Logs and error texts pass through a `redact()` helper that strips API keys, tokens and passkeys from URLs
  and messages.
- Child processes get a **minimal environment** (`child_env()` allow-list), never the parent's. Every child
  process starts through one wrapper (`run_child()` / `popen_child()`), and a test fails if a direct
  `subprocess.run`/`spawn` call appears outside it. Media parsers (ffmpeg, ffprobe, mkvmerge) read hostile files:
  they never see keys.
- Temp files holding a secret are made fresh (`mktemp`, `umask 077`, never reusing a leftover file) and removed
  by a trap on exit and signals.
- Secrets shown in a UI are shown once (keys) or only behind the login (worker tokens).
- "Test before save" for pasted credentials.

### 6.4 Untrusted input

Everything from outside is hostile: file names, image labels, release notes, tracker and API data, webhooks,
status files from other apps, uploaded documents, AI output.

- Never build code from data: no `sed` programs, shell strings or SQL from input (`awk -v`, parameters, argv
  arrays). Escape `%`/`_` in SQL `LIKE`.
- Validate with a pattern before use (`^[a-z0-9-]{1,40}$` for job names, image-reference regex, `HH:MM`), refuse
  control characters and newlines (they inject lines into config and unit files), cap lengths.
- Options passed to other programs go through an allow-list, checked on save, before use, and again where they
  are used (for example in a worker). Parse lists **one entry at a time** (`for item in text.split(":")`), never
  by splitting on several separators and taking every second word (a flag without `=` hid the next option).
  Where a copy of the check lives in a second program, both copies share one list and one test file that
  imports both.
- Paths from outside are checked to stay inside their folder (no leading `/`, no `..`, no empty parts).
- Outgoing fetches use an allow-list of sites (SSRF), also for URLs that arrive inside API responses, indexer
  results or feeds: https only, no user/password in the URL, redirects refused (or re-checked hop by hop), a
  content-type check and a byte cap while streaming.
- Host matching uses one `host_in()` helper: parse the host (URL parser, `ipaddress`), then exact or sub-domain
  match. Never a substring (`s in host`), glob (`127.*`) or bare `endswith`, also not in settings pages.
- Random sampling for verification uses a fresh secure random draw each time; fixed positions can be gamed.

### 6.5 Least privilege

- Apps read other systems **read-only** unless writing is their job.
- A privileged part exposes only the verbs it needs: a forced-command SSH key with fixed verbs and a strict
  argument pattern, a root-only unix socket behind an allow-list proxy, a reader interface with only read calls
  and a test that fails the build if a write call appears.
- Privileged code never runs from a writable location, never follows symlinks, and verifies anything it
  downloads (hash, signature, or TLS from the matching release tag; never a downgrade).
- AI agents that read untrusted content get an allow-list of paths; each deny rule is proven per tool (Read,
  Grep, Glob, shell) with a canary file, and their output is scanned for the agents' own login values before
  it is published.
- Config filters that can only make things **stricter** (keep known lines, append fixed deny rules).
- Unsupported setups that would weaken a guarantee are refused, not worked around.

## 7. Jobs, schedulers and workers

- **Scheduler**: a loop that wakes every minute or so, re-reads the saved run time and fires once per slot
  (`last_fired`), so a changed setting applies at once and timers don't drift with the clock. Run now and the
  schedule share one non-blocking lock; a second press says "already running".
- **Queue**: status columns (`queued → working → done | failed | kept | skip`) or one promise chain. Each job is
  isolated (try/except or try/finally) and the chain ends in error handling: **one bad item never stops the run**.
  A worker loop wraps each iteration, and a state change (`queued → working`) is checked and made in one locked
  step, so a delete at the same moment cannot kill the thread. Queues have a cap (429 when full).
- **A failure is never a result**: when the list of things to check (repos, torrents, files) cannot be fetched,
  the run keeps every earlier finding and state as it was and reports the problem. It never reads "nothing
  found" as "everything fixed".
- **Child processes**: handle `error` on the process and on its stdin (a child that quits early makes the write
  fail with EPIPE, which crashed a Node server), answer once from whichever comes first (`error` or `close`).
  But systemic failures (target unreachable, forbidden) stop the batch and leave the remaining items untouched.
- **Final states stay final**: `done`, `kept` and `protected` are never retried unless the input changes; a scan
  recognises the app's own output and does not judge it again.
- **Restarts**: at start, runs left `running` are marked "Interrupted by restart"; held jobs go back to the queue.
- **Retries**: exponential backoff on network errors, 429 and 5xx; after an error the next try comes sooner than
  the normal interval; a circuit breaker after repeated failures that the owner clears. A desired-state
  reconciler never restarts something the owner stopped.
- **Timeouts on everything**: every HTTP call and child process. A stuck child gets SIGTERM, then SIGKILL. External
  APIs can freeze for minutes: use long timeouts with a few retries.
- **A timeout is not a failure**: the request may have succeeded. Reconcile (look for the result) before sending it
  again.
- **Clean-up and settle steps run in `finally`**, also after a failed run.
- **Remote workers** (for example a GPU PC): the worker only makes outgoing calls (claim → download input →
  upload result → progress / fail). The server is the authority and repeats every safety check itself.
  - Leases with an expiry, extended by progress; expired jobs go back to the queue.
  - An attempt number fences late answers from an expired claim.
  - Too-old workers get no jobs.
  - Token in a header, compared in constant time; an empty token disables the worker API.
  - Workers check every field from the server before it reaches a path or a command line.
- **Quotas**: queue caps, minimum free space before a job, time windows, low CPU priority.

## 8. Talking to other apps

- Prefer the other app's API, read-only. Set behaviour explicitly instead of relying on its defaults (a changed
  default silently changed results once).
- **Webhooks are prompts only**: re-read the details from the source, answer at once, and keep a periodic
  reconciliation that catches anything missed. A spoofed or repeated webhook cannot invent data.
- **Read everything before writing anything**, so a failure part-way changes nothing. An empty list from a working
  source is treated as a fault, not as "everything was deleted".
- Before creating something in another app, look for an existing entry and reuse it.
- Follow-up calls that are nice to have are best effort: they never fail the main request.
- Parse responses leniently (formats change between versions) and classify errors by cause, so "file name has a
  comma" is not reported as "server unreachable".
- Space calls to rate-limited APIs globally.

## 9. Data safety for actions

Apps that change files, torrents, media or other systems follow all of these.

- **Report mode first** (section 1.3). Every new behaviour starts as `off` or `report`.
- **Fail closed**: if a safety input cannot be read (the torrent client is down, the mount marker is wrong),
  everything counts as protected and nothing is touched.
- **Verify before act**: the result must prove itself (strict file-list match, hash, duration and track counts,
  quality floor, minimum saving) before it replaces anything.
- **Check again right before the destructive step**: size, mtime, still-in-use, after any long copy.
- **Atomic publish**: write a hidden temp name next to the target, then rename. Sync tools and media servers never
  see a half-written file.
- **Never overwrite**: refuse, or add `(2)`. Never touch the source or original; read source data read-only.
  Removing history never removes output files.
- **Bulk-delete guard**: deletes above a count or share (for example 200 files or 50%) wait for the owner.
- **Destructive automation** (trash auto-empty and similar) is opt-in, has a grace period after it is turned on,
  shows a preview of the next run, runs in its own transaction with re-checks under lock, and writes an audit
  row per item.
- **A partial or interrupted removal is never read as a delete**; anything not looked at is "unknown", not
  "deleted".
- **Imports**: a dry run, a full database copy before writing, then a comparison with the source that lists every
  difference. Possible duplicates are flagged for the owner, never auto-merged on a partial key.
- A settings change counts as applied only after reading it back from the live system; the undo is read back too.

## 10. AI

- **Cloud AI through one shared gateway** (`POST /ask {job, input}`, bearer key): file tools only, inside its own
  workspace; no shell, network, host or Docker access. The app's job prompt ships as a Markdown file in the
  calling app's repo. Input is wrapped and treated as hostile; the AI may not edit its own instruction files
  (otherwise one injected input becomes a standing instruction).
- **Local models for private documents**: extraction of personal files (receipts, recipes, papers) runs on a
  local model on an internal-only network, never in the cloud.
- **AI output is untrusted**: models obey text planted in documents. Code validates the format and the values,
  a person reviews before anything is saved ("to review"), and a plain fallback exists when the AI fails. AI
  reports are "leads, prove each one before fixing".
- **Leak guard**: AI-written reports are checked for credential values and token shapes before they leave the
  machine, and withheld if they contain any.
- **AI connectors into an app** (MCP and similar): the connector calls the app's own API as the requesting user,
  so every visibility rule applies; then removes private and locked items; then sends only fields on a per-module
  allow-list (a new field is not sent until it is listed). AI writes are marked `via: ai`, identical retries are
  de-duplicated, and AI access goes into the audit log. A test keeps a baseline of every field sent to the AI.
- **AI auditors** run read-only (read-only sandbox, no home folder, write-protected clones) and their output only
  advises.

## 11. UI

- Server-rendered HTML (every value through `esc()`), or a small SPA served by the same server. Self-hosted fonts
  (Montserrat titles, Playfair Display body in branded apps; system UI font for app chrome).
- Works at phone width (100dvh, safe-area insets, controls that appear on hover stay visible on touch) and in dark
  mode.
- **Status in words, not just colour**: icon plus text; grey means unknown and is never a pass; checks older than
  a minute turn grey; each check can say what green does and does not mean.
- Live pages refresh (meta refresh or polling every few seconds) only while something is running.
- Save state shown inline (saving / saved / conflict / error with "Try again").
- An error boundary per page with a calm message and a way out. Messages are plain English and say what to do
  ("Cannot reach qBittorrent: check QBIT_URL").
- Accessibility basics: every field has a label, status changes use `role="status"`, charts and progress bars have
  labels.

## 12. Installers and desktop clients

- Install per user without admin rights where possible; ask for elevation only for the step that needs it, and
  label each password prompt clearly.
- **Install is idempotent**; upgrading over the top keeps settings and sign-in.
- **Removal restores what install changed** and removes only what the tool created (marker comments, byte-identical
  edits of shared files checked by hash, backup before the first edit, restore on mismatch). User data and logs
  are kept and their location is shown; deleting them is a separate opt-in.
- Verify before committing a change (test-mount once, roll back everything if it fails).
- Windows installs lock down the install folder (it inherits writable rights from the drive root) and run services
  under the least account that works, not SYSTEM. Locking means **taking ownership** (`takeown /A /R` +
  `SetOwner(Administrators)`) as well as replacing the rules: an account that created the folder first stays owner
  and can give itself access back. A folder an earlier run did not lock is emptied before anything runs from it;
  an elevated installer never runs a `python.exe`/`ffmpeg.exe` that was already there.
- Clients store tokens in the OS keyring (0600 file if there is none) and verify self-updates by hash.

## 13. Packaging and deployment

- **Container MUST**: non-root user, `read_only: true` with `tmpfs` for `/tmp`, `cap_drop: [ALL]`,
  `no-new-privileges`, a `HEALTHCHECK` on `/health`, capped json logs, `restart: unless-stopped`.
- SHOULD: memory and PID limits, a minimal or multi-stage image with package managers removed, tini as PID 1,
  base images and tools pinned (digest or exact version), no auto-updater.
- Bind published ports to a LAN address, or publish none and sit behind the proxy on a shared Docker network.
  Internal services (databases, AI, local models) live on internal-only networks.
- Mount media read-only when the app only reads it.
- Secrets that unlock backups (master keys, passphrases) live outside the data backup.
- A heartbeat URL is called only after a successful run, for push-style uptime monitors.

## 14. Release and rollback

- Start from what is live (the running image may be ahead of git), build only from committed code, ship the exact
  tested image.
- Before each deploy: a snapshot of the data, the previous image tagged `pre-<version>`, a database dump where
  there is a database, and a written rollback step.
- Never restart an app in the middle of a job it cannot resume; wait for idle.
- Push the release tag before deploying when workers fetch code by tag. Tag only after the commit landed.
- After deploying, confirm the running copy contains the change (a version endpoint, or grep the running
  container): a build from the wrong folder silently rebuilt old code once.
- After deploying, check like a user: the names it is opened under, the proxy in front, monitors and other apps
  that call it. A new check must not lock out the owner.
- Rollback order: code-only first, then the affected tables, a full restore only with the owner's OK.
- Update scripts copy first, build, verify, and roll back automatically on failure; rollbacks run the same
  verification. Changelogs carry an **Upgrade** section when the owner must do something.

## 15. Testing

- Unit tests with throwaway state: a temp data folder, a real server on port 0, fake clients that act out slow,
  busy, lost and timed-out answers.
- **Every security claim has a test that tries to break it** (the rule from STANDARDS.md): encoded paths, rebinding
  Host names, parallel login attempts, oversized forms, chunked bodies, path escapes, internal URLs, a canary secret
  that must never be printed, a child that quits early, an API that is down. Each fix ships with the test that
  failed before it.
- **Test the wiring**: besides testing a security helper, test that the program calls it (end to end, or a test
  that fails if the call is removed).
- Rules tested with must-flag and must-stay-quiet cases.
- Risky rules (sync conflicts, keep-both) proven in a pure model test before product code.
- Live checks against the running app use throwaway users and tenants, never real data, and clean up after
  themselves.
- Desktop and network behaviour is tested on disposable VMs, with results labelled "VM, not physical hardware".
  Leak tests include a positive control.
- UI changes get headless-browser screenshots at phone and desktop width.
- Tests also run inside the built image.

## 16. New app checklist

- [ ] Principles in section 1 written into the app's CLAUDE.md where they apply (what is the user's data, what may
      it change).
- [ ] Status page, settings page, Run now, run history, `/health`, version footer, dark mode.
- [ ] First-run admin login, `reset-login`, attempt limit, sessions rotate on sign-out.
- [ ] Route list with the check per route; CSRF and Host checks; request limits and timeouts.
- [ ] Config in one place, fail closed at start, settings table with types, `.env.example`.
- [ ] Data folder, migrations, idempotency keys, history table, atomic writes, locks.
- [ ] Report mode and the data-safety rules in section 9 for anything that acts.
- [ ] Timeouts on every call; one bad item never stops a run; restarts recover.
- [ ] Container hardening from section 13; example compose.
- [ ] Built-in backup to S3 or a folder with a passed restore test (section 5.4), or one line in CLAUDE.md why the
      app has nothing to back up.
- [ ] Tests for every "can't", run in CI and inside the image.
- [ ] Repository files and CI from [STANDARDS.md](STANDARDS.md); full audit per [AUDIT.md](AUDIT.md) before `v0.1.0`
      goes public.
