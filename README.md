# agent-base

A Copier template that gives each project its own Claude Code container, a clone
of your fork in `main/`, and a `CLAUDE.md` covering the git and GitHub workflow.

Under that workflow, an agent finishes a single clear request by opening a pull
request, without asking first; an open-ended one, such as a discussion or a plan,
stops at a pushed branch. It then sees the pull request through: it watches the
checks after every push, folds each fix asked for in review straight into the
commit it belongs to so the history stays clean, and removes its branch and
worktree once the pull request is merged. There is no changelog to keep: the
commit history, in the `feat:`/`fix:`/`chore:`/`docs:` form the workflow asks for,
is the record of what changed.

An agent never edits what the template owns (its `CLAUDE.md`, `.gitignore` and
the layout around `main/`) inside a project, where `devenv update` would overwrite
it. When it thinks the base structure should change, it opens an issue on
`karshosphere/agent-base` with the reason and a proposed diff, signed with its
name, and tells you.

## Setup

Once per machine, from this repository:

```bash
mkdir -p ~/.local/blackice/claude-managed ~/.local/blackice/configs
touch ~/.local/blackice/configs/vim
cp CLAUDE.md ~/.local/blackice/claude-managed/CLAUDE.md
docker build -t agent-base:latest --build-arg UID="$(id -u)" --build-arg GID="$(id -g)" .
ln -s "$PWD/devenv.sh" ~/.local/bin/devenv
```

`devenv` runs from this clone rather than from GitHub, so pull it to pick up
changes to `devenv.sh`.

## Usage

```bash
devenv init TokyoBurnNvim       # asks for the fork's URL
cd ~/Blackwall/TokyoBurnNvim && devenv up && devenv claude-remote
```

Anything after the name is passed to `copier copy`, so the fork can be given up
front instead of at the prompt:

```bash
devenv init repo --data fork_url=user/agent-repo
```

Every `devenv` command works from anywhere inside a project folder.

## The shard

Each project has a `.shard/` folder that the agent reads at the start of every
session:

```
.shard/soul.md          the agent's soul, written by you
.shard/preferences.md   your preferences, added to as they come up
.shard/Dockerfile       what the container image is built from
```

The `character` answer names the remote connection that `devenv claude-remote`
opens, such as `Alt Cunningham`; without one the connection takes the container's
name. Only a short name is accepted.

`devenv claude-remote` reattaches to the remote session it last ran in the same
folder, when there is one from the last few hours, so restarting or updating a
container does not lose it. Otherwise it starts a new session and says so. Its
sessions run in auto permission mode.

The character also signs every commit made in the container. `Alt Cunningham`
commits as `Alt Cunningham <alt-cunningham@kaerosol.bot>`. Without a character,
commits are signed `agent <agent@kaerosol.bot>`. Your own `~/.gitconfig` is
never mounted, so its identity and settings stay on the host.

```bash
devenv init repo --data fork_url=user/agent-repo --data "character=Alt Cunningham"
devenv update --data "character=Alt Cunningham"     # for an existing project
```

The answer is kept in the copier answers file and `.env` beside the compose file,
where agents cannot write. Inside, the container's hostname is the project's slug.

## Watching issues

`devenv watch` goes through every running project and looks at its upstream
repository on GitHub: the fork's parent, or the fork itself when it has none. When
the watched user has opened an issue or pull request, or commented on one, since
the last look, it starts that project's agent on them. The agent replies on GitHub
or opens a pull request, as its `CLAUDE.md` says. Where it would normally ask, it
asks on the issue instead.

The agent takes instructions only from the watched user, `karnull` unless
`DEVENV_WATCH_USER` says otherwise. Anything anyone else writes is ignored, unless
the watched user refers to it and says it should be considered.

The checking is done with `gh` and costs no tokens; Claude only starts when there
is something to act on. The first run picks up the open issues and pull requests
the watched user has written on. After that, each run picks up what is new since
the run before, even when the run before failed, so a broken issue is tried once
rather than on every run. When each project was last checked is kept in
`~/.local/state/devenv`, or in `DEVENV_STATE` when it is set.

