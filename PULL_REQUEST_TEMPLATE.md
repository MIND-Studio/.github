<!--
  PR title must be a valid Conventional Commit — it becomes the squash-merge commit
  release-please reads. e.g.  feat(shell): add project switcher   /   fix(deps): widen peer range
-->

## What & why

<!-- What does this change and why? Link context. -->

Closes #

## How to verify

<!-- Steps for a reviewer to confirm it works (commands, URL, what to look for). -->

## Checklist

- [ ] Branch is typed + kebab-case (`feat/…`, `fix/…`, …) off `main`
- [ ] PR title is a Conventional Commit (`type(scope): summary`)
- [ ] CI is green (build gate + lint / typecheck / tests)
- [ ] Linked the issue with `Closes #N`
- [ ] Updated repo docs / `CLAUDE.md`·`AGENTS.md` if behavior or conventions changed
- [ ] No release tag or `CHANGELOG.md` edited by hand (release-please owns that)
