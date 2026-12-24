# Security audit procedure

How any agent (Claude, Codex, Antigravity) or human audits an H0m3Lab repository. Required before every
minor release (`vX.Y.0`), done by a model that did not write most of the code (see
[STANDARDS.md](STANDARDS.md#security-review)). Also run it whenever an outside report arrives.

The goal is the attacker's view of the **whole** repository, not a review of the latest diff.

## 1. Scope and threat model

- Read the README, CLAUDE.md and the deployment example. Write down what the app protects (data, files,
  credentials, other systems it can reach) and who can reach it.
- Threat model: the repo is public and runs on networks we know nothing about. Assume any device on the
  same network may be hostile, and that a browser on that network may load a hostile web page.
- Inputs from outside (release notes, file names, tracker data, webhooks, AI answers) are hostile too.

## 2. Inventory

Make these lists in the report before looking for bugs:

- **Routes / entry points:** every HTTP route, CLI command, scheduled job and webhook, with the check it
  passes (none / login / token / same-origin) and **where** the check happens relative to the handler.
- **Secrets:** every credential the app reads, where it comes from, and every place it is printed, logged,
  rendered in a page, passed to a child process or put on a command line.
- **Privilege boundaries:** child processes, containers, services running as root/SYSTEM, downloaded code.
- **Claims:** every sentence in code comments and docs that says something cannot happen.

## 3. Pattern checklist

Check each item across the whole codebase:

- [ ] Every route that changes state or shows a secret requires a login or token; the check runs first, on
      the route the router matched (try `/%61pi/...`-style encoded paths). The default install has a login.
- [ ] Form posts check same-origin. Without a login, the UI answers only under an IP, `localhost` or
      configured names (DNS rebinding).
- [ ] Tokens and passwords are compared in constant time.
- [ ] Forwarded headers (`X-Forwarded-For`, `X-Forwarded-Proto`, `trustProxy`) are trusted only from a named
      proxy; the same-origin check compares the scheme as well as the host.
- [ ] Every way to log in (including optional Basic auth) has the attempt limit.
- [ ] Credentials and tokens never travel over plain HTTP by default (workers, installers, clients); plain
      HTTP needs an explicit opt-in flag and an `https://` URL never falls back silently.
- [ ] Rate limits key on something the client cannot choose.
- [ ] Secrets never go on a command line (`ps`, `/proc/<pid>/cmdline`): use stdin, `curl -K -` or 0600 files.
      URLs that grant access (webhook, heartbeat, ntfy topic, anything with a token in it) count as secrets.
- [ ] Child processes get a minimal environment (allow-list), never the parent's whole one, and every
      child-process call goes through that one helper (grep for direct `subprocess`/`spawn` calls).
- [ ] Options or text passed to another program (ffmpeg, shell, SQL `LIKE`, systemd/fstab units) go through
      an allowlist or are escaped; control characters are refused. Lists are parsed one entry at a time
      (try an entry without `=`, a leading separator, mixed case), and every copy of the check (server and
      worker) uses the same list.
- [ ] Size limits count the bytes actually read: try a chunked body with no `Content-Length`. A secret in the
      URL or a header is checked before the body is read. Queues and buffers have caps.
- [ ] Promise chains / job queues isolate each job and end in error handling: one failure never stops the
      queue or crashes the process. Child-process errors are handled too (spawn failure, writing to a child that
      already quit), and state changes such as `queued -> working` happen in one locked step.
- [ ] A failure is never a result: a list, check or fetch that failed is not "empty", and never marks findings
      fixed, jobs done or files deleted. Kill the network or the API in a test and look at the saved state.
- [ ] Timeouts escalate (SIGTERM, then SIGKILL) so one stuck child cannot block everything.
- [ ] Check-then-act on files: the safety check runs again right before the destructive step, and the final
      placement cannot overwrite a file that appeared meanwhile (`link`/`O_EXCL`). Temp files holding secrets
      are made fresh with `mktemp` and removed by a trap.
- [ ] Code that a privileged process downloads and runs is verified first (hash, signature, or TLS), never an
      older version. Elevated installers take ownership of their folder, distrust a folder they did not lock,
      and never run a program that was already there.
- [ ] Host/domain matching is exact or by sub-domain on a parsed host, never a substring, glob (`127.*`) or
      bare `endswith`; one shared helper, also in settings pages and display code.
- [ ] URLs taken from data (API responses, indexers, feeds) are fetched only from allow-listed hosts over https,
      without following redirects, with a size and type check.
- [ ] Each security feature is actually called: an end-to-end test fails if it is removed (a signing function
      that was never called passed its unit tests).
- [ ] Cookies: `HttpOnly`, `SameSite`, and `Secure` whenever the request came over HTTPS.
- [ ] Built-in backup: encrypted before it leaves the app, its key and passphrase never shown or logged, a failed run
      shown as failed, and the restore test passes without touching live data.
- [ ] CI: actions pinned to commit SHAs, least-privilege permissions, full-history secret scan.

## 4. Prove it

- For every finding, show it with a test or a reproduction (a request, a script, a unit test). A finding
  you cannot reproduce is marked "unconfirmed", not fixed blindly.
- For every claim from step 2, try to break it. A claim that fails becomes a finding; a claim that holds
  gets a test so it stays true.
- Run tests in a throwaway container, VM or temp directory, never against real data.

## 5. Report

One table, most severe first: severity, file:line, the defect, how it was proven, the fix. Then a list of
what was checked and found clean, so the next audit knows the coverage.

## 6. Fix and follow through

- The report becomes tracked work the same day.
- Each fix comes with its regression test, a CHANGELOG `Security` entry, and a release.
- Before deploying, check the real installation: names it is opened under, proxies in front, scheduled
  jobs that call it. A new check must not lock out the owner's own setup.
- After deploying, repeat the step 4 reproduction against the running app and record the result.