GitHub cannot reach the host to say something changed, so the watch runs on a
schedule. Every ten minutes from cron:

```
*/10 * * * * PATH=/usr/local/bin:/usr/bin:/bin:$HOME/.local/bin devenv watch
```

The `PATH` needs to find `devenv` and `docker`. Containers that are stopped are
skipped, and a project whose last run is still going is left alone until it
finishes.

Its sessions run in auto permission mode, with nobody there to approve
anything, so a push or pull request the permission check holds back does not
happen.

## Where things live

```
~/Blackwall/<name>/                the project and its .shard, mounted into its container
~/.local/blackice/devenv/<slug>/   compose.yaml, .env and the copier answers, host only
~/.local/blackice/gh.env           GH_TOKEN=..., read by every container, chmod 600
~/.local/blackice/configs/vim      a file, mounted read-only into every container as ~/.vimrc
```

`devenv init` renders the whole template into `~/Blackwall/<name>`, then moves
`compose.yaml`, `.env` and `.copier-answers.yml` out to
`~/.local/blackice/devenv/<slug>` and commits them
there. That folder is one git repository for every project, created by the first
`devenv init`. Nothing running in a container can change the compose file, so
it cannot change what the host runs. `.env` holds the project's absolute path,
so the compose file works from where it now lives.

The `Dockerfile` stays in the project, at `.shard/Dockerfile`. Add packages there,
with `apt-get`. The image is built from `.shard` alone, so anything else the build
needs goes in that folder too.

## What every cage has

Every cage builds on `agent-base`, a Debian trixie-slim image with git, gh,
Claude Code, vim, make, ripgrep, uv, Python 3.14 and copier, running with
`LANG=C.UTF-8`. Everything but Claude Code comes from Debian's own archive.
Claude Code has no Debian package, so it comes from Anthropic's apt repository,
and the build stops if that repository's signing key does not match its pinned
checksum. The checksum pins the key, not a version: Claude Code follows the
`stable` channel.

Python stays on the 3.14 series. Renovate proposes 3.14 patch releases, and
moving to a newer series is a change made by hand.

Python and copier are installed under `/opt/uv`, owned by root, so an agent can
run them but not replace them. `python3` and `copier` are on every cage's `PATH`,
so a project can be started from any copier template. An agent can still install
other Python versions and tools with `uv`, into its own home.

Language toolchains such as Rust, Go or a C compiler are not in the base image.
Add the one a project needs to its `.shard/Dockerfile`.

## Claude's files

```
~/.local/blackice/claude/                 shared by every container: login, sessions, memory
~/.local/blackice/claude-managed/         read-only in every container, at /etc/claude-code
  CLAUDE.md
  managed-settings.json
```

Every container mounts `~/.local/blackice/claude` as its Claude folder, so logging
in once, inside any container, covers them all, remote-control included.

The cost is that any agent can read and rewrite every other project's sessions,
memory and history, along with the shared login. The managed settings limit what
it can do with that. They take precedence over everything else and cannot be
changed from inside a container. `devenv` creates `managed-settings.json` on
first use with:

```json
{
  "allowManagedHooksOnly": true,
  "allowManagedMcpServersOnly": true
}
```

so hooks and MCP servers written into the shared folder by one agent never run
in the others. Hooks you do want go in `managed-settings.json` itself, and MCP
servers you do want are listed under `allowedMcpServers` there. A `CLAUDE.md` or
skill planted in the shared folder still reaches every container and can steer
its agent, including into running a script, so treat what is in there as
untrusted.

Each container is limited to 8 GB of memory and 1024 processes.

## Template changes

Projects are rendered from `gh:karshosphere/agent-base`, never from a local copy, so
only pushed changes reach a project. Copier renders the newest release tag, and
CI tags every merge to `main` that passes its checks, so a merged change reaches
projects as soon as its release is tagged.

## Releases

Every merge to `main` is released. Once every CI check passes, the `tag` job
publishes the merged commit as a GitHub release, tagged with the next
`vMAJOR.MINOR.PATCH` after the latest one, and the next `devenv init` or
`devenv update` uses it. The release notes are the merged pull request's
description, or each pull request's in turn when several merged since the last
release, so pull request descriptions are written for someone reading the
release. Nothing is bumped by hand; the version comes from the commits since the
last release:

