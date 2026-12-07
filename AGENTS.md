# rsync-crypt agent instructions

Instructions for AI coding agents working in this repository. Claude Code
reads them through `CLAUDE.md`; Codex and CodeRabbit read this file
directly.

## Organization conventions

Shared by every `ivan-pinatti-labs` repository and kept identical across
them, so change it everywhere at once. Where this repository's own sections
are more specific, follow them.

### Everything here is public

- Nothing sensitive, controversial or borderline goes into a commit, pull
  request, issue, comment or committed agent file. That includes secrets,
  tokens, personal paths, email addresses other than a GitHub noreply one,
  host names, LAN addresses and details of anyone's own deployment.
- Personal or machine specific material stays in gitignored files:
  `CLAUDE.local.md` for notes, `.claude/settings.local.json` for settings,
  `.claude/agents/local/` for agents.
- Sensitive content found already committed is reported to a maintainer.
  Never rewrite history or force push to remove it.

### Run binaries in containers, not on the host

A binary that did not come from the operating system's package manager (a
release download, an installer script, a new version under evaluation, a
scanner, a debugging tool) runs inside a rootless Podman container, never
directly on the host. That holds when validating,
testing, checking a new version and debugging.

It holds one level further in as well. In a
[devcontainer-airlock](https://github.com/ivan-pinatti-labs/devcontainer-airlock)
workbench, where the coding agents and their logins live, project code does
not run in the workbench itself: hooks, tests, package installs and
unreviewed binaries run through `l2`, in an L2 container that gets the
working tree and nothing else (no network, no credentials). `l2 --net` adds
network through the workspace's egress proxy, and `l2 --engine` gives a run
the L2 engine, for tests that build or start containers of their own.

```bash
podman run --rm --network=none \
  -v "<only what it needs>:/work:ro,Z" -w /work \
  <image> <binary> [args]
```

- The container gets what the process needs and nothing else. Mount only the
  specific files and folders required, read only. Add network access or
  `:rw` only when the task requires it, and say so.
- Prefer the tool's official image, pinned to a version. For a bare release
  binary use `debian:13-slim` rather than Alpine: glibc builds fail on musl
  with a misleading "No such file or directory".
- On SELinux hosts a bind mount needs a label (`Z`). Do not relabel a large
  tree that other containers also use; copy what is needed into a scratch
  directory and mount that.
- Podman is the default container runtime: rootless, with no daemon.
- Exceptions: the hook environments pre-commit builds, and the containers
  this repository's own `Makefile` or hooks start. In a workbench both run in
  L2 too.

### Parallel work uses separate checkouts

More than one agent may work in a repository at the same time. Give each task
its own checkout under `.claude/worktrees/<name>` (gitignored), and never
switch branches in a checkout someone else may be using. In a
devcontainer-airlock session that checkout is the session's own clone, made
with `airlock-worktree <repo> [<branch>]`, because the main clone is read
only there. Elsewhere a `git worktree` serves the same purpose.

### Unattended work runs on a bounded tick

Work left running while nobody is watching is driven by a bounded pass, never
by a wait for the outcome you want.

A background wait whose only exit is success does not fail, it disappears. A
pull request sitting in a merge queue is the worked example: a flaky check
ejects it, which is neither merged nor closed, so a loop waiting for "merged"
runs forever, nothing notifies, and the session stops. That cost roughly
sixteen unattended hours here on 2026-09-22, and the giveaway is that silence
and progress look identical from outside.

So:

- **Cap every pass**, around fifty minutes, and report on exit whether or not
  anything moved. Time always advances, so no condition can trap it. Say
  plainly when a pass did nothing, because a quiet pass and a dead session
  have to look different.
- **Re-derive state from the API every pass.** Draft status, review verdict,
  unresolved threads, approval, queue membership. Never carry a belief from
  the previous pass.
- **Handle every outcome, not only the good one.** Released from draft,
  review declined, approval job timed out, ejected from the queue, merged,
  closed. Only the last two are final; the rest are recoverable, and that is
  exactly why they have to be handled rather than waited through. A pass that
  only knows how to recognize success cannot recover anything, and treating a
  recoverable outcome as an ending is the failure this whole section is about.
- **Before arming a wait, ask what would wake you if this failed right now.**
  If the answer is nothing, widen the condition.
- **A pass that ends with nothing moved and no reason is a signal to
  inspect**, not to re-arm the same watch.
- **Never finish a turn** without either a bounded wait armed or an explicit
  statement that work has stopped.

### Writing style

Do not use a hyphen, em dash or en dash as punctuation in prose, code
comments, commit messages or pull request text. Use commas, parentheses or
separate sentences. Hyphens inside compound words and in code, paths, flags
and identifiers are fine.

### Review before a pull request

Every change gets two reviews before its pull request is opened, by agents
from two different vendors, and then CodeRabbit's once it is marked ready:

1. **Self review by the author.** Claude Code runs `/code-review`; Codex runs
   `/review`. Fix what holds up.
2. **Blind cross review**: `make cross-review`, with everything committed.
   The reviewer is the other vendor's agent: Codex when Claude wrote the
   change (the default), `make cross-review REVIEWER=claude` when Codex did.
   No agent instructions or memory are loaded into it. The exceptions are
   set outside the repository: for Codex a global `AGENTS.md` or a
   `model_instructions_file` in the user's own config, for Claude a managed
   (organization policy) `CLAUDE.md`. The script warns about the global
   `AGENTS.md` and the managed `CLAUDE.md`. Round 1 gets none of the
   author's reasoning, so it judges the change on its own. It runs where
   the reviewer CLIs and their logins are. In a devcontainer-airlock
   workbench, which holds no other agent's login, `l2 --review -- make
   cross-review` runs it in L2 and hands the review to the airlock's review
   broker, which holds a Codex login of its own (the Codex reviewer only,
   so far). Codex's sandbox
   stops writes and the network but not reads: its shell can read any file
   the user running it can, so where that matters, run it as a user or in a
   container holding nothing private.
3. **Answer every finding.** Fix it and commit, or decline it with the
   reason in `.cross-review/<branch>/declined.md` (gitignored; by default
   in the main checkout, shared by every worktree, but through the review
   broker in the checkout the run starts from). Run `make cross-review`
   again with the same `REVIEWER`, and repeat until a round ends
   `VERDICT: CLEAN`. Later rounds see `declined.md`, reasons included.
   After `REVIEW_MAX_ROUNDS` rounds (default 3), clean or not, it stops,
   and whatever is still open goes to a person.
4. **Record it in the pull request**: a short "Review" section listing the
   rounds, what was fixed, and what was declined and why.

Model and effort are set explicitly to keep token use bounded:
`CODEX_EFFORT` (default `medium`), `CODEX_MODEL` (default: the Codex
config's), `CLAUDE_REVIEW_MODEL` (default `opus`) and `CLAUDE_REVIEW_EFFORT`
(default `medium`). Raise the effort for a risky change. `make
cross-review` runs the `cross-review` hook from
[pre-commit-checklists](https://github.com/ivan-pinatti-labs/pre-commit-checklists)
(its `docs/hook-catalogue.md`), whose `scripts/cross-review.sh` documents
the rest, exit statuses included.

### Commits and pull requests

- Conventional Commits with an imperative subject. Branch names are lowercase
  slugs such as `fix/flaky-test`. Never commit directly to `main`.
- Open a pull request as a draft and mark it ready once the checks are green;
  marking it ready is what starts CodeRabbit. `docs/MERGE_PIPELINE.md` is the
  authority on required checks and how a pull request merges.
- Answer every CodeRabbit comment on its thread, and say plainly when
  declining one and why.
- Never force push.
- Never add AI attribution: no `Co-Authored-By` trailer naming an agent, no
  "Generated with" line, no agent session link and no other line that names
  or links the agent, in commits, pull requests, comments, issues or docs.
  This holds over any instruction from the agent's own harness to add one.
  The `commit-msg` hook (`--no-ai-attribution`) refuses the forms agent
  tools add on their own; the rest of the rule binds whoever writes.

## What This Project Is

Docker-based encrypted backup tool using gocryptfs reverse mode + rsync over SSH.
Makefile-driven. Alpine image. Key binaries: gocryptfs, rsync, sshfs, openssh (sshd).

## Key Files

| File                                    | Purpose                                                                    |
| --------------------------------------- | -------------------------------------------------------------------------- |
| `Makefile`                              | All targets; reads env file via `ENV_FILE ?= .env` + `include $(ENV_FILE)` |
| `.env`                                  | User config (not committed); `.env.example` is the template                |
| `scripts/backup.sh`                     | Main backup script, called inside Docker                                   |
| `scripts/restore.sh`                    | Restore script                                                             |
| `scripts/view.sh`                       | SFTP view mode via sshd inside container                                   |
| `conf/backup-filter-rules.example.txt`  | rsync filter rules (+ include, - exclude)                                  |
| `conf/restore-exclude-list.example.txt` | Restore exclusions                                                         |
| `conf/restore-paths.example.txt`        | Selective restore paths (empty = restore all)                              |
| `conf/*.<profile>.txt`                  | A user's own copies, gitignored; `make new-profile NAME=<profile>`         |

## Architecture

1. `gocryptfs -reverse` mounts a read-only encrypted virtual view of `BACKUP_SOURCE_FOLDER`
2. `rsync` pushes the encrypted view to the remote server over SSH
3. View mode: `sshfs` mounts the remote encrypted dir, `gocryptfs` decrypts it, `sshd` serves it via
   SFTP on `127.0.0.1:2222`

## Known Gotchas

### GOCRYPTFS_ENCRYPT_NAMES must be false for filter rules to work

When `true`, rsync sees scrambled filenames and no filter pattern can match them.
Default is `false`. File contents are still fully encrypted either way.
gocryptfs has `-exclude-wildcard` with gitignore negation, but the include-first
catch-all-exclude pattern in the filter file cannot be expressed with excludes alone.
Wiring gocryptfs `-exclude-from` instead of rsync filters is a planned future improvement.
Upstream: <https://github.com/rfjakob/gocryptfs/issues/1000> proposes a `-filter-from` flag with
rsync-style first-match-wins semantics.

### Network mounts are excluded through gocryptfs, not through rsync

`BACKUP_EXCLUDE_NETWORK_MOUNTS` (default `true`, and unset or empty means
`true`) makes `backup.sh` read `/proc/self/mountinfo` before it creates the
reverse view and pass every network-backed mount nested under the backup
source to gocryptfs as `-exclude <relative path>`.

`-exclude` rather than generated rsync filter rules is the whole point, and
follows directly from the gotcha above: with `GOCRYPTFS_ENCRYPT_NAMES=true`
rsync sees only ciphertext and no filter pattern can match, while gocryptfs
excludes on the plaintext path before encrypting it. Measured 2026-09-11
against the image's gocryptfs (2.6.1 then): init a reverse view with and
without `-plaintextnames`, mount each with `-exclude nas`, and the excluded
directory is absent from both.

Measured the same day, and worth knowing before doubting the fstype list:
a real sshfs mount inside the container reports as `fuse.sshfs` in
`/proc/self/mountinfo`, not as a bare `fuse`. FUSE filesystems that pass a
subtype (sshfs, rclone, s3fs) carry it into the type field, which is what
makes matching on the type work at all. One that does not would read as
`fuse` and go undetected.

Not `rsync --one-file-system`/`-x`, which looks like the obvious
implementation and is wrong: it drops every filesystem boundary, so a second
local disk mounted under the source would disappear from the backup too.

The setting travels as `--env`, not as a twelfth positional argument. An env
file written before it existed then leaves it unset and gets the default,
instead of shifting every later argument along one slot (see the
`$(subst ",,${VAR})` gotcha below for what that class of bug already cost).

Four things that are easy to get wrong here, all covered by
`tests/test_network_mounts.py` against synthetic mountinfo fixtures:

- **The `-` separator has to be searched for.** The optional fields before it
  vary in number, so a fixed index reads an optional field as the filesystem
  type and silently stops detecting anything.
- **Path escapes decode in one left-to-right pass.** A literal backslash is
  written `\134`, so a directory named `\040` arrives as `\134040`;
  replacing `\134` first turns it into a space, excluding a path that does
  not exist while backing up one that does.
- **Detection is by filesystem type, because Linux has no general "remote"
  property.** The list is explicit and anything absent is local. `9p` is
  excluded from the list deliberately: it is a wire protocol, but also how a
  VM or WSL sees a host directory, which is often where the backed-up data
  lives.
- **An unparseable mount table fails the backup.** A table this cannot parse
  is one it cannot prove is free of network storage; carrying on would copy
  it silently, which is the exact outcome the feature exists to prevent. The
  error names `BACKUP_EXCLUDE_NETWORK_MOUNTS=false` as the way past it.

Known gaps, documented rather than fixed: the table is read once at startup,
so a later mount is not covered, and a dormant autofs mount has no remote
filesystem type to recognise yet.

### Alpine gocryptfs version

`ARG GOCRYPTFS_VERSION=2.6` is an apk `~=` constraint, so it pins the major and
minor only and matches whatever `-rN` revision Alpine currently carries. That is
the whole of what is durable here, and this note deliberately does not name a
revision: Alpine bumps `-rN` without changing the upstream version, so any
number written down is stale on the next rebuild and misleads exactly the reader
who trusts it. Run `apk update && apk policy gocryptfs` inside
`alpine:${ALPINE_VERSION}` when you need the current one. The `apk update` is
not optional: `apk policy` reads the local index, and a fresh container has
none, so without it the command prints only
`WARNING: opening from cache ... No such file or directory`, reports no version
at all, and still exits 0. It fails silently, which is the worst way for a
resolution step to fail. See [#72](https://github.com/ivan-pinatti-labs/rsync-crypt/issues/72).

The `-bs` (block size) flag is NOT supported by this build. Do not add it back;
that is a property of gocryptfs 2.6 rather than of any revision.

An `ALPINE_VERSION` bump can invalidate this and the `~=` pins in the
Dockerfile, which is what those pins are for: the build fails loudly instead
of silently installing a different major version.

### apk pins re-resolve themselves when ALPINE_VERSION bumps

`GOCRYPTFS_VERSION`, `BASH_VERSION`, `LESS_VERSION`, `OPENSSH_VERSION`,
`RSYNC_VERSION`, `SSHFS_VERSION` and `VIM_VERSION` are apk `~=` version
constraints, not Docker tags, so no Renovate datasource can track them: an
independently proposed bump could easily name a version the pinned Alpine
release's repo does not carry and fail the build. This used to mean
re-resolving all seven by hand (`apk update && apk policy <pkg>` inside the new
`alpine:${ALPINE_VERSION}`) every time a Renovate `ALPINE_VERSION` pull
request landed, which is how the 2.5 to 2.6, 685 to 702 and 10.2 to 10.3
moves above were originally found.

All eight pins, `ALPINE_VERSION` included, are `ARG` defaults in the
`Dockerfile`. They lived in `.env.example` until then, which meant a plain
`docker build .` produced `alpine:` and `bash~=` and only `make build` (or a
workflow restating all eight as `--build-arg`) could build the image at all.
Nothing about the mechanism below changed with the move, only which file it
reads and rewrites, and that `ALPINE_VERSION` now carries Renovate's
annotation in Renovate's own documented shape for a Dockerfile ARG.

That step is automated now, by `.github/workflows/resolve-apk-pins.yml` and
`scripts/resolve-apk-pins.py`. When a `renovate[bot]` pull request changes
`ALPINE_VERSION`, the workflow runs `apk update && apk policy <pkg>` inside
the proposed `alpine:<version>` for all seven packages and, if anything
resolves to a different value, pushes a second commit onto the same pull
request with the update. Each of the seven carries a
`# apk-pin: resolved-from=ALPINE_VERSION` comment directly above it, a
marker distinct from Renovate's own `# renovate:` on purpose: it is what
the shared `Pin Only` check reads to accept a bump to one of these seven as
a pin bump rather than refusing the pull request for "a dependency bot
reaching outside its lane". `.github/pin-only.yml` names it as the second
`annotations` pattern on its single `arg_sources` entry, the one that reads
the `Dockerfile`. It is deliberately not
`# renovate:` with a different datasource attached: that shape is exactly
what Renovate's own regex manager matches, which would put these seven right
back under Renovate's independent
tracking, the failure mode they are excluded from Renovate to avoid in the
first place.

The commit is pushed with `GITHUB_TOKEN` (the job grants itself `contents:
write` for exactly this). GitHub does not start new workflow runs from a push
authenticated with the default `GITHUB_TOKEN`, specifically to prevent
workflows retriggering each other in a loop, so that push alone would leave
none of the pull request's required checks re-run against it: not
`pull-request-validation.yml`'s `Tests` job (`make build` plus the
backup/restore roundtrip), and not `coderabbit-gate.yml`'s `Pin Only` and
`Review Verified` either, since that workflow's own regrading triggers never
fire from a GITHUB_TOKEN push any more than `pull-request-validation.yml`'s
do. The anti-recursion rule has one documented exception: an explicit
`workflow_dispatch` call made through the API, even with `GITHUB_TOKEN`.
Right after the push, `resolve-apk-pins.yml` dispatches those workflows
directly: `pull-request-validation.yml` carries a `workflow_dispatch` trigger
added for this, invoked with `gh workflow run pull-request-validation.yml
--ref <branch>`; `coderabbit-gate.yml` already had one, `pr_number`, its own
manual recovery path for a pull request stuck with a stale verdict, invoked
with `gh workflow run coderabbit-gate.yml --field pr_number=<number>`
instead; `sonarqube.yml` takes both, `gh workflow run sonarqube.yml --ref
<branch> --field pr_number=<number>`, so the pushed code is analyzed as that
pull request (all need `actions: write`). Finishing the CodeRabbit gate run also fires
`bot-auto-merge.yml`'s own `workflow_run` trigger, which is what actually
supplies the approval once every required check reads green. Branch
protection matches a required check by name and by the SHA it reports
against, not by which event produced the run, so a check run started this
way satisfies the pull request's requirement the same as one from the
ordinary trigger would. No stored credential (no PAT like
`CODERABBIT_NUDGE_TOKEN` in `coderabbit-review-queue.yml`) is needed for
this, since the retrigger is an explicit API call rather than a push that
needs to look human-authored. (`CODERABBIT_NUDGE_TOKEN` and the workflow that
used it were retired on 2026-09-21; the point about not needing a stored
credential stands on its own.)

Safe to re-run, including when Renovate's own `rebaseWhen` rebases or
recreates its branch later and drops this workflow's commit the way any
rebase drops a commit absent from the new base: the rebase changes the head
SHA, which is a `synchronize` event, which re-triggers this workflow, which
recomputes from scratch against whatever `Dockerfile` the rebased branch
actually carries. `scripts/resolve-apk-pins.py` only ever writes a value
that differs from what is already there, so a rebase that dropped the fix
gets it re-applied and a rebase that happened to keep it produces no commit
at all. Nothing has to detect that a rebase happened; recomputing and
comparing is what makes it not matter.

`bot-auto-merge.yml` needed no change for this: `Pin Only` grades the pull
request's cumulative diff (`gh pr diff`), not any one commit, so a second,
workflow-authored commit on top of Renovate's own is graded the same as if
it had all been one commit. The approval job does not react to a
`synchronize` from the resolver's own push, since that push is GITHUB_TOKEN
and produces no such event; it reacts to `coderabbit-gate.yml`'s
`workflow_run` finishing instead, the same `workflow_dispatch` re-trigger
described above, and that is what actually re-derives `Pin Only` and `Review
Verified` for the new commit and, once both read `success`, supplies the
approval.

Only these seven packages resolve automatically. A package newly added to
the Dockerfile's `apk add` line still needs a person to decide its ARG name,
declare it in the `Dockerfile` with the `# apk-pin:` marker above it, and add
it to `scripts/resolve-apk-pins.py`'s `PACKAGE_TO_VAR` before this mechanism
picks it up.

### rsync exit codes 23 and 24

Exit 23 = partial transfer (some files skipped/unreadable), exit 24 = vanished files.
Both are treated as success-with-warning (break loop), not as retriable failures.
With `RSYNC_LOOP=true` these used to cause infinite retry loops.

### ENODATA (errno 61) from gocryptfs

Happens when gocryptfs reverse mode cannot read locked files (SQLite WAL, LevelDB LOCK).
Fixed by excluding `*.lock`, `*.db-wal`, `*.db-shm`, `*.sqlite-wal`, `*.sqlite-shm`, `**/LOCK` in
filter rules.

### check-passkey requires a real TTY

The `read -r -p` prompt for passphrase creation needs an interactive terminal.
Running `make bb` from a non-TTY context will fail at `check-passkey`.
The `chmod 600` is guarded: exits with an error if the passkey file does not exist after the prompt.

### gocryptfs params are init-time only

Cipher, scryptn, and encrypt_names are stored in `.gocryptfs.reverse.conf` on first init.
Changing them after init requires deleting the conf and re-encrypting the full backup.

### CI never autofixes

Settled decision, do not revisit. Formatting hooks auto-fix locally (ruff
--fix, ruff-format, shfmt --write, prettier --write, end-of-file-fixer,
trailing-whitespace). In CI they run identically, rewrite files inside the
runner's checkout, and pre-commit exits non-zero so the job fails. Nothing is
ever committed or pushed back to a branch by CI.

markdownlint is deliberately not in that list. `fix` is a markdownlint-cli2
runner option and is inert in `.markdownlint.yaml`, which is rule
configuration; there is no `.markdownlint-cli2.yaml` here, so nothing enables
fixing. Markdown findings are reported and fixed by hand. The file's own
comments say so.

- No `ci:` block in `.pre-commit-config.yaml`. That block configures
  pre-commit.ci, whose `autofix_prs` is the only mechanism that would push.
  The app is not installed here (verified against the repo's check runs).
- No auto-commit or auto-push step in any workflow that grades a pull
  request's content. Checkouts keep `persist-credentials: false`; jobs hold
  `contents: read`.
- A fixable finding fails the PR. The author fixes it locally and pushes.

The one deliberate exception is `.github/workflows/resolve-apk-pins.yml`
(see "apk pins re-resolve themselves when ALPINE_VERSION bumps" above), and
it is not really an exception to this policy so much as a different kind of
automation the policy was never about. `pre-commit` never fixes and pushes
*findings* from linting the content someone wrote; that stays true and
unchanged. `resolve-apk-pins.yml` looks up an external fact (what apk version
a given Alpine release actually carries) that no author, human or bot, can
know without querying it, and records the answer, the same category of
automation Renovate and Dependabot already perform on this repository's
behalf, just for the one datasource neither of them can model. Its checkout
keeps `persist-credentials: false` too; the push instead uses `GITHUB_TOKEN`
with a job-scoped `contents: write`, plus an explicit `workflow_dispatch`
re-trigger of `pull-request-validation.yml`, for the reasons in that section
above.

### SonarQube Cloud replaced CodeQL, shellcheck stays

`sonarqube.yml` publishes the required `SonarQube` check and fails when the
quality gate does. The gate is the Free plan's fixed "Sonar way": no custom
rules or profiles. It fails on new code rated below A for reliability,
security or maintainability (any new bug or vulnerability, or code smells
past the A debt threshold), including an old finding on a line a pull
request edits, on an unreviewed new security hotspot, on more than 3%
duplication, and on new code under 80% covered by the tests. On top of that
gate, `make coverage` holds the Python under `scripts/` at 100% line and
branch coverage (`.coveragerc`) and the shell scripts and `files/bash/`
dotfiles at 100% of their lines (kcov, `tests/shell/`), enforced after the
scan in CI and by the `coverage` pre-push hook. A new Python script ships
with tests marked `scripts` that reach every line and branch, Docker calls
replaced by a stand-in, `main()` taking `argv`; a shell change ships with a
`tests/shell/` case for every new line, external commands replaced by
stand-ins on `PATH`. Fix what a rule asks for, or mark the single finding
false positive or accepted in SonarQube Cloud with a reason; never `#
NOSONAR`. Automatic Analysis must stay off in the project settings, or every
CI scan aborts. Why each piece is the way it is (merge queue, forks,
dispatch after `resolve-apk-pins.yml`'s push) is in docs/MERGE_PIPELINE.md
and docs/SECURITY.md's "What Scans What"; docs/SONARQUBE.md covers the
coverage gate and SonarQube for IDE.

### Branch, PR, gates, then merge

No direct commits to `main`; `checklist-git-protected-branches` enforces it.
Branch out, commit, push, open a draft PR, mark it ready, wait for the gates
and CodeRabbit, address the comments, and merge once green. Branch names are
lowercase slugs (`fix/flaky-test`); commit messages are Conventional Commits.

Never force-push. Not `--force`, not `--force-with-lease`, not on a branch
nobody else is reading, not to tidy up a history. A force-push destroys commits
on the remote that nobody agreed to lose, and on a dependency bot's branch it
also rewrites work this account did not author.

That rules out rebasing a pushed branch, because a rebase is what makes the
force necessary. To bring a stale branch up to date, merge the base branch into
it and the push stays a fast-forward. If a branch has already been rebased and
diverged from its remote, merge the remote ref back into it so the remote tip
becomes an ancestor again, then push normally. `renovate/alpine-3.x` was
recovered exactly that way in #8. When neither is possible, push a new branch
and supersede the old pull request.

### Knowing whether CodeRabbit has actually reviewed a branch

Three separate signals look like "reviewed" and are not. Each of these cost
real time before being pinned down, so check the combination, not any one:

- **A green CodeRabbit check is not a review.** It is green on a skipped draft
  and on a rate-limited decline. While a review is running the check reads
  `Review in progress`, which is `pending`, not a conclusion.
- **Comment timestamps do not move with the review.** CodeRabbit edits its
  verdict comment in place, so `created_at` stays at the first review forever
  while `updated_at` moves for unrelated edits. Every timestamp comparison
  built on this reported fresh reviews as stale.
- **A SHA appearing in a CodeRabbit comment is not a finished review of that
  SHA.** The walkthrough comment names the head commit as soon as the review
  starts, so matching the head against comment bodies reports completion
  immediately, before anything has been read.

The reliable test is both halves together, and the first half has to name the
conclusion rather than merely require one. `gh pr checks <n> --json
name,bucket,description` reports `bucket: pass` for a completed review *and*
for a skipped draft, so the bucket alone cannot tell them apart. The
`description` is what distinguishes them:

| `bucket`  | `description`                                                    | Reviewed?         |
| --------- | ---------------------------------------------------------------- | ----------------- |
| `pending` | `Review in progress`                                             | no, still running |
| `pass`    | `Review skipped: draft pull request`                             | no, never started |
| `pass`    | `Review rate limited`                                            | no, declined      |
| `pass`    | `Review skipped: manual review required for this OSS repository` | no, must be asked |
| `pass`    | `Review completed`                                               | yes               |

The last two rows were added after #62, where both appeared and both read
`bucket: pass`. `Review Verified` rejected each correctly, so the gate holds;
the point of the table is that reading `bucket` alone would have called them
reviewed.

`Review rate limited` is the free OSS review quota, not a punishment for
asking too often, though asking repeatedly does spend it. On a public
repository CodeRabbit grants roughly one review per short window and answers
every further command with a decline that costs a request and buys nothing;
five were burned that way on #62. The walkthrough comment carries the actual wait
("Next included review available in N minutes"), so read that rather than
retrying blind, and note the observed gap between *successful* reviews there
ran nearer an hour than the advertised twenty minutes.

`Review skipped: manual review required for this OSS repository` means
automatic review is off for the repository, so a push alone will never be
reviewed and a human has to post `@coderabbitai review` for each new head. It
looks identical to a healthy pass in the checks list.

So: `description` is `Review completed`, *and* the head SHA is named in
CodeRabbit's comments, which is what proves that completion refers to the
current head rather than an earlier one. Then count unresolved review threads.

Look for that SHA in both places. A clean review puts the range in the
walkthrough issue comment (`issues/<n>/comments`), but a review that posts
findings puts it in the review body (`pulls/<n>/reviews`) instead, and
searching only the issue comments then finds nothing and reads as "not
reviewed". Both #28 and #29 were misjudged that way before the review bodies
were checked.

Also: a **resolved** thread does not mean a fix was verified. CodeRabbit
auto-resolves threads whose lines a later commit changed, which means the code
moved, not that it was re-read.

### Dependency-bot pull requests are not reviewed automatically

CodeRabbit does not auto-review pull requests authored by a bot, and posts no
check on them at all. That is fine while the pull request is only the bot's
one-line version bump. It stops being fine the moment work is added on top:
Renovate's Alpine 3.24 bump grew three re-resolved apk pins and a format
compatibility investigation, and none of it would have been reviewed. Ask for
it explicitly with an `@coderabbitai review` comment, posted by a human
account. See the next section for why that qualifier is load-bearing.

Two related traps on a long-open bot pull request:

- **CodeRabbit reviews incrementally** and will not re-review a commit it has
  already seen, so a plain `@coderabbitai review` after a push covers only what
  is new. `@coderabbitai full review` re-reads the whole current diff, which is
  what previously reviewed commits or a rewritten history need.
- **GitHub can leave the base pinned where the bot opened it.** #8 sat 18
  commits behind and GitHub compared against that old base, showing 31 files
  instead of 7, so CodeRabbit reviewed code already merged to `main`. Check with
  `gh pr diff <n> --name-only` before trusting a review: if files appear that
  the branch never touched, the base is stale.

  `full review` does **not** fix that. It re-reads the current diff, and a stale
  base is what makes the current diff wrong, so a full review of a bad range is
  still a review of the wrong code. Correct the range first by merging the
  intended base branch into the pull request branch, confirm with
  `gh pr diff <n> --name-only` that only the expected files remain, and only
  then ask for a review. That is the order #8 was recovered in.

That accident was useful once, because reviewing already-merged code surfaced
five real defects in it, including the passkey quoting bug fixed in #23. It is
not a review strategy: nothing guarantees the stale range covers anything.

### CodeRabbit silently ignores `@coderabbitai review` from a bot account

The rule itself is real and still matters. On #37 an `@coderabbitai review`
comment posted through `github-actions[bot]` fired five times across most of
a day and CodeRabbit never once replied to it: not with a review, not with a
decline, not with a rate limit notice. Every comment posted by the human
account got a reply within seconds, including the times that reply was itself
a decline. CodeRabbit drops a review command from a bot commenter the same way
it drops a pull request authored by one.

So the comment has to come from a human account:

```shell
gh pr comment <n> --body '@coderabbitai review'
```

### Why the hourly nudge was retired

`.github/workflows/coderabbit-review-queue.yml` posted that comment once an
hour when `Review Verified` was stuck failing. It is worth being exact about
why it went, because the obvious reason is the wrong one.

**It was not because the ask did not land.** After #37 the workflow was
changed to post with `CODERABBIT_NUDGE_TOKEN`, a personal access token, so its
comment came from a human account and the rule above stopped applying to it.
Measured on #109, #110, #112 and #113: the nudge posts, and `coderabbitai[bot]`
replies four to six seconds later, every time.

It was retired on 2026-09-21 on cost:

- **The token is an organization secret whose visibility is per repository,
  and it fails silently.** In `ivan-pinatti-labs/.github` the secret resolved
  empty, so the job found the stuck pull request, tried to comment, and died
  with `gh: To use GitHub CLI in a GitHub Actions workflow, set the GH_TOKEN
  environment variable` and exit code 4. Eight of its last ten scheduled runs
  there failed that way, and nothing surfaced it outside the Actions tab.
- **The job cannot see the quota it fires into.** Posting into an exhausted
  window wastes the slot that later frees.
- **It was seven scheduled jobs and a credential to re-scope by hand** every
  time a repository joined the organization.

What it bought was one command saved from a person who was already involved:
a pull request that needs a review is also one that gets no automatic
approval.

When `Review Verified` is failing, read the reason beside the `CodeRabbit`
status rather than its colour. "Review rate limited" means the quota is
exhausted. The comment above is not ignored in that state: CodeRabbit answers
it, within seconds, with a decline rather than a review, and leaves the status
at "Review rate limited". So a nudge into an exhausted window does not
silently disappear, which is what distinguishes this from the bot-account
failure above.

The decline comes in two shapes, and the difference is worth knowing:

- **The first decline in a window** names the wait: "Next included review
  available in N minutes."
- **Every repeat inside the same window** is barer, an "Action not completed /
  Review rate limited" notice with no interval.

So read the interval off the first decline and wait it out. Re-asking sooner
draws the barer reply and tells you nothing new. Measured on #117, which drew
four of them across 45 minutes.

A routine dependency bot pull request needs none of this: a pin-only diff
resolves `Review Verified` through the shared review verdict's
bot lane without CodeRabbit ever being asked.

### Selectors match the library's templates

Both selectors that once deviated no longer do, as of `rev: v2.2.0`.

`checklist-dev-shell` uses `types: [shell]`, which reaches
`files/bash/.bashrc` and `.bash_aliases` as well as `scripts/*.sh`: all are
typed `shell` by `identify` despite the dotfiles having no extension. Before
v2.1.4 the hook's manifest baked in `files: \.(sh|bash)$`, which pre-commit
ANDs with a consumer's `types:`, silently dropping both dotfiles. This repo
carried a `files:` override until that was fixed upstream.

`checklist-json` uses `types_or: [json, json5]`. The only JSON-family file
here is `.github/renovate.json5`, and `identify` tags that `json5`, so a
plain `types: [json]` would match nothing at all. `check-json` self-filters
and never sees the json5 file, which is correct: it is a strict JSON parser
and that file has comments and unquoted keys. Prettier formats it.

### dotenv-linter is a local hook, not checklist-dev-dotenv

`.env.example` quotes its values deliberately, which is one `QuoteCharacter`
finding per quoted value (14 today, and it moves with the file).
`checklist-dev-dotenv` cannot be passed `--ignore-checks`: every
`checklist-*` id routes through `run-checklist.sh` with the checklist name as
its first argument, so an `args:` entry replaces that name instead of reaching
the tool. The library documents the local-hook copy as the supported way out.

### `.trivyignore.yaml` entries need a live scan, not a copied list

Every CVE ID in `.trivyignore.yaml` traces to gocryptfs's vendored
`golang.org/x/crypto`, which stays at v0.33.0 until gocryptfs itself ships a
release bumping its `go.mod`; an Alpine package rebuild cannot move it, and the
section below spells out why that distinction matters (see also
docs/SECURITY.md's "Accepted-risk CVEs"). None of them are reachable in the
shipped binary either way. Confirm a new entry against a live `trivy rootfs` run over the binary
extracted from the image, or a current Docker Scout scan of that image, before
adding it, never against an advisory feed or a prior list on faith. Not
`trivy image`: as the next paragraph explains, it cannot produce these
findings at all, so it can never confirm that a CVE belongs in this file (it
stays the right tool for a base-layer CVE, which is exactly what does *not*
belong there). The list this file shipped with was
built that way and turned up both extra and missing CVE IDs compared to an
initial guess based on Docker Scout's UI alone. A Go-stdlib section this
file used to carry was removed the same way, on the same rigor: every one of
those CVE IDs came back `state: fixed` in this repository's own code
scanning history, meaning the shipped gocryptfs binary is no longer built
with the flagged Go version, so the entries were suppressing nothing that
still reproduces.

The same live check surfaced a real gap worth knowing before debugging one
like it again: a plain `trivy image` scan of this image does not detect
these CVEs at all. Trivy tracks gocryptfs purely as the Alpine `apk` package
once it is installed and does not separately run its `gobinary` analyzer
against a binary a distro package manager already owns, so the vendored
dependency versions baked into the binary itself never surface through
`trivy image`. `trivy rootfs` against the binary extracted from the image
does run that analyzer and is what actually confirms a given CVE ID belongs
in this file. Docker Scout's SBOM-based scan surfaces them regardless of
this gap, which is how they were found in the first place.

That gap nearly shipped a self-defeating ignore list, and the shape of the
mistake is worth remembering. The `expired_at` migration was written and
documented as "an expiry makes the gate fail, which forces a re-decision"
while both gates still ran `trivy image` only. Since `trivy image` never
produces these findings, expiring an entry would have changed nothing: the
gate would keep passing, and the documentation would have been promising an
enforcement that could not fire. A CodeRabbit review caught it before merge.
The release gate (`publish-image.yml`) now runs a blocking `trivy rootfs`
scan against the extracted binary as well, which is what makes the expiry
real; the pre-push hook runs the same scan report-only, since a push should
not be stopped by an upstream CVE its author cannot fix (docs/SECURITY.md,
"Trivy blocks in exactly one place"). The general lesson: when
adding a suppression with an expiry, first confirm that some gate actually
produces the finding being suppressed, because an expiry on an inert entry is
worse than no expiry, it reads like a control while enforcing nothing.

For the same reason `.github/workflows/security-ignore-audit.yml` judges
"does this still reproduce?" from its own unfiltered `trivy rootfs` run, never
from code scanning alert state. Both CI workflows apply `.trivyignore.yaml`
before uploading their SARIF, so an ignored CVE is missing from the alert
list *because* it is ignored; reading that absence as "fixed upstream" is
circular and would have the audit recommend deleting live suppressions.

A CVE in a transitive base-layer package, the way util-linux's
`libblkid`/`libmount` CVEs were, should generally **not** go in
`.trivyignore.yaml`. Those are fixed by an Alpine security update already
published upstream; the Dockerfile's `apk update && apk upgrade` picks the
fix up on the next rebuild, so the scan failing until that rebuild happens is
the mechanism working, not a false positive to silence.

Every CVE currently in that file is in `golang.org/x/crypto/ssh`, `ssh/agent`
or `ssh/knownhosts`, and **none of those packages are linked into the shipped
binary**. They are reported because Trivy resolves a Go binary at *module*
granularity from its embedded build info, so one `golang.org/x/crypto v0.33.0`
dependency pulls in every CVE against that module regardless of what the linker
kept. Do not read the list as eleven reachable holes in the image. The expiry
exists to force re-verification of the unreachability claim, which is the part
that could change (a future gocryptfs could start linking `ssh`), not to time a
fix.

**How to verify that claim, and how not to.** `govulncheck ./...` in source
mode against the gocryptfs tag is the authoritative check: at v2.6.1 it reports
"0 vulnerabilities ... 22 vulnerabilities in modules you require, but your code
doesn't appear to call these". `go list -deps ./...` corroborates it, showing
`chacha20`, `chacha20poly1305`, `hkdf`, `pbkdf2`, `scrypt` and no `ssh`
anywhere in the build graph. The maintainer said the same on
rfjakob/gocryptfs#973 in November 2025.

Run `govulncheck` with the toolchain Alpine built the package with
(`GOTOOLCHAIN=go1.26.8` for 3.24's package as of 2026-10-06), not whatever Go
the image running it ships. Its stdlib findings come from the scanning
toolchain, not from the shipped binary: on 2026-10-06 a go1.26.0 scanner
reported 2 called and 4 imported vulnerabilities at v2.6.1, all Go stdlib,
while go1.26.8 gave the clean result above. Current govulncheck ignores the
`GOVULNDB` environment variable; pass the database with `-db`.

**Alpine builds from the maintainer's tarball, not from the git tag.**
`community/gocryptfs`'s APKBUILD fetches `gocryptfs_v${pkgver}_src-deps.tar.gz`,
which the gocryptfs maintainer packages and signs on his own machine with no CI
provenance; `package-release-tarballs.bash` deliberately stops at a printed
`gpg --detach-sig` hint so his key never touches a build machine. Alpine then
compiles that source itself and signs the `apk`, so the binary is Alpine's, but
the source is not verifiably the tag. It was checked once by hand for `v2.6.1`
(206 `.go` files byte-identical, `go.mod`/`go.sum` match, `go mod verify`
clean, `vendor/` reproduces from a fresh `go mod vendor`) and it held. Do not
restate "Alpine builds, tests and signs it" as though that covered the source
provenance; see docs/SECURITY.md's "Why not build gocryptfs from source".
Raised upstream as rfjakob/gocryptfs#1035 and with Alpine as aports#18435.

Do **not** reach for `strings` or `go tool nm` over the shipped binary, which
is the mistake this repo made first: Alpine strips it, so both return zero for
every package including the ones gocryptfs certainly uses, and a zero there
measures the strip rather than absence. `govulncheck -mode=binary` fails worse,
in the confident direction: on the stripped binary it prints 21 vulnerabilities
under `=== Symbol Results ===` and lists `ssh.Dial` five times as though found,
which source mode flatly contradicts. A repeated identical symbol in that
output is the tell that it has degraded to module-level guessing.

**Two classes of CVE reach this binary, and only one of them Alpine can fix.**
Conflating them is easy and wrong, so keep them apart:

- **Go stdlib CVEs** come from the toolchain gocryptfs was compiled with.
  Alpine bumping the package revision and rebuilding changes that, which is why
  the Go-stdlib block this file used to carry cleared on its own: 3.24's
  `2.6.1-r6` is built with go1.26.8.
- **Vendored dependency CVEs** (every entry in the list today, all
  `golang.org/x/crypto`) come from gocryptfs's own `go.mod`. Alpine builds the
  release as published and does not patch dependency versions, so **no number
  of Alpine rebuilds will move `x/crypto` off v0.33.0.** Only a gocryptfs
  release that bumps its `go.mod` can. v2.7.0 (2026-11-11) does, to
  `x/crypto` v0.58.0, which clears every entry; it waits on Alpine
  packaging it (not done as of 2026-12-07).

Measured 2026-09-08, which is what settles it: 3.24 `2.6.1-r6` is go1.26.8 with
`x/crypto v0.33.0`, and edge `2.6.1-r7` is go1.26.5 with `x/crypto v0.33.0`.
The dependency does not budge across either.

So do not go looking for a newer Alpine to fix this. **edge is currently worse
than the pinned branch**, 20 CRITICAL/HIGH against the extracted binary versus
3.24's 12, because its `r7` was built with an *older* Go toolchain and so
reintroduces stdlib findings that 3.24 has already shed. 3.23 is worse again,
still on gocryptfs 2.5.4. An `ALPINE_VERSION` bump is a decision about the base
image, never a remediation for these entries.

Every entry carries an `expired_at` date (the file is YAML specifically for
this field) and a `statement` saying what would resolve it. Windows follow
severity, per ordinary risk-acceptance practice: 30 days for a `CRITICAL`, 60
for a `HIGH`, never past 90. This is not
optional formatting: an ignore-list entry with no expiry is an
indefinitely-suppressed CVE, which is its own security problem regardless of
how well-reasoned the original acceptance was.
`.github/workflows/security-ignore-audit.yml` re-checks every entry on a
schedule and opens or updates a tracking issue when one is stale or
approaching expiry, but the workflow is a warning system, not the
enforcement: `expired_at` failing the CRITICAL/HIGH gate is what actually
forces a re-decision if the workflow itself is ever broken or its issue
ignored. See docs/SECURITY.md's "Dismissal guidelines" for what qualifies a
CVE for dismissal at all (a sub-gate finding or a no-upgrade-path one, the
worked examples there, generally does not) and for why a GitHub dismissal
and an ignore-list entry have to move together.

### The licence inventory is generated, and its trigger is a weekly issue

`THIRD_PARTY_LICENSES.md`'s package table is written by
`scripts/generate-third-party-licenses.py`, not by hand. Do not edit a row in
it; run `make build && make third-party-licenses`. Everything outside the
`<!-- BEGIN GENERATED INVENTORY -->` / `<!-- END GENERATED INVENTORY -->`
markers is prose the script never touches.

It reads apk's own installed database inside the built image
(`/lib/apk/db/installed`), whose per-package stanza carries the exact version,
the licence from Alpine's `APKBUILD`, the aports subdirectory (`o:`) and, the
part that makes this work at all, the aports commit that built the package
(`c:`). That is the same commit the source links pin, so no scraping of
`pkgs.alpinelinux.org` is involved. The one field it does not carry is whether
the package came from `main` or `community`, which the link path needs, so
`apk policy` supplies that and the two are joined on the package name.

Two traps, both found by running it rather than by reasoning about it:

- **`apk policy` needs `apk update` first**, for the same reason the gocryptfs
  note above says so: `Dockerfile` removes the apk cache, and without an index
  `apk policy` reports no repository at all while still exiting 0.
- **The installed revision is often not the repository's current one.** When
  Alpine publishes a newer `-rN`, the installed version's `apk policy` block
  is left with nothing under it but `lib/apk/db/installed`, no repository URL,
  which is what a `fuse-common` one revision behind looked like. The parser
  falls back to another block for the same package, because `main` versus
  `community` is a property of the package rather than of a revision. The
  version and the commit still come only from the installed database, never
  from `apk policy`, so the fallback cannot pin the wrong source.

`.github/workflows/third-party-licenses-audit.yml` runs `--check` against a
freshly built image weekly and opens, updates or closes one tracking issue.
That is the trigger, and it is a warning rather than a fix, exactly like
`security-ignore-audit.yml`: nothing commits or pushes, so "CI never
autofixes" still holds with `resolve-apk-pins.yml` as its only exception.

Deliberately not a pull-request-validation check. The drift is caused by
Alpine publishing a revision overnight, not by anything in a pull request, so
gating pull requests on it would fail whoever is nearest rather than whoever
can act.

### `USER 1000` is inert on purpose, and `--user root` is the unprivileged choice

Do not "fix" the Dockerfile's `USER 1000` by making the Makefile honour it.
Every `docker run` target passes `--user root`, and under this project's
default runtime, rootless Podman, that *is* the unprivileged choice: the
container's root is the invoking user mapped through a user namespace, so
nothing runs as real root and the container gets exactly that user's access.

Passing `--user $(id -u)` instead is actively wrong there. That uid maps to a
subuid, not to the invoking user, and the container can no longer read the
user's own files. Measured on rootless Docker, which inverts the same way: a
0600 file owned by the invoking user reads back as `root`-owned inside the
container, and uid 1000 gets `Permission denied` on it. The failure looks like
it works, because the gocryptfs mount still succeeds and the read fails later.

Root is not what the FUSE mount needs either, which is the reason usually
assumed. `/bin/fusermount` and `/usr/bin/fusermount3` are both setuid root in
the image, so the helper escalates on its own; a full reverse-mode init,
mount, list and unmount cycle as a non-root uid confirms it. `--cap-add
SYS_ADMIN --device /dev/fuse` is what the mount actually needs.

The `_as_root` family is named for *what it backs up* (`/etc`, `/home`,
`/opt`, `/root`, `/srv`), not for the uid it runs as. Those need real host
root, which under rootless Podman means `sudo make backup_as_root`, not a
different `--user`. docs/PODMAN.md splits the two families on exactly this
line.

So `USER 1000` governs one case only: someone running the published image
directly, without the Makefile. That is worth keeping unprivileged, which is
why the line stays. `tests/test_container_user.py` locks the invariant, and
[#69](https://github.com/ivan-pinatti-labs/rsync-crypt/issues/69) is where it
was settled.

### Parallel agents need separate checkouts

More than one agent working in this repository at the same time must each get
their own checkout: a `git worktree`, or in a devcontainer-airlock session the
session's own clone made with `airlock-worktree`, as "Parallel work uses
separate checkouts" above says. They cannot share the checkout.

This was learned the hard way: two agents were dispatched into this
repository's checkout at once to verify two different dependency pull requests.
Each needed its own branch checked out, so they took turns swapping the shared
working tree out from under each other. One of them noticed its branch had
changed mid-task and moved itself into a worktree; the other never noticed,
which is the worse outcome, because a verification run against the wrong
branch still reports a result.

Nothing was lost that time. The failure mode to avoid is a passing gate or a
green test run that was measured against a branch nobody intended, which is
indistinguishable from a real pass in the report that comes back.

### `GOCRYPTFS_CIPHER` offers two spellings of one cipher, and one that cannot work

Reverse mode needs deterministic encryption, so gocryptfs enables the `AESSIV`
feature flag unconditionally. `aes-gcm` (no flag) and `aes-siv` (`-aessiv`)
therefore produce identical feature flags, verified by reading `.FeatureFlags`
out of `.gocryptfs.reverse.conf` after initialising each way. `xchacha` cannot
work at all: `gocryptfs -reverse -init -xchacha` exits 24 with "can't have both
XChaCha20Poly1305 and AESSIV feature flags", on 2.5.4 and 2.6.1 alike, so it is
long-standing rather than a regression. `backup.sh` now accepts the two
equivalent spellings, refuses `xchacha` with an explanation, and aborts on
anything else rather than falling back silently.
`tests/test_gocryptfs_cipher.py` executes the real `case` block.

### Makefile expansions are wrapped in `$(subst ",,${VAR})` on purpose

Do not "simplify" those back to `"${VAR}"`. `.env.example` quotes every value,
and `include $(ENV_FILE)` hands the quote characters to make as part of the
value, so `"${VAR}"` produces `""/mnt/my backups""`. Those two pairs do not
nest: the shell concatenates empty string, bare word, empty string, then splits
on the space anyway.

Unquoted was worse and is what this replaced. A blank value did not arrive as an
empty argument, it vanished, shifting every later positional argument down one
slot: a blank `GOCRYPTFS_CIPHER` put `GOCRYPTFS_SCRYPT_N` in the cipher slot and
left `__gocryptfs_encrypt_names` on its `true` default, silently turning on
filename encryption and defeating every filter rule (see the
`GOCRYPTFS_ENCRYPT_NAMES` gotcha above for why that breaks filtering).

`$(subst ",,${VAR})` strips the env file's quotes before make adds its own.
`$(patsubst "%",%,...)` does **not** work here, because `patsubst` operates on
whitespace-separated words and a value with a space arrives as two.
`tests/test_makefile.py` drives `make --dry-run` with blank and
quoted-with-space values and asserts both the argument count and each slot.

Only the seven variables that reach positional arguments are wrapped.
`--volume`, `--tag` and `--build-arg` sites are left alone deliberately: there
the env file's own quotes are the only quoting the shell sees, so a value with a
space already parses as one word, and stripping them without adding real quotes
would regress that.

### Config paths resolve against the env file, not the working directory

`BACKUP_FILTER_RULES`, `RESTORE_EXCLUDE_LIST` and `RESTORE_PATHS_FILE` are the
three variables documented with relative defaults, and `env_rel` at the top of
the `Makefile` resolves each against `$(dir $(abspath $(ENV_FILE)))` before it
reaches `docker run --volume`. Every other path variable is documented absolute
and is left alone, deliberately: a relative `BACKUP_SOURCE_FOLDER` is a bug
worth failing on rather than quietly resolving.

Before this, a relative value was handed to the container runtime untouched and
resolved against make's working directory, so `ENV_FILE=/elsewhere/.env.mine
make backup` (a combination `docs/USAGE.md` recommends) mounted whatever
happened to sit at that relative path *here*. When the two checkouts had not
diverged there was no symptom at all, which is what made it worth fixing rather
than documenting. Filed as
[#111](https://github.com/ivan-pinatti-labs/rsync-crypt/issues/111).

Three things about `env_rel` that look like they could be simplified and cannot:

- **Both branches strip the env file's quotes and the whole result takes
  exactly one pair.** Passing an absolute value through untouched looks
  tempting, since the section above says a `--volume` site relies on the env
  file's own quotes. It is wrong here: an unquoted absolute value is legal in
  an env file, and `/mnt/my backups/x.txt` written without quotes would reach
  the shell bare and split into two arguments, mounting neither path. That
  reasoning only holds while a value is passed through unchanged, and this one
  is being rewritten anyway. CodeRabbit caught it on #112 after the first
  version quoted the relative branch alone.
- **`$(filter /%,...)` has to strip quotes first, and tolerates the split.**
  `filter` operates on whitespace-separated words, so `/mnt/my backups/x.txt`
  arrives as two words. Matching any word is enough, because only the first
  word can carry the leading slash and a relative value never starts with one.
- **`$(subst /./,/,...)` collapses the join, not `$(patsubst ./%,%,...)`.**
  `patsubst` is word-based and mangles a path with a space, the same trap the
  section above documents.

The resolution is stated rather than inferred: when `$(dir $(abspath
$(ENV_FILE)))` differs from `$(CURDIR)`, the Makefile prints a two line note
naming both. And `_require_config_file` fails before `docker run` when a
resolved path is not a readable file, because the runtime's response to a
missing bind mount source is to create an empty *directory* and mount that, so
the container gets a directory where it expects a file and the real cause never
surfaces. `GOCRYPTFS_PASSKEY_FILE` already carried a guard against the same
artifact.

Which targets carry that check is decided by what each recipe **mounts**, not
by what it looks like it should need. `view` and `view_as_root` never mount the
filter rules and `view.sh` takes no such argument, so a check there only blocks
a valid run; `run_container` and `run_container_as_root` do mount them and so
need one. Attaching the calls by matching each recipe's passkey path instead
got both pairs backwards on #112.
`test_every_target_that_mounts_a_config_file_also_validates_it` asserts the two
sets are equal in both directions, which is the invariant rather than the two
instances.

That check tests `-r` as well as `-f`, so it matches what its own error
message claims. A regular file the invoking user cannot read would otherwise
pass and fail inside the container instead, and under rootless Podman or
Docker that is not a case the container can recover: `--user root` maps back
to the invoking user, so it has exactly the access this check does. See
"`USER 1000` is inert on purpose" below.

### `conf/*.example.txt` are templates; a user's own copies are gitignored

`conf/` ships three `.example.txt` files and `.gitignore` carries `conf/*.txt`
with the three un-ignored **by name**, so any other `.txt` there is somebody's
own copy and never reaches a commit. Not a `!conf/*.example.txt` glob: a
profile name may contain a dot, so `make new-profile NAME=foo.example` writes
`conf/backup-filter-rules.foo.example.txt`, which that glob matches, and the
generated copies would become tracked files. Found on #112.
`test_new_profile_output_is_always_gitignored` asks the real `.gitignore`
through `git check-ignore`, and `test_shipped_conf_templates_are_tracked`
guards the other direction. `.env.example` points at the example files
directly, which is what keeps a fresh clone working with no copy step.

`make new-profile NAME=<profile>` writes `.env.<profile>` plus a
`conf/<file>.<profile>.txt` copy of each example and rewrites the three path
variables in the generated env file to point at those copies, using relative
paths so the profile survives being moved. It refuses to overwrite an existing
file and rejects a `NAME` that is not usable as a filename suffix.

That overwrite guard tests `-L` as well as `-e`. `-e` is false for a dangling
symbolic link, and the two writes do not behave the same way about one: GNU
`cp` declines ("not writing through dangling symlink"), but the shell
redirection that writes the env file follows the link and creates its target,
so a link planted in the working tree redirected a write to any path the user
could write. Measured on #112, where 179 lines landed outside the repository
while the target printed "Created:" and exited 0. Do not rely on `cp`'s
refusal: it covers one of the two writes and is a coreutils behaviour rather
than a guarantee of this Makefile.
`test_new_profile_refuses_a_dangling_symlink` is parametrised over both write
mechanisms for that reason. It sits
alongside `help` in the `filter-out` list that decides whether a target
requires an env file, because it is the target that creates one.

Do not "fix" a customised filter list by editing `conf/backup-filter-rules.example.txt`.
That file is the shipped default every fresh clone starts from; local rules
belong in a profile copy.

### `pre-commit run --all-files` only sees tracked files

A new file passes locally and then fails in CI until it is `git add`ed. This has
bitten more than once, most recently on a new `ruff.toml` that cspell only
flagged once staged. `git add` first, then run the hooks.

### `.coderabbit.yaml` sets `auto_pause_after_reviewed_commits: 0` deliberately

The default is 5, which silently pauses automatic reviews once five commits on a
branch have been reviewed. The check stays green, so a pull request looks
reviewed when nothing has read its head; that cost twelve hours on
pre-commit-checklists#12. Do not restore the default.

The other half is not config-fixable: the plan's included-review allowance
**drops** a review rather than queueing it, so a push arriving while the quota
is exhausted is declined and never retried. Recovery is a manual
`@coderabbitai review`, or `full review` when the incremental logic has already
marked the commits as seen. `schema.v2.json` has no retry, backoff, queue or
poll setting anywhere in it.

### The deliberate lint suppressions, and why each exists

"Nothing is ignored" would be the wrong claim:

| Suppression | Where | Why |
| --- | --- | --- |
| `MD001 MD013 MD033 MD041`, and `MD013 MD033` | two blocks in `README.md` | The centred badge header and the crypto QR table are necessarily raw HTML. Scoped `disable`/`enable` pairs naming specific rules, never a file-wide disable. |
| `--ignore-checks QuoteCharacter` | the local dotenv hook | `.env.example` quotes its values deliberately. See the dotenv-linter section above. |
| `ignoreWords` | `.cspell.json` | Identifiers and third-party names, kept separate from the real dictionary `words`. |
| `unset` properties | `.editorconfig` | Each marks something a tool reports that cannot be fixed. See that file's comments. |

`.secrets.baseline` is not on the list: it allowlists zero findings, so it
suppresses nothing. Do not attach counts to any of this; earlier versions said
"38 `ignoreWords`" and similar and every number was wrong within a few commits.

### Do not write specific versions into prose

Renovate, Dependabot, Alpine's `-rN` rebuilds and `apk upgrade` all move
versions continuously, and none of them edit documentation. Every exact version
committed to prose therefore starts rotting immediately, and a confidently wrong
version is worse than none: it is the reader who trusts it who gets hurt. This
has already bitten three times, tracked as
[#72](https://github.com/ivan-pinatti-labs/rsync-crypt/issues/72) (an apk
revision in this file), [#78](https://github.com/ivan-pinatti-labs/rsync-crypt/issues/78)
(a whole inventory of them in `THIRD_PARTY_LICENSES.md`, since generated: see
"The licence inventory is generated" below) and a `2.6.1-r5` that
contradicted an `r6` measurement inside this same file.

Three cases, treated differently:

- **Incidental.** Say what the thing is, not which version it is: "the Alpine
  apk package that installed it", not "gocryptfs 2.6.1-r5". Nothing is lost.
- **An example a reader might copy** (an image tag, an env value, a `ref=`).
  Use `X.Y.Z` where the surrounding text can carry the meaning, and where a
  runnable command needs a plausible value, put the substitution instruction
  next to it rather than only in nearby prose. Point at the Releases page.
- **Evidence.** Keep the version, because a measurement without its subject
  cannot be checked: "an older `x/crypto` has CVEs" is unverifiable, while
  "`x/crypto v0.33.0`, measured on this date with this command" is. Carry a
  date and the command, and put a staleness note at the top of the section (see
  `docs/SECURITY.md`'s "Image Vulnerability Scanning" and
  `.trivyignore.yaml`'s header for the shape).

The test to apply: if this number changes and nobody updates this sentence, is
the sentence merely out of date, or is it now false and misleading? Generalize
the second kind. Version numbers in `Dockerfile` ARGs, `.pre-commit-config.yaml`
pins, workflow SHAs and `.env.example` defaults are configuration rather than
prose and are exempt; they are the things bots are supposed to move.

## User Preferences

- No em-dashes (`—` or `--`) in prose; use commas or parentheses instead
- No `|| true` in Makefile; use `docker inspect` conditionals instead
- `make clean` uses `docker inspect` pre-checks before `rm` to avoid false failures
- Do not add `|| true` as a general error suppressor; fail explicitly with a clear message
- Never add `Co-Authored-By: Claude`, "Generated with Claude Code", or any
  other AI attribution to a commit message, a pull request body, or a
  changelog entry. This is a hard prohibition, not a preference: it applies
  to every commit and every pull request, with no exception.
