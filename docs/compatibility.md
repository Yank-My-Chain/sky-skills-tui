# Locks and upstream compatibility

The managed release is **npm skills 1.9.0**. Sky also supports **1.7.0**, and both pass the live contract suite on every push. Upstream is actively developed, so compatibility is a tested boundary rather than an assumption about its latest code. An unverified release is rejected by the normal runtime.

A managed installation of an older supported release, such as 1.7.0 left by Sky 0.3.0, is replaced with the managed release automatically. Any other version is reported explicitly and left alone; `sky setup --upgrade` repairs it.

During development, 1.6.0 also passed the local CLI contract suite as a candidate, while 1.5.0 failed both lifecycle contracts because `add --json` did not produce the expected JSON array. Releases 1.7.5 through 1.9.0 changed several contracts. Sky handles each one, and the shapes from 1.7.6 and 1.8.1 also pass the live suite:

- **1.7.5:** `skills list --json` tags each row with a `status` (`tracked`, `untracked`, or `modified` since 1.9.0). It also lists locked skills that are not on disk as `status: "missing"` rows with `path: null`. Sky treats these skills as not installed.
- **1.8.0:** The project lock moves to schema 2. Upstream still reads schema 1 and migrates it in place the next time it writes the lock. It keeps every entry and re-derives `computedHash` only when the installed files still match. Sky therefore accepts project schema 1 or 2 with 1.8.0 and later, and only schema 1 with earlier releases.
- **1.8.0:** The folder hash algorithm changes (see [lock files](#lock-files)).
- **1.8.0:** Global installs from a local folder are recorded in the global lock (see [source support](#source-support-and-limits)).
- **1.8.0:** The agent catalogue moves from `dist/cli.mjs` into `dist/_chunks/remove.mjs`. Its contents are unchanged.

Candidate 1.11.0 also passes the live suite. It moves the agent catalogue again, to an `AGENT_SPECS` table in `dist/_chunks/discovery.mjs`, with the same agents.

Candidates 1.12.1 and 1.12.2 also pass the live suite. They drop iFlow CLI (`iflow-cli`) from the agent catalogue and keep the other 78 agents. Sky's picker still offers iFlow CLI, because every supported release accepts it. `RETIRED_AGENTS` in `agents.py` records the change, and the contract test checks each release against the catalogue for that release. Before Sky supports 1.12.1 or later, the picker and saved agent targets must use that release's catalogue.

Probing a candidate does not automatically enable it for normal use.

## Lock files

| Scope | Location | Schema | Hash |
| --- | --- | --- | --- |
| Project | `<project>/skills-lock.json` | 1 (2 since skills 1.8.0) | `computedHash`, SHA-256 of folder paths and file bytes |
| Global | `~/.agents/.skill-lock.json` | 3 | `skillFolderHash`, GitHub tree SHA or source folder SHA-256 |
| Global with XDG | `$XDG_STATE_HOME/skills/.skill-lock.json` | 3 | Same as above |

These are the [upstream project](https://github.com/vercel-labs/skills/blob/main/src/local-lock.ts) and [global](https://github.com/vercel-labs/skills/blob/main/src/skill-lock.ts) formats. Published-package contract tests define the supported behavior, since `main` can contain changes not yet published.

The app reads these files without writing them. All installation, update and removal writes belong to npm `skills`. Unknown metadata remains available in the viewer. Invalid files produce visible warnings. Old/future schemas remain readable where possible and block mutation, preventing upstream's old-global-lock migration from silently discarding entries. No automatic migration is attempted.

Lock entries are authoritative for provenance. Untracked installed folders are not silently added to the library or assigned an inferred source. A lock entry can remain visible even when files are missing.

## Status meanings

| Status | Meaning |
| --- | --- |
| unchecked | No source comparison has run during this session |
| current | Source folder matches the locked hash |
| outdated | Folder contents or recorded location changed |
| removed upstream | A readable source no longer contains the skill, or a recorded local source is gone |
| source unavailable | Clone/read failed; remote removal, privacy, authentication and offline access cannot be distinguished |
| unverifiable | Insufficient metadata, ambiguous source/name, unsafe recorded path, or unsupported provider |

The tool cannot infer a maintainer's declared deprecation policy: **removed upstream** means the skill disappeared from a confirmed readable source. GitHub 404s can also mean a private repository, so they are not treated as confirmed deletion. Checks preserve refs and group by both source and ref to avoid falsely marking a skill deleted on another branch.

Source hashes are compared with upstream's algorithms, which a small bundled Node helper reproduces:

- **Before 1.8.0:** paths sorted with JavaScript `localeCompare`, then each path and its bytes hashed. `.git` and `node_modules` are skipped.
- **1.8.0 and later:** paths sorted by UTF-8 bytes, then each path, its length and its bytes hashed, with CRLF normalised to LF in files without NUL bytes. `metadata.json`, `.git`, `__pycache__` and `__pypackages__` are skipped. `node_modules` is counted. Symlinks are followed only inside the skill folder.

A project lock's schema shows which algorithm wrote its `computedHash`: schema 1 uses the older one, schema 2 the newer. The global lock stayed at schema 3 across the change, so a global folder hash matches if either algorithm produces it. Global GitHub entries with a 40-character tree SHA use the repository's Git tree object; 64-character hashes use file content. Checks clone Git sources into a temporary directory and remove it afterward. No lock or installation directory is changed by checking.

## Source support and limits

Installation scope and source type are separate choices. **Project** scope installs into the current project and records `skills-lock.json`; **global** scope installs into your user directories and records the global `.skill-lock.json`. Either scope can use a Git repository as its source. A **local-path source** is a folder on disk, such as `./my-skills`, regardless of where its files are installed.

Before 1.8.0, `skills add ./my-skills --global` can install files but does not write a global lock entry. Its global lock-writing branch requires a normalized repository source identifier, which a local folder lacks. The project lock-writing branch does not have that requirement, so `skills add ./my-skills` records the source and folder hash correctly. This behavior is visible in the [1.7.0 install implementation](https://github.com/vercel-labs/skills/blob/v1.7.0/src/add.ts) and covered by Sky's live contracts.

With those releases, Sky blocks **local-path source + global scope** before installation, because an untracked installation would lack the upstream provenance needed to manage it. skills 1.8.0 fixed this: global local-path installs are recorded with their absolute source path and folder hash. Sky allows them with 1.8.0 and later, and the live contracts install, check, and remove one.

| Source | Browse/install | Check |
| --- | --- | --- |
| GitHub repositories | Yes, project/global | Folder hashes and refs; public tree SHA covered by network contract |
| GitLab/generic Git | Yes when the original URL is available | Folder hash and ref |
| Local directories | Project scope | Folder hash; missing local source detected |
| Global local directories | Yes with skills 1.8.0+; blocked with 1.7.0, which writes no global lock entry | Folder hash; missing local source detected |
| Well-known skill sites | Upstream listing/install; only successfully locked entries count as managed | Unverifiable in this version |
| Direct downloads / archives | Upstream can install, but may not generate a lock; reported as unsupported management | Unverifiable |
| `node_modules` entries | Existing lock entries displayed | Unverifiable; use upstream experimental sync directly |

Legacy generic-Git/GitLab entries with only `owner/repo` and no original URL are blocked for reinstall and unverifiable for checks: choosing GitHub would reinterpret their source. Duplicate names without a usable path are unverifiable. Plugin-scoped naming can differ between catalog results and lock keys; a mismatch is reported as a compatibility error rather than claiming successful tracking. Commit-SHA refs unsupported by upstream's shallow branch clone remain unavailable for checks.

Agent placement comes from `skills list --json` and may omit universal consumers that need no separate link. The lock itself does not fully describe agent targets, installation mode, or independent copies; choose these explicitly when reinstalling. Automatic update checks, persistent status caches, provider-specific website digests, and cross-project recursive scanning are not implemented.

## Contract coverage

The boundary in `upstream.py` validates JSON arrays, result status, required fields, scopes, and agent lists. `parse_available` is isolated because upstream explicitly rejects `--list --json`. Its ANSI/Unicode text structure is covered by fast fixtures and by the real CLI.

Live tests exercise `--version`, `add --list --full-depth`, `add --skill … --agent … --yes --json`, project/global and copy flags, `list --json`, and `remove … --yes`. They assert lock versions, keys, hashes, source URLs, refs, actual installed content, symlink behavior, error exits, update isolation, restore behavior, and disappearance. A Textual Pilot test drives the whole UI lifecycle against the real binary.

Run a candidate without changing supported versions:

```bash
uv run pytest --integration --skills-version 1.9.0
uv run pytest --integration --network --skills-version 1.7.0
```

The option requires an exact release version. Candidate runtimes are installed in separate pytest cache directories and allowed only by the test harness. See [development](development.md) for the release process and scheduled compatibility workflow.
