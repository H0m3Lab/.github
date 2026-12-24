# H0m3Lab repository standard

How every H0m3Lab project is set up. The goal is projects that are easy to find, install, use,
maintain, and develop further with Claude Code, without process for its own sake.

How the apps themselves are designed (product principles, common features, database, security model, jobs,
data safety, AI, UI, deployment) is in [APP-BLUEPRINT.md](APP-BLUEPRINT.md).

## Files every repository has

| File | Notes |
|---|---|
| `README.md` | What it does, install, settings table, troubleshooting, license. Commands must match the code. |
| `CLAUDE.md` | Developer guide for AI agents and humans. Start from [templates/CLAUDE.md](templates/CLAUDE.md). |
| `AGENTS.md` | Short pointer for Codex, Antigravity and other agents to `CLAUDE.md`, the Security review and [AUDIT.md](AUDIT.md). Copy [templates/AGENTS.md](templates/AGENTS.md). |
| `CHANGELOG.md` | [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Start from [templates/CHANGELOG.md](templates/CHANGELOG.md). |
| `LICENSE` | MIT for new projects. Never change an existing license. |
| `.gitignore` | Ignores `.env`, local compose files, data, build output. |
| `.env.example` | Every secret setting, empty. Real values only in the git-ignored `.env`. |
| `.gitattributes` | `* text=auto eol=lf` so scripts work when cloned on Windows. |
| `.github/workflows/ci.yml` | See CI below. Examples in [templates/ci/](templates/ci/). |
| `.github/project.json` | Metadata for a future project showcase. See [templates/project.json](templates/project.json). |

`CONTRIBUTING.md`, `SECURITY.md`, and the issue and pull request templates come from this
`.github` repository and apply to every repo automatically. Add a repo-level copy only when a
project needs something different.

## Development principles

1. Favor simple, maintainable architectures.
2. Avoid unnecessary dependencies.
3. Maintain backward compatibility where practical.
4. Never hardcode credentials, API keys, or private infrastructure details.
5. Document configuration changes (README settings table, `.env.example`, CHANGELOG).
6. Add automated tests for meaningful functionality.
7. Preserve existing user data and configuration: schema changes are new migrations.
8. Use semantic versioning.
9. No breaking changes without explicit approval.
10. Reliability and maintainability over cleverness.

## Code comments

Code is commented in plain English, section by section, so a reviewer (a person, Claude, Codex,
Antigravity or a small local model) can see what each part does and why without rebuilding the intent
from the code. A reviewer that has to guess invents problems or misses real ones.

- **File header.** What the file does, what calls it, what it reads, writes or talks to (files, database,
  network, child processes), and which input is untrusted.
- **Section headings** for each logical block, e.g. `// --- Auth: who may call /ask ---`.
- **Functions and routes** that aren't obvious: purpose, inputs, result, side effects, and what happens
  on failure.
- **Why, not what.** Next to every non-obvious decision, say what it solves or what breaks without it.
  Don't restate the code and don't narrate history (that is git and the CHANGELOG).
- **Every security or safety check says what it stops and how that is proven**, e.g.
  `// Blocks path tricks: the name must match the pattern AND be an existing job file. Proven: test/ask.test.js`.
  Not proven yet: write `(untested)`. This is the "prove every can't" rule applied to comments.
- **A wrong comment is a bug.** Changing code means changing its comments in the same commit; reviewers
  flag stale ones. Plain words, short sentences, real names (`GATEWAY_KEY`, `/data/workspace`), never
  private values.
- **Comment-only changes** change no behavior: the diff touches only comment lines, checks and tests still
  pass, and the CHANGELOG gets a `Docs` line under `[Unreleased]`.

## Private values

Public repositories never contain the maintainer's real IP addresses, host names, domains, keys,
tokens, tracker names, or personal names, in any commit. Real values live in git-ignored files next to
the code, with `*.example` twins that hold placeholders (`example.com`, `192.0.2.10`, `my-server`).
CI scans the full history with gitleaks on every push.

## Security review

Learned from an outside audit (2026-11) that found 17 real bugs our own reviews had missed, and from the first
three weekly AI audits (Claude, Codex, Antigravity, 2026-12) that found about 70 more across ten repos. Most of
the 2026-12 findings were rules already written here that older code did not follow yet, or a variant the rule's
wording did not name; the checklist below names those variants. Every agent (Claude, Codex, Antigravity) and
every human follows these rules.

- **Prove every "can't".** A comment or doc that says something cannot happen ("only inside the
  workspace", "only the worker can...") needs a test that tries it and fails. Untested security claims get
  removed.
- **Assume a hostile network.** These repos are public: other people run them on networks we know nothing
  about. "It's only on my LAN" is not a control. Defaults must be safe without a reverse proxy or a firewall.
- **List every route.** Each web app keeps a list of its routes and the check each one passes (login, token,
  same-origin). The check comes before the handler, never after. Pages that show a secret sit behind a login.
- **Built-in backup.** Every review checks that an app with data worth keeping can back itself up to S3 storage or a
  folder and has passed a restore test ([APP-BLUEPRINT.md](APP-BLUEPRINT.md) section 5.4).
- **Pattern checklist** (check it on every review; [AUDIT.md](AUDIT.md) has the full list and
  [APP-BLUEPRINT.md](APP-BLUEPRINT.md) the designs that satisfy it):
  - every route needs a login or token by default, decided on the route the router matched (never the raw path);
  - promise/job queues end in `.catch` and isolate each job; child-process errors (spawn failure, a closed pipe)
    are handled, so one failure never stops the queue or crashes the process;
  - **a failure is never a result**: a list or check that could not be fetched is not an empty list, and never
    marks things fixed, done or deleted;
  - secrets never go on a command line (`curl -K -`, stdin, or a 0600 file instead), and **a URL that grants
    access (webhook, heartbeat, ntfy topic, URL with a token) is a secret too**;
  - credentials and tokens never travel over plain HTTP: HTTPS by default, plain HTTP only with an explicit
    opt-in flag, never a silent fall-back;
  - child processes get a minimal environment from one helper that every child-process call goes through
    (allow-list, not deny-list);
  - forwarded headers (`X-Forwarded-For` **and** `X-Forwarded-Proto`) are trusted only from a named proxy; the
    same-origin check compares the scheme too;
  - size limits count the bytes actually read (a chunked body has no `Content-Length`), and a secret in the URL
    or header is checked **before** the body is read; queues have a cap;
  - tokens and passwords are compared in constant time, and every way to log in (including legacy Basic auth)
    has the attempt limit;
  - without a login, web UIs answer only under an IP, `localhost` or configured names (DNS rebinding);
  - user-supplied options passed to other programs go through an allowlist, **parsed one entry at a time**, and
    every copy of a check (server and worker) uses the same list and the same tests;
  - URLs that come from data (an API response, an indexer, a config file) are fetched only from allow-listed
    hosts, over https, without following redirects, with a size cap; host matching uses one helper that does
    exact or sub-domain matching on a parsed host (never a substring, glob or `endswith`);
  - files are placed without overwriting something that appeared meanwhile (`link`/`O_EXCL`, not a
    check-then-rename), and temp files holding secrets are created fresh (`mktemp`, 0600) and removed by a trap;
  - code that a privileged process downloads and runs must be verified first, and an elevated installer takes
    ownership of its folder and never runs a program that was already there.
- **Test the wiring, not only the helper.** A security feature that is never called protects nothing
  (2026-12: a report-signing function existed, was unit-tested, and was never called). Each guarantee gets an
  end-to-end test that fails if the feature is removed or not wired in, and after a deploy the running copy is
  checked to contain the fix.
- **A LOW in a security check is not deferred.** A bypass of a filter, allowlist or login rated LOW is fixed in
  the same round: in 2026-12 one such LOW was left for later and came back as a HIGH a day later.
- **Full audit by a different model before each minor release.** Diff reviews miss old code. Before
  `vX.Y.0`, a model that did not write the code reviews the whole repo with an attacker's goal. Findings go
  into the CHANGELOG `Security` section when fixed.
- **Findings become tracked work the same day.** Any audit or findings file becomes a card the day it
  arrives; a report nobody tracks gets nothing fixed.

The audit itself follows [AUDIT.md](AUDIT.md).

## CI

Small and fast. Pin every third-party action to a full commit SHA with the version as a comment
(`uses: actions/checkout@<sha> # v4.4.0`); the templates in `templates/ci/` show how. Container images that CI runs
(`docker run`) are pinned the same way, by tag and digest (`image:tag@sha256:...`), and get the repository mounted
read-only (`:ro`) unless the tool must write. App `Dockerfile` base images may follow a tag so OS patches arrive
(Stackbrief reports rebuilds); anything else a Dockerfile downloads is pinned to a commit or checksum. Least privilege: `permissions: contents: read` at the top of every workflow, and
`persist-credentials: false` on checkout. Typical jobs:

- **check:** install, lint, build, unit tests (whatever the stack has)
- **docker:** `docker build` of each image, without pushing
- **secrets:** gitleaks over the full history

No workflow publishes releases, images, or deploys anything until it has been run and checked by hand.
No Dependabot or other bots that open pull requests nobody reviews.

## Versions and releases

- `MAJOR.MINOR.PATCH`. While a project is `0.x`, a minor bump may contain breaking changes, but the
  changelog must say so.
- The version lives in one place in the code (e.g. `package.json`, a `VERSION` constant). The git tag is `v` + that version.
- Release steps: move `## [Unreleased]` items into a new version section with the date, bump the version
  in code, commit, tag `vX.Y.Z`, then create the GitHub release with the changelog section as notes.
- Release notes sections: Added, Changed, Fixed, Security, and **Breaking** with upgrade steps when needed.
- Tag only once the commit has really landed: a commit hook (secret scan, publish guard) can refuse it, and a
  tag made anyway points at the old code. Script it as `commit && tag`, or check the last commit first.
- Never rewrite or re-tag published history.

## Repository settings

- Private vulnerability reporting: **on**.
- Discussions: off until there is a real need.
- Topics: `self-hosted`, `homelab`, `docker`, plus project-specific ones.