```
feat!: …  or a BREAKING CHANGE: footer    major   v3.3.0 -> v4.0.0
feat: …                                   minor   v3.3.0 -> v3.4.0
anything else (fix, chore, docs, …)       patch   v3.3.0 -> v3.3.1
```

The highest bump among those commits wins, so a merge carrying one `feat:` among
several fixes is a minor release. Releases run one at a time, so two merges in
quick succession get consecutive versions rather than the same one. Tags that are
not `vMAJOR.MINOR.PATCH`, such as the old `Version1`, are ignored by both the job
and copier.

The `tag` job is the only part of CI that can write to the repository. It
creates the release and its tag through GitHub's API with the workflow's own
token, so no write credential is ever left in a checkout, and a pull request's
description is only ever written into the notes, never run. If the repository or
organisation limits what workflows may write, or protects tags with a ruleset,
allow GitHub Actions to create releases and `v*` tags.

To try a template branch before it is merged, point `devenv` at the fork and the
branch:

```bash
DEVENV_TEMPLATE=gh:karshPrime/agent-base devenv init repo --vcs-ref <branch>
```

To pick up template changes, run `devenv update` anywhere in the project, then
review and commit the result in both the project folder and `~/.local/blackice/devenv`.
Copier works on a copy of the project's files with a fresh git repository, so
nothing in the project's own `.git` runs on the host, and the results are moved
back. The project's `.git` is never copied, even when it is a file, and a
symlinked file at the project's root stops the update. Anything after
`update` is passed to copier. A file the template drops or renames, such as the
old `AGENTS.md`, is removed from the project; anything the template never had is
left alone.

## CI

Every pull request and every push to `main` runs `.github/workflows/ci.yml`:

```
shellcheck   devenv.sh
hadolint     Dockerfile and template/.shard/Dockerfile
build        the base image, then a project image on top of it
render       the template with and without a character, then docker compose config
```

Deliberate exceptions to hadolint's rules are listed in `.hadolint.yaml` with
their reasons. Every action, image and tool the workflow uses is pinned to an
exact version, and the workflow has read-only access to the repository. It runs
on `pull_request`, never `pull_request_target`, so a fork's code never sees this
repository's secrets.

## Dependency updates

Every version this repository depends on is pinned: the Debian base image and uv
by digest, GitHub Actions by commit, and Python, copier and other tools by exact
version. Renovate keeps those pins current. It runs from
`.github/workflows/renovate.yml` early on Sunday morning and, following
`renovate.json`, puts every update into **one** pull request, opened or updated
only before 6am on Sunday, so there is at most one Renovate pull request a week.
Its commits are `chore:` updates, so merging it is a patch release.
Releases younger than seven days are held back, and nothing is merged
automatically. Its Dependency Dashboard issue lists what is waiting.

A version Renovate would not otherwise find is marked with a comment on the line
above it:

```yaml
# renovate: datasource=pypi depName=copier
COPIER_VERSION: 9.19.1
```

Packages installed with `apt-get` are not pinned. Debian removes old versions
from its repositories, so a pinned package stops building; the pinned base image
covers them instead.

Renovate needs a token, set up once in `karshosphere/agent-base`:

1. Create a fine-grained personal access token with `karshosphere` as its
   resource owner, access to `karshosphere/agent-base` only, and these
   repository permissions: Contents, Pull requests, Issues and Workflows read and
   write, Metadata read. If the organisation requires approval for fine-grained
   tokens, approve it under the organisation's settings.
2. Save it as the repository secret `RENOVATE_TOKEN`.

The workflow's own token cannot be used, as pull requests opened with it do not
start CI.

Run only one Renovate. Mend's hosted Renovate app follows the same
`renovate.json` but on its own timetable, so if it is installed for
`karshosphere`, remove this repository from it, or both will open pull requests.

To try it, run the renovate workflow from the Actions tab with a dry run of
`full`. The log lists every dependency found and the updates it would open.
