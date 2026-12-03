# action-flake-lock

A composite GitHub Action that checks `flake.lock` of flakeyard repositories and
of projects generated from flakeyard templates.

It fails when the `rev` of a flakeyard input is not the commit of an immutable
release, when two nodes lock the same source, or when an input of the root is
not pinned in the form of [FY-0016][fy-0016]. It warns before the nixpkgs branch
of the lock reaches its end of life, and fails a scheduled run after it
([FY-0036][fy-0036]). It warns when the repository of a flakeyard input has
released a newer major version. It reads only the lock file and evaluates only
its own flake, so it runs before the project's flake is evaluated
([FY-0017][fy-0017]).

## Usage

```yaml
name: check

on:
  pull_request:
  schedule:
    - cron: "23 4 * * 1"

permissions: {}

concurrency:
  group: check-${{ github.ref }}
  cancel-in-progress: true

jobs:
  flake:
    name: flake
    runs-on: ubuntu-24.04
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@<commit> # v7.0.1
        with:
          persist-credentials: false
      - uses: flakeyard/action-setup-nix@<commit> # vX.Y.Z
      - uses: flakeyard/action-flake-lock@<commit> # vX.Y.Z
      - run: nix flake check --no-update-lock-file
```

Reference the action by full commit SHA, as above. It has no outputs: it
succeeds, or fails with every problem of the lock in the job summary and as
annotations of the lock file. Warnings and notices are listed there too and do
not fail it; past the end of life, only runs of the `schedule` event fail, so
keep a weekly scheduled run, as above. GitHub shows at most 10 annotations of
each kind per step, so when there are more errors or warnings, the tenth of that
kind says how many more the summary has. It has no warn-only mode. Its first
step runs [lib-actions][lib-actions], the shell library of its other steps,
which fails the job on a runner that the action does not support.

## Inputs

- `path` (default `flake.lock`): the lock file, relative to the workspace. Its
  real path must be a regular file inside the workspace.
- `allow-duplicates` (default empty): normalized sources that may be locked more
  than once, one per line, such as `github.com/nixos/nixpkgs` or
  `github.com/<owner>/<repo>?dir=<dir>`. A second nixpkgs for a tool that is
  broken on the stable branch ([FY-0036][fy-0036]) goes here.
- `pin-form` (default `true`): `false` switches the pin form rule off.
- `nixpkgs-eol` (default `true`): `false` switches the end of life rule off.
- `newer-major` (default `true`): `false` switches the newer major version rule
  off.
- `github-token` (default `github.token`): reads the releases of flakeyard
  repositories through the GraphQL API. It needs no permissions; it is
  validated, masked and given only to the step that looks up releases.

## Rules

The rules are those of [ADR-0001][adr-0001], [ADR-0002][adr-0002] and
[ADR-0004][adr-0004]. Only the end of life and the newer major version write
warnings and notices; the other rules report violations, which fail the run. A
flakeyard input is a node whose locked source is a repository of the owner
`flakeyard` on `github.com`, in any case.

- **Release**, always on: the `rev` of every flakeyard input is the commit of
  the tag of an immutable GitHub release `vX.Y.Z`, and its `ref`, when set, is
  `vX` of that major version or exactly that `vX.Y.Z`. A violation names the
  newest valid release of the major version and its commit. An input whose
  releases could not be looked up is reported apart, as "Could not verify", and
  fails the run as well. Releases are looked up once per repository, for at most
  50 repositories.
- **Duplicates**, always on: two distinct nodes with the same normalized source,
  also at the same `rev`, unless `allow-duplicates` lists it. Sources are taken
  from `locked` in the forms `github:`, `git+https`, `git+ssh`, `ssh://git@` and
  `https://github.com/<owner>/<repo>/archive/...`; host, owner and repository
  are compared in lower case without `.git` and a trailing `/`, and `dir` is
  part of the source. Other sources, such as GitLab, sourcehut, FlakeHub, other
  tarballs, `path` and indirect ones, are skipped. When exactly one input of the
  root has the source, the message has the `follows` lines that fix it. Nested
  nodes of a `lib-` repository of flakeyard, `github.com/flakeyard/lib-*`, are
  not counted ([FY-0040][fy-0040]): every atom pins `lib-atom` itself, so a
  project's lock has one per atom. A nested node is one that no input of the
  root names. Inputs of the root of such a repository are still compared among
  themselves, so two of them are a duplicate, and one of them next to nested
  nodes is not.
- **Pin form**, on unless `pin-form` is `false`: every input of the root with a
  node of its own is written as
  `git+https://github.com/<owner>/<repo>?ref=<ref>&rev=<40 hex digits>&shallow=1`,
  with `original.rev` equal to `locked.rev` and without `submodules`, `lfs` and
  `allRefs`; the `ref` of a flakeyard input is `vX`. Relative `path:` inputs
  inside the repository are exempt.
