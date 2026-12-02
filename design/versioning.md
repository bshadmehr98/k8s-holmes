# Versioning and releases

This document says what a version number promises, how the next one is
chosen, and how a release reaches users. Part 1 is the same in every
project of this family; part 2 is this project's own.

## Part 1: the rules

### Semantic versioning

Versions follow [Semantic Versioning 2.0](https://semver.org):
`MAJOR.MINOR.PATCH`, for example `1.4.2`. The number is a promise about the
**public surface**, the things users rely on. Part 2 lists them for this
project. Anything not on that list can change in any release.

| Bump | When | Examples |
|---|---|---|
| **Major** (1.4.2 → 2.0.0) | Something on the public surface is removed, renamed or behaves differently, so a user may have to change their code, config, data or commands | an endpoint or flag removed, a default changed, a response field renamed, a file format the new version cannot read without help |
| **Minor** (1.4.2 → 1.5.0) | Something new is added and everything existing keeps working; or something is deprecated; or a minimum requirement goes up | a new endpoint, flag, option or function; a deprecation warning; Go, Node or Python minimum raised; a data migration that old versions cannot undo |
| **Patch** (1.4.2 → 1.4.3) | Nothing is added or changed on purpose: the code is brought back in line with its documentation | a bug fix, a security fix, a speed-up, a dependency update, a clearer error message |

When in doubt between two levels, take the higher one.

A few cases decided once, so they are not argued again:

- **A bug fix that changes documented behaviour** is a fix if the
  documentation was what we meant, and a breaking change if the bug was what
  we documented. Fixing behaviour to match the docs is a patch.
- **A security fix** is a patch even if it refuses something that used to
  work, when that something was the vulnerability. The changelog says so in
  bold.
- **Documentation only** needs no release: the documentation site publishes
  `main` as the `dev` version.
- **Tests, refactoring, CI and tooling** need no release on their own.

### Before 1.0

All projects start at `0.1.0`. While the major version is `0`, the levels
shift down by one (as Cargo and many others do):

- a breaking change bumps the **minor**: `0.4.2` → `0.5.0`;
- everything else, new features included, bumps the **patch**: `0.4.2` → `0.4.3`.

So `0.4.x` releases are always safe to take, and a new `0.y` means "read
the changelog first".

A project goes to `1.0.0` when its public surface is written down in part 2
and we are willing to keep it working for a while. That is a decision, not
a milestone in features.

### Deprecation

Nothing on the public surface disappears without warning. It is first
deprecated in a minor release (a patch before 1.0): it keeps working, the
documentation marks it, and using it logs or prints a warning naming its
replacement. It is removed no earlier than the next major (the next minor
before 1.0), and the changelog entry for the removal says what to use
instead.

### Prereleases

A version may carry a suffix: `2.0.0-rc.1` comes before `2.0.0`. Only
`-alpha.N`, `-beta.N` and `-rc.N` are used, because Python packages can
express exactly those (`2.0.0rc1`; `scripts/changelog.sh pep440` converts).
Prereleases are published but never become the default (`latest` on npm and
the image registries; pip skips them unless asked). Every major release
after 1.0 goes out as at least one release candidate first.

### The changelog decides

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Every pull request that changes what users get adds an entry under
`## [Unreleased]`, in one of six sections. CI checks this; a change nobody
can notice gets the `no-changelog` label instead.

| Section | Meaning | Bump (from 1.0) | Bump (before 1.0) |
|---|---|---|---|
| Removed | something on the public surface is gone | major | minor |
| Changed | existing behaviour differs; mark breaking entries **Breaking:** | major if any entry is breaking, otherwise minor | minor if breaking, otherwise patch |
| Added | something new | minor | patch |
| Deprecated | still works, will go | minor | patch |
| Fixed | behaviour brought back to what is documented | patch | patch |
| Security | a vulnerability closed | patch | patch |

The next version is the highest bump any entry asks for. Entries are
written for users: what they can now do or must now change, not which file
moved.

### How a release happens

The tag is the release, and nobody pushes it by hand:

1. **Choose.** The `/release` skill compares `main` with the latest tag:
   the `[Unreleased]` entries, the changes to the public surface it can see
   in the code, the commits. It proposes a version and the reasons for it,
   and flags anything that disagrees (say, only "Fixed" entries but a
   removed flag).
2. **Release pull request.** After the maintainer agrees, it opens a pull
   request that only renames `## [Unreleased]` to `## [X.Y.Z] - <date>`,
   starts a new empty `[Unreleased]`, updates the comparison links, and
   bumps the version in any file that holds one. Its title is
   `Release vX.Y.Z`. The maintainer reviews it and merges it. Closing it
   releases nothing.
3. **Tag.** On `main`, `.github/workflows/tag.yml` sees a merged
   `Release vX.Y.Z` commit, checks that the changelog's newest version is
   `X.Y.Z`, untagged and newer than every tag, and that every file holding
   the version agrees, then tags the merge commit `vX.Y.Z` and starts the
   release workflow. Any other commit to `main` releases nothing, even one
   that edits the changelog's version headings.
   Where a ruleset protects `v*` tags, the GitHub Actions app needs a
   bypass for creating them, or `tag.yml` is refused.
4. **Publish.** `.github/workflows/release.yml` runs all of CI on the tag,
   then publishes every artefact (part 2) and a GitHub release whose notes
   are that version's changelog section.
5. **Documentation.** The documentation site reads the tags: a new minor
   gets its own documentation version, a patch updates the docs of its
   minor.

A published version is never changed or reused. A broken release is fixed
by the next patch; a dangerous one is also yanked or deprecated on the
registries.

## Part 2: K8sHolmes

### What is released

One Python package, `k8sholmes`, on PyPI (`pip install k8sholmes`), and a GitHub release with the same
files and the changelog section. The web interface is part of the package. The version is written in one
place, `__version__` in `src/k8sholmes/__init__.py`; `pyproject.toml` reads it. The documentation site
publishes one version of the docs per minor release, plus `dev` from `main`.

### The public surface

1. **The command line** (design §15.5, `docs/cli.md`): the commands, their flags and defaults, the
   `--json` output, `K8SHOLMES_HOME`, and the exit codes (0 success, 1 failure, 2 usage).
2. **The store**: `$K8SHOLMES_HOME/k8sholmes.db`. Every version opens the store of every earlier version
   of the same major and migrates it by itself. A release that adds a migration is at least minor,
   because an older version then refuses the upgraded store; its changelog entry says so.
3. **Extensions** (design §5.5, `docs/extensions.md`): the entry point group `k8sholmes.capabilities`,
   the `Capability` object it returns, and the command capability files
   `$K8SHOLMES_HOME/capabilities/*.toml`.
4. **The Python API**: the names in `k8sholmes.__all__` and the error classes with what they mean.
5. **Exports and records** (`docs/records.md`): `report.json`, the export routes
   `GET /api/investigations/{id}/export` and `GET /api/reports/{id}/export`, and the records they hold. A new optional key
   is minor; a removed or renamed key is breaking.
6. **Permissions and safety**: what each capability class may do and which role may run it (design §5.2,
   §14.1). A change that lets a capability or role do more than before is breaking, whatever its size,
   because people approve K8sHolmes for a cluster on that basis.
7. The supported Python and Kubernetes versions.

**Defaults that change conclusions** (a default model, a prompt, a validation rule) change what users
see for the same cluster: such a change is minor and its changelog entry says so.

Not on the public surface: the web interface's pages and layout, and the HTTP routes under `/api/` it
uses (it is one program with the server), except the two export routes `docs/records.md` documents, modules and names not exported, log messages, the wording of reports, examples and tests.

### Where to check a change

| Surface | Look at |
|---|---|
| Command line | `src/k8sholmes/cli*`, `docs/cli.md` |
| Store | the migrations in `src/k8sholmes/store.py`, `docs/records.md` |
| Extensions | `docs/extensions.md`, the `Capability` model |
| Python API | `src/k8sholmes/__init__.py` |
| Permissions | design §5.2 and §14.1, the capability catalog (`docs/capabilities.md`) |
