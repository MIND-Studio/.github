# 🤝 Contributing to MIND-Studio

These are the shared conventions for every repository in the `MIND-Studio` org. Because
this file lives in the special [`MIND-Studio/.github`](https://github.com/MIND-Studio/.github)
repo, GitHub applies it to **every repo that doesn't ship its own** — issue forms, the PR
template, and these guidelines all propagate automatically.

> 🤖 **Working with Claude / agents?** The same rules in agent-facing form live in
> [`claude/mind-standards.md`](./claude/mind-standards.md), imported into each repo's
> `CLAUDE.md`. Edit conventions there too so humans and agents stay in sync.

## 🌳 Branches

Never commit to `main` — it stays releasable and protected. Branch off `main` with a
typed, kebab-case name: `feat/…`, `fix/…`, `chore/…`, `ci/…`, `docs/…`, `refactor/…`,
`test/…`, `perf/…`. Keep branches small, focused, and rebased on `main`. The
`release-please--branches--*` branches are bot-managed — don't touch them.

## ✍️ Commits

We use [**Conventional Commits**](https://www.conventionalcommits.org) with a scope where
it helps: `feat(shell): …`, `fix(deps): …`, `ci: …`.

| Type | Effect |
|------|--------|
| `fix:` | patch release |
| `feat:` | minor release |
| `feat!:` / `BREAKING CHANGE:` | major release |
| `chore` `ci` `docs` `refactor` `test` `perf` `build` | no release |

**Versioning, tags, and `CHANGELOG.md` are automated by [release-please](https://github.com/googleapis/release-please).**
Never tag or edit the changelog by hand — to release, merge the open
`chore(main): release X.Y.Z` PR.

## 🔀 Pull requests

1. Push your branch and open a PR against `main` (same-repo branches — no forks).
2. Give the PR a **Conventional-Commit title** — feature PRs are **squash-merged**, so the
   title becomes the release commit.
3. Fill in the template and link the issue with `Closes #N`.
4. Make sure **CI is green** — the build gate and any lint/typecheck/test gates are
   required — and get **one approving review** before merging.

## 🐛 Issues

File issues in the repo they concern, using the 🐛 Bug or ✨ Feature form. Include repro
steps / expected outcomes, label them, and reference them from PRs as `#N`.

## 📦 Shared packages

`@mind-studio/*` packages publish to **GitHub Packages**. To install them locally, set
`NODE_AUTH_TOKEN` to a PAT with `read:packages` before `npm install`. CI publishes on
release; don't publish from a laptop unless a repo's notes say to.

---

<sub>Questions about a specific repo? Check its `README.md` and `CLAUDE.md`/`AGENTS.md` —
repo-specific rules override these org defaults.</sub>