- **End of life of nixpkgs**, on unless `nixpkgs-eol` is `false`: for every
  input of the root whose normalized source is `github.com/nixos/nixpkgs`, the
  branch in the `ref` of its `original` is supported. `nixos-YY.05` and
  `nixos-YY.05-small` are supported until 31 December 20YY, `nixos-YY.11` and
  `nixos-YY.11-small` until 30 June of the year after, both to the end of that
  day in UTC. From 30 days before that day to its end the action warns. After
  it, the end of life is a violation in runs of the `schedule` event and a
  warning in runs of other events, so that it never blocks a pull request. Any
  other branch, or no `ref`, gets a notice that its end of life is not known.
  Every message says to switch to the next stable branch. The dates are part of
  the action: a change of the NixOS support policy is a release of it.
- **Newer major version**, on unless `newer-major` is `false`: one warning for
  every flakeyard input of the root whose repository has released a major
  version above its own, which its `ref` names or, without a `ref`, the newest
  release of its `rev`. Only immutable releases `vX.Y.Z` that are neither drafts
  nor pre-releases count, so a `v0` input warns once `v1.0.0` exists. The
  warning names the newest major version with its first release and that
  release's date, the newest release, the support of the input's major version
  under [FY-0024][fy-0024], 6 months from the first release of the next major
  version, and the release notes of the first release of every newer major
  version, which have the migration guides. It reads the releases that the
  release rule looked up, and never fails the run: an input whose releases could
  not be looked up gets no warning, since the release rule reports it. A nested
  flakeyard input gets no warning either: the flake that brings it pins it
  ([FY-0040][fy-0040]).

The action reads lock files of versions 5, 6 and 7, and fails on any other
version and on a missing lock file.

## Runner requirements

- A GitHub-hosted Linux runner on x86_64 or arm64, such as `ubuntu-24.04` or
  `ubuntu-24.04-arm`, on `github.com`. The first step of the action, the shell
  library [lib-actions][lib-actions], fails the job on any other runner,
  self-hosted ones included; GitHub Enterprise Server is rejected next. Both
  happen before anything is built.
- `nix` on `PATH` with the experimental features `nix-command` and `flakes`,
  such as from [action-setup-nix][action-setup-nix]. The action does not install
  Nix. Determinate Nix and Lix are not tested.
- `git` and `bash` of the runner.
- cache.nixos.org as a trusted substituter of that `nix`, as Nix has by default.

The action runs the `jq` and `gh` of its own [`flake.nix`](flake.nix), whose
only input is nixpkgs, by the store paths that [`tools.nix`](tools.nix) records
for each system ([ADR-0003][adr-0003]). It substitutes them from the binary
cache without evaluating nixpkgs, and never writes `$GITHUB_PATH`.

## Versioning

The public API is the inputs, the absence of outputs, the permissions of the
token, the runners and the rules of [ADR-0001][adr-0001], [ADR-0002][adr-0002]
and [ADR-0004][adr-0004]. Tightening any rule is a major release; before
`v1.0.0`, a `0.y` release ([FY-0024][fy-0024]). A new nixpkgs of the root flake,
which Renovate proposes once a month, is a patch release, since it changes the
tools that the action runs. See [VERSIONING][versioning].

## Development

