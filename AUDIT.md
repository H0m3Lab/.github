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

- [ ] Every route that changes state or shows a secret requires a login or token; the check runs first.
- [ ] Form posts check same-origin. Without a login, the UI answers only under an IP, `localhost` or
      configured names (DNS rebinding).
- [ ] Tokens and passwords are compared in constant time.
- [ ] Forwarded headers (`X-Forwarded-For`, `trustProxy`) are trusted only from a named proxy.
- [ ] Rate limits key on something the client cannot choose.
- [ ] Secrets never go on a command line (`ps`, `/proc/<pid>/cmdline`): use stdin, `curl -K -` or 0600 files.
- [ ] Child processes get a minimal environment, never the parent's whole one.
- [ ] Options or text passed to another program (ffmpeg, shell, SQL `LIKE`, systemd/fstab units) go through
      an allowlist or are escaped; control characters are refused.
- [ ] Promise chains / job queues isolate each job and end in error handling: one failure never stops the
      queue or crashes the process.
- [ ] Timeouts escalate (SIGTERM, then SIGKILL) so one stuck child cannot block everything.
- [ ] Check-then-act on files: the safety check runs again right before the destructive step.
- [ ] Code that a privileged process downloads and runs is verified first (hash, signature, or TLS).
- [ ] Host/domain matching is exact or by sub-domain, never a bare `endswith`.
- [ ] Cookies: `HttpOnly`, `SameSite`, and `Secure` whenever the request came over HTTPS.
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