Open the repository in its dev container,
[`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json), with
"Reopen in Container" in VS Code or `devcontainer up --workspace-folder .`.
`direnv` loads the development shell of [`dev/flake.nix`](dev/flake.nix) through
[`.envrc`](.envrc) ([FY-0012][fy-0012]): [atom-workspace][atom-workspace] joins
the tools of the atoms and `jq` and mikefarah `yq` for `tests/run.sh`, and
installs the git hooks each time the shell starts. The container runs
`devcontainer-setup` when it is created ([FY-0042][fy-0042]): it allows the
shell, fails when the shell or its git hooks are broken, and makes git record
worktrees by relative paths. Create worktrees inside the workspace with
`git worktree add .worktrees/<name>` and work in them from the same container;
git on the host must be 2.48 or newer to use them. Run `direnv allow` once in
every worktree, and run `direnv block` before you check out a branch you do not
trust, since entering the directory runs that branch's shell hook. Commit inside
the container, whose Nix store has the tools of the hooks. The checks below run
in it as in CI; tools that the shell does not have come from nixpkgs, such as
`nix run nixpkgs#reuse`. Nix on the host works as well: `direnv allow` or
`nix develop ./dev` gives the same shell.

The root [`flake.nix`](flake.nix) holds only the tools that the action runs,
`jq` and `gh`, from one pinned nixpkgs. The checks of the repository live in
[`dev/flake.nix`](dev/flake.nix), with its own lock, so that consumers fetch
none of them: `data-formats` (yamllint, biome, taplo and check-jsonschema of
[atom-data-formats][atom-data-formats] over the YAML, JSON and TOML files,
`action.yml` and `renovate.json`), `markdown` (markdownlint and lychee of
[atom-markdown][atom-markdown] over the Markdown files), `nix` (statix, deadnix
and the relative paths hook of [atom-nix][atom-nix] over the Nix files), `shell`
(shellcheck of [atom-shell][atom-shell] over the scripts), `text` (typos and
editorconfig-checker of [atom-text][atom-text] over every file), `treefmt`
(nixfmt, shfmt, prettier and taplo check the formatting), `workflows`
(actionlint and zizmor of [atom-workflows][atom-workflows] over the workflows
and `action.yml`), `workspace-tool-configs` (of [atom-workspace][atom-workspace]
for forbidden tool configuration files, [FY-0044][fy-0044]), the atoms over the
whole repository, `tools` ([`tools.nix`](tools.nix) records the store paths of
the packages of the root flake) and `unit` ([`tests/run.sh`](tests/run.sh)). The
`unit` check fetches the shell library at the commit that
[`action.yml`](action.yml) pins and gives it to the tests as `SHELL_LIB`, whose
harness and stubs of `gh`, `date` and `sleep` they use. Alone, `tests/run.sh`
needs `SHELL_LIB` set to a checkout of the library, mikefarah `yq` and `jq`,
which the development shell has. Run the checks with:

```sh
nix flake check --no-update-lock-file ./dev
```

The repository checks itself with [`test.yaml`](.github/workflows/test.yaml) on
x86_64 and arm64 runners: the job `tools` runs the action on the root
`flake.lock`, which consumers get, then builds every package of the root flake
and checks that each yields one store path, the job `action` runs the action on
a lock that passes and on one that breaks every rule, and
[workflow-check][workflow-check] checks `dev/flake.lock` with a release of this
action ([workflow-check ADR-0002][wc-adr-0002]), builds the checks of `./dev`,
checks the pull request title, `renovate.json` and the release behind its preset
tag, and reports `check / required`; its weekly run also checks every link of
the Markdown files and runs the audits of zizmor that need the network, with the
apps `markdown-links` and `workflows-online`. Before a pull request, run
`reuse lint`.

The weekly scheduled run of `test.yaml` checks the end of life of nixpkgs in the
root `flake.lock` with the action itself and in `dev/flake.lock` through
workflow-check ([ADR-0002][adr-0002]). Renovate updates the nixpkgs of the root
flake once a month as a `fix`, since a new release of the action ships the new
tools. Its pull request fails the check `tools` until `tools.nix` is regenerated
on its branch with:

```sh
nix run ./dev#update-tools
```

[`scorecard.yaml`](.github/workflows/scorecard.yaml) runs OpenSSF Scorecard with
[workflow-scorecard][workflow-scorecard]. The repository releases itself with
[workflow-release][workflow-release] through
[`release.yaml`](.github/workflows/release.yaml), whose release pull requests
are checked by a dispatched run of `test.yaml`. The design follows
[FY-0034][fy-0034] and [FY-0030][fy-0030].

## Bootstrap

Following [FY-0022][fy-0022], some checks of this repository are not released
yet. Until they are:

- REUSE runs locally before every pull request; an atom will provide it.

## License

[MIT](LICENSE).

[action-setup-nix]: https://github.com/flakeyard/action-setup-nix
[atom-data-formats]: https://github.com/flakeyard/atom-data-formats
[lib-actions]: https://github.com/flakeyard/lib-actions
[adr-0001]: docs/adr/records/0001-check-flake-lock.md
[adr-0002]: docs/adr/records/0002-end-of-life-of-nixpkgs.md
[adr-0004]:
  docs/adr/records/0004-warn-about-a-newer-major-version-of-flakeyard-inputs.md
[adr-0003]:
  docs/adr/records/0003-substitute-the-tools-from-recorded-store-paths.md
[versioning]: https://github.com/flakeyard/.github/blob/main/VERSIONING.md
[wc-adr-0002]:
  https://github.com/flakeyard/workflow-check/blob/main/docs/adr/records/0002-check-flake-lock.md
[workflow-check]: https://github.com/flakeyard/workflow-check
[atom-markdown]: https://github.com/flakeyard/atom-markdown
[atom-nix]: https://github.com/flakeyard/atom-nix
[atom-shell]: https://github.com/flakeyard/atom-shell
[atom-text]: https://github.com/flakeyard/atom-text
[atom-workflows]: https://github.com/flakeyard/atom-workflows
[workflow-release]: https://github.com/flakeyard/workflow-release
[workflow-scorecard]: https://github.com/flakeyard/workflow-scorecard
[fy-0022]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0022-bootstrap.md
[fy-0016]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0016-pin-form.md
[fy-0017]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0017-atom-contract.md
[fy-0024]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0024-versioning-and-support.md
[fy-0036]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0036-check-the-end-of-life-of-nixpkgs-in-flake-lock.md
[fy-0030]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0030-actions-workflows-and-release-bot.md
[fy-0034]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0034-check-every-repository-with-workflow-check.md
[fy-0040]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0040-share-code-through-lib-repositories.md
[atom-workspace]: https://github.com/flakeyard/atom-workspace
[fy-0012]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0012-develop-in-container.md
[fy-0042]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0042-set-up-the-dev-container-with-one-command-and-keep-worktrees-inside-it.md
[fy-0044]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0044-forbid-tool-configs-in-atom-workspace.md
