# 🎛️ Mind — Frontend Engineering Guardrails

> **Audience: us, the dev team.** Not marketing. This is the working reference for *how* we
> keep every Mind client feeling like one product built by one team — and the list of things
> each of us must keep an eye on so the fleet never quietly drifts apart.
>
> Companion docs: [privacy-engineering.md](./privacy-engineering.md) (the privacy contract — this
> doc defers to it on data/network/native) · [vision.md](./vision.md) (warm register) ·
> [MIND-IDENTITY.md](../identity/MIND-IDENTITY.md) (canon).

---

## 🧭 The one principle everything else serves

> **Every Mind client is the same client wearing a different app. One stack, one design system,
> one set of gates — consistency is the default; divergence is the thing you have to justify.**

A user moving between Notes, Drive, and Chat should feel zero seams. An engineer dropping into
*any* repo should find the same tooling, the same scripts, the same shape. When you're unsure what
the "right" call is, ask: **"Would this make this repo different from its siblings?"** If yes, it
needs a written reason — an inline comment, a watchlist row, a documented exception. No reason, no
divergence.

### What this doc governs (and what it doesn't)

- **In scope:** the Next.js **`@mind-studio/ui` consumer apps** as one class — shell, notes,
  builder, calendar, chat, contacts, dock, drive, landing, photos, slides, whiteboard, codespaces,
  videos, projects.
- **Brand-customized apps** (projects/EmAI) are *first-class members* governed by the same rules —
  they diverge **only** through the sanctioned theme/brand mechanism (§7, §8), never through forked
  tooling or forked components.
- **The Tauri/native shell** gets a short hardening section (§13) that **defers to**
  [Privacy §9](./privacy-engineering.md), not a second copy of it.
- **Out of scope:** `mind-cli` (terminal, not a web client) and `mind-maps` (empty scaffold).

---

## 🗺️ How to use this doc

- Each **domain** has: **The rule** (non-negotiable), **Watch** (things to keep an eye on), and
  🚫 **Red lines** (instant review-blockers).
- 🟢 = established / enforced · 🟡 = in progress, must converge · 🔴 = known gap to close.
- The [Watchlist](#-the-living-watchlist) at the end is the consolidated "keep an eye on" set.
- The [PR frontend gate](#-pr-frontend-gate-definition-of-done) is the per-change checklist.

---

## 1. 🔢 Versioning the design system (`@mind-studio/ui` + `@mind-studio/core`)

**The rule.** Consumers pin **exact versions** of `@mind-studio/*` — no caret, no range. A bot
(Renovate/Dependabot) opens the bump PR **fleet-wide** on every DS release, so no human is the
single point of "who remembers to upgrade." The whole fleet converges on **one version** of `ui`
and one of `core`; lasting drift is a 🔴, not a lifestyle.

**Watch.**
- 🟡 **The fleet is mid-convergence.** `ui` is rolling `0.4.0 → 0.5.0` (the semantic-token release,
  adopted via shell#18/drive#13/whiteboard#10/codespaces#23); `core` baseline is `0.7.x`. Track the
  laggards to zero — a repo more than one minor behind after the rollout window is 🔴.
- **Sanctioned exceptions are allowed but must be loud.** `projects` deliberately rides
  `@mind-studio/core ^0.8.0` (its own newer pin — *do not downgrade*). Any such carve-out carries a
  one-line reason in the repo **and** a row in the watchlist. An undocumented version delta is drift.
- **A DS gap is fixed upstream, never pinned around.** If you need a behavior `ui` doesn't have,
  add it to `ui` (§7) — don't hold a repo back on an old version to keep a local hack working.

🚫 **Red lines.** A caret/range pin on `@mind-studio/*`. An undocumented version delta between
siblings. Holding a repo on a stale DS version to avoid an upstream fix.

---

## 2. 🤖 Bump automation & the auto-merge safety bar

**The rule.** The version bot does the toil; **CI decides what's safe to merge unattended.**
Auto-merge is earned by passing gates, and it is **tiered** — because a DS bump is often a *visual*
change, and our current gates (Biome + Vitest + `tsc` + `next build`) catch **zero** visual
regressions.

- **Patch/minor of `@mind-studio/*`** → auto-merge on green **only once a visual gate exists**
  (build + smoke/visual check pass).
- **Until that visual gate exists** → the bot **auto-opens** DS-minor PRs but a human **approves**
  them. We do not pretend green CI proves a layout is intact.
- **Majors (DS or framework)** → **never** auto-merge. Human review + a tracked rollout window.

**Watch.**
- 🔴 **No visual-regression gate yet — this is the open gap that bounds tier-1 auto-merge.** Adding
  one (screenshot diff / Playwright visual / Chromatic-style) flips DS-minor bumps from
  human-approved to auto-merged. Highest-leverage gap in this doc.
- Framework bumps (Next.js, React) ride the **same** machinery and the same "majors never
  auto-merge" rule — don't invent a second process for them.

🚫 **Red lines.** Auto-merging a DS/framework **major**. Auto-merging a DS **minor** before a visual
gate exists. Treating a green text-only CI as proof the UI didn't break.

---

## 3. 🧱 The pinned toolchain baseline

**The rule.** Every repo agrees on the substrate, not just the DS. One **Node major** (pinned via
`.nvmrc` + `engines` in `package.json`, enforced in CI), **one package manager**, one **Next.js**
major and one **React** major fleet-wide, and **TypeScript `strict`** on everywhere. Framework
**majors** follow the §2 rule: never auto-merge, tracked rollout.

**Watch.**
- 🟡 **pnpm is the standard — migration in flight.** The fleet is moving **off npm onto pnpm**
  (committed `pnpm-lock.yaml`, no `package-lock.json`, no yarn). Until every repo is migrated this is
  a tracked transition; a repo still on npm is 🟡, not "fine."
- A single committed lockfile per repo is the reproducibility contract — never `.gitignore` it,
  never hand-edit it.
- TypeScript `strict` is non-negotiable; a repo loosening compiler options to go green is hiding a
  problem, not solving one.

🚫 **Red lines.** A second package manager in any repo. A missing/ignored lockfile. Disabling
`strict` or pinning a divergent Node/Next/React major without a documented reason.

---

## 4. 🎨 Formatting & linting — Biome, one tool

**The rule.** **Biome** is the single linter *and* formatter — not ESLint, not Prettier
(`next lint` was removed in Next 16; we don't bring it back). One canonical Biome ruleset is the
source of truth, extended/copied into each repo, graduating toward a published
**`@mind-studio/biome-config`** package. 2-space indent, width 100, recommended + React/Next domains,
scoped to app source (ignore generated/wasm/tauri/public/scripts/css).

**Watch.**
- 🟡 **Severity drift is the real enemy.** Adoption set violated rules to `warn` so gates went green
  without risky autofixes — `projects` carries ~62 warnings across 9 downgraded rules, `videos`
  downgraded `useMediaCaption` + `noCommentText`. A `warn` downgrade is a **temporary ratchet**: it
  carries an inline reason and the standing goal is **every repo on the same rules at error-level,
  warn-count → 0**.
- A **genuinely app-specific** relaxation (videos' `useMediaCaption` — preview `<video>` has no
  caption track) is a *documented exception*, not drift. Name it; don't let it spread silently.
- **Never run `biome --unsafe` broadly** — it rewrites React hook dependency arrays. Apply format +
  *safe* fixes only.

🚫 **Red lines.** ESLint or Prettier reintroduced. A permanent, unexplained `warn` override.
A broad `--unsafe` autofix sweep. A repo whose Biome config has silently diverged from the base.

---

## 5. 🧪 Testing

**The rule.** **Vitest** is the one unit/component runner; **Playwright** is the one E2E standard
(reach for it *only* when a repo needs E2E — don't reach for Cypress). We define **tiers, not a
blanket coverage number** (a coverage % incentivizes fake tests). `--passWithNoTests` is the honest
floor for scaffold apps; any app shipping real user features carries at least **smoke coverage of
its critical path**.

**Watch.**
- **Never fake a green gate, never delete a real suite to stay green.** Protected real suites:
  `slides` and `videos` run a `tsx scripts/smoke.ts` spec-pipeline (it *is* their `test`);
  `codespaces` has 102 tests that need `npm run tracker:build` (TTL fixtures) via `pretest`.
- The **script name** `test` means "the repo's real check," whatever tier that is — don't overwrite a
  meaningful smoke suite with a vitest no-op (§11 protects the vocabulary, not a specific runner).
- New real tests land per-app over time — deliberately *not* pre-faked. A 🟡 here is honest.

🚫 **Red lines.** Faking/disabling a suite to turn a gate green. Deleting `slides`/`videos`/
`codespaces`'s real tests. A second E2E framework alongside Playwright.

---

## 6. 🧩 Components — DS-first, don't fork

**The rule.** You **build from `@mind-studio/ui` primitives.** A local component is allowed only
when it's genuinely app-specific — *composing* DS primitives, not reinventing them. **Copying or
forking a DS component into an app is a 🚫 red line**: if the DS one is wrong, you fix it upstream
or add a prop — you don't clone it.

**Watch.**
- **Build-it-twice → promote it.** Anything you find yourself building in two apps is a signal to
  lift it into `@mind-studio/ui`. Duplicated local components are the slow death of the "same client"
  promise.
- A local component drifting toward "basically a Button" is a code smell — it means the DS primitive
  is missing a prop. Push the prop up, don't grow a parallel component.
- Brand customization is **never** a fork (§7, §8) — it's theme/props on the *same* components.

🚫 **Red lines.** A forked/copied DS component living in an app. A local reimplementation of
something `ui` already provides. A third app re-building a component two others already have.

---

## 7. 🎯 Design tokens & theming

**The rule.** **Tokens-only styling.** All color, spacing, typography, and radius come from
`@mind-studio/ui` theme tokens — its `./themes` export and `styles.css` (including the `0.5.0`
semantic set — success/warning/error/info). **Hard-coded hex, rgb, or magic px for a themeable
property is a 🚫 red line.** Default brand is **Mind Green**.

**Watch.**
- A **brand-customized** app (the EmAI/`projects` pattern) sets its identity through a **theme object
  only** — `src/lib/theme/<brand>.ts` plus sanctioned login-card props — never per-component color
  overrides. This is the *one* legitimate way to look different.
- **Fonts come through the sanctioned `next/font` wiring**: default-theme apps use the
  Fraunces / Hanken Grotesk / JetBrains Mono trio as CSS vars on `<html>`; brand apps keep their
  declared trio (projects: Space Grotesk / Geist). No ad-hoc font imports.
- The semantic-token migration is recent (§1) — when you touch styling, prefer the semantic token
  over a raw palette value so the alignment we just won doesn't erode.

🚫 **Red lines.** A hard-coded color/spacing value for a themeable property. Brand differentiation by
forking components or overriding tokens per-component. Fonts loaded outside the `next/font` wiring.

---

## 8. 🏷️ Brand-customized apps (the sanctioned divergence)

**The rule.** Brand apps (projects/EmAI) are governed by **every** rule in this doc — same Biome,
same Vitest, same toolchain, same gates, same DS-first discipline. Their *only* sanctioned
divergence is **theme + brand assets**, expressed through the §7 mechanism.

**Watch.**
- A brand app skips the default font-trio swap and keeps its own theme/login-card props — that's
  expected and documented, not drift.
- Verify brand props **per DS version** — e.g. the login-card `accent` prop is valid in core `0.8.x`
  even though it was implied removed for `0.7.0`. Don't assume; typecheck against the pinned version.
- A brand app is *not* a license to fork tooling. If a brand app's Biome/CI/test setup differs from
  its siblings beyond the theme, that's a regular divergence and needs a regular reason.

🚫 **Red lines.** A brand app with forked tooling, lint config, or gates. Brand differentiation
leaking past theme/assets into component or behavior forks.

---

## 9. ⚙️ The gate pipeline (CI + git hooks)

**The rule.** The gate is **defined once and shared**, not copy-pasted into 15 repos. The canonical
pipeline lives as a **reusable GitHub Actions workflow in `MIND-Studio/.github`**; each consumer's
`ci.yml` *calls* it. Husky + lint-staged hook config ships from the same shared source. The stages
are fixed fleet-wide:

- **pre-commit** = lint-staged → `biome check --write` on staged files (fast).
- **pre-push** = lint + typecheck + test (the slow `next build` is left to CI).
- **CI** = `biome ci` + test + build.

**Watch.**
- **Per-repo deltas are declared inputs, not forks.** `shell`'s Vault crypto is Rust→WASM, so its CI
  runs `npm run wasm` (Rust toolchain + wasm-pack) **before** typecheck — `tsc`/`next build` import
  the gitignored `src/lib/vault/pkg`. That's a workflow input, not a hand-rolled pipeline. (pre-push
  skips typecheck when `pkg/` is absent so non-Rust contributors aren't blocked.)
- When the gate changes, it changes **once** in `.github` — resist editing a single repo's `ci.yml`
  except to adjust its declared inputs.
- Sequence fleet-wide formatting/config sweeps against open app PRs — a Biome reformat touches ~69
  files and will conflict if mistimed. Use the clean-rebase trick (cherry-pick the *tooling* commit
  onto fresh main, drop the old formatting commit, re-run `biome check --write` from scratch).

🚫 **Red lines.** A repo whose gate stages diverge from the shared workflow without declared inputs.
A hand-edited `ci.yml` that forks the pipeline. Skipping the gate to "merge fast."

---

## 10. ♿ Accessibility

**The rule.** **WCAG 2.2 AA** is the fleet target. Biome's a11y rules at **error-level** are the
cheap automated floor. Interactive surfaces require **keyboard operability, a visible focus state,
and semantic markup**. Accessible behavior is **solved once in `@mind-studio/ui`** so apps inherit
it rather than each reinventing it.

**Watch.**
- Automated a11y rules catch maybe a third of real issues — the WCAG target is the bar, the linter is
  the floor, not the ceiling.
- App-specific relaxations (videos' `useMediaCaption` for caption-less preview video) are documented
  exceptions, folded into the §4 ratchet — name them, don't let them spread.
- New bespoke surfaces (the ones the DS doesn't cover) are exactly where a11y regressions hide —
  give them the same keyboard/focus/semantics scrutiny in review.

🚫 **Red lines.** Biome a11y rules silently downgraded without a documented reason. A new interactive
surface with no keyboard path or focus state. Shipping a custom control where the DS already has an
accessible one (§6).

---

## 11. 🗂️ Repo structure & conventions

**The rule.** A developer drops into *any* repo and finds the same shape. The doc names a **minimum
convention set**, enforced by convention + review:

- **Layout:** Next.js `src/app`, shared code under `src/lib/...`, theme at `src/lib/theme`, root-level
  `biome.json` / `pnpm-lock.yaml` / `.nvmrc` / `tsconfig.json`.
- **Standard script vocabulary:** `dev` / `build` / `lint` / `typecheck` / `test` mean the same thing
  in every repo. The slides/videos `test` = `tsx scripts/smoke.ts` case is a **named exception**, not
  a redefinition of the word.
- **Required docs:** every repo has a `README` (what it is, how to run it), an `AGENTS.md` (agent
  conventions — the **source of truth**), and a `CLAUDE.md` that **`@import`s `AGENTS.md`** rather
  than duplicating it. The shim is mandatory so Claude Code and any cross-tool agent read the *same*
  conventions from one file; `CLAUDE.md` never holds standalone content in a consumer app.
- **Env vars:** documented per repo; never commit secrets; never ship content/PII to the client
  bundle (cross-link [Privacy §3](./privacy-engineering.md)).

**Watch.**
- 🟡 **`CLAUDE.md` shim not yet universal.** Four consumer apps still lack the `@import` shim —
  **calendar, contacts, photos, projects** — so Claude Code there falls back to no conventions. Add a
  one-line `CLAUDE.md` (`@AGENTS.md`) to each; track the laggards to zero.
- 🟡 A future `create-mind-app` / template repo would make new apps born-compliant — worth it once the
  convention set is stable.
- When you add a script, make it match the vocabulary; a one-off script name is a small seam that
  compounds.

🚫 **Red lines.** Redefining a standard script name to mean something different (without naming the
exception). A new app that ignores the canonical layout without a reason. A missing
`README`/`AGENTS.md`, or a `CLAUDE.md` that duplicates conventions instead of `@import`ing `AGENTS.md`.

---

## 12. 📦 Performance & bundle budgets

**The rule.** Clients stay fast by default. We target lean bundles, code-split routes, and no
needless client JS (lean on Server Components where the framework offers them).

**Watch.**
- 🔴 **No enforced bundle-size budget yet — this is a known gap.** The intended end state is a
  size budget checked in CI (per-route or total client JS) that fails the gate on regression. Until
  then, watch bundle growth in review by hand.
- Self-hosted fonts/assets only (this is also a privacy rule — [Privacy §2](./privacy-engineering.md));
  no vendor CDN pulls that also bloat and leak.
- Heavy deps are a consistency *and* a performance cost — prefer fewer/smaller, and a new heavy dep
  in one app shouldn't silently become the fleet's default.

🚫 **Red lines.** A large client-bundle regression shipped without review. A new render-blocking
third-party asset. (Once the budget gate exists: a merge that blows the budget.)

---

## 13. 🩺 Error handling & observability (thin — defers to Privacy)

**The rule.** Errors fail **gracefully and consistently** (shared error boundaries / DS patterns),
and **observability never becomes a privacy leak.** This section is deliberately thin and
**defers to** [Privacy §3](./privacy-engineering.md) (first-party data discipline) and
[Privacy §9](./privacy-engineering.md) (client hardening) — where they overlap, the Privacy doc wins.

**Watch.**
- **No PII, pod paths, tokens, or pod content in logs/metrics/crash reports** — verbatim from
  Privacy §3. A frontend crash reporter is a third party and a data path; treat it as both.
- Use shared error-boundary patterns from the DS so failure looks the same across apps, not bespoke
  per-repo.
- Any client telemetry is governed by the Privacy doc first — if it's not allowed there, it's not
  allowed here.

🚫 **Red lines.** A crash/telemetry payload carrying pod content or tokens. A third-party error SDK
added without the Privacy §2 network-behavior review. Bespoke per-app error UX where a shared one exists.

---

## 14. 🖥️ Native / Tauri shell (defers to Privacy §9)

**The rule.** The `shell` wraps a Rust→WASM Vault core in a Tauri webview. Its **hardening rules live
in [Privacy §9](./privacy-engineering.md)** — CSP locked to first-party, secrets in OS-secure
storage, signed auto-updates, validated IPC. This doc does **not** restate them; it only adds the
*frontend-consistency* obligations.

**Watch.**
- The shell is still a `@mind-studio/ui` consumer — it obeys §1–§11 like every other app (same DS pin,
  Biome, Vitest, scripts, tokens).
- Its **one declared CI delta** is the wasm pre-step (§9). That's a workflow input, fully documented —
  not a license to fork the rest of the pipeline.
- When in doubt on anything touching data, network, or the webview boundary: **Privacy §9 governs**,
  this doc follows.

🚫 **Red lines.** (See [Privacy §9](./privacy-engineering.md) for the hardening red lines.) From a
consistency view: the shell forking tooling/components beyond its declared wasm step.

---

## ✅ The living watchlist

The consolidated "keep an eye on" set — review this each milestone.

| #  | Watch item | Status | Owner area |
|----|------------|--------|------------|
| 1  | DS version convergence: `ui 0.4→0.5` rollout finished, no repo >1 minor behind | 🟡 | All consumers |
| 2  | Sanctioned version exceptions documented (`projects` on core `^0.8.0`) | 🟢 enforce in review | projects + DS |
| 3  | **Visual-regression gate** — unlocks tier-1 DS auto-merge | 🔴 build now | CI + DS |
| 4  | Exact pins on `@mind-studio/*` + version bot opening fleet-wide PRs | 🟡 | Infra + all |
| 5  | **pnpm migration** off npm (committed `pnpm-lock.yaml`, no npm/yarn) | 🟡 | All consumers |
| 6  | Single Node/Next/React major + TS `strict` everywhere | 🟡 | All consumers |
| 7  | Biome severity converges: warn-count → 0, same rules at error | 🟡 | All consumers |
| 8  | `@mind-studio/biome-config` published (base config as a dependency) | 🔴 | DS + infra |
| 9  | Real tests land per-app; protected suites (slides/videos/codespaces) intact | 🟡 | All consumers |
| 10 | DS-first: no forked components; build-twice → promote to `ui` | 🟢 enforce in review | All + DS |
| 11 | Tokens-only styling; semantic-token adoption complete | 🟡 | All consumers |
| 12 | Gate pipeline centralized as reusable workflow in `MIND-Studio/.github` | 🟡 | Infra |
| 13 | WCAG 2.2 AA target; Biome a11y at error; a11y solved in `ui` | 🟡 | DS + all |
| 14 | Repo conventions + standard script vocabulary; `CLAUDE.md`→`AGENTS.md` shim everywhere (calendar/contacts/photos/projects pending); `create-mind-app` template | 🟡 / 🔴 template | All + infra |
| 15 | **Bundle-size budget** enforced in CI | 🔴 | CI |
| 16 | Observability carries no PII/pod content (defers to Privacy §3/§9) | 🟢 enforce in review | All + privacy |

---

## 🚦 PR frontend gate (definition of done)

Before merging anything that touches a client, confirm:

- [ ] **Versions in line.** `@mind-studio/*` is an exact pin on the fleet version (or a documented, watchlisted exception). No caret/range. Toolchain (Node/pnpm/Next/React/TS) matches the baseline.
- [ ] **No forked component.** Nothing reimplements or copies a `@mind-studio/ui` component; DS gaps were fixed upstream or via a prop, not cloned locally.
- [ ] **Tokens only.** No hard-coded hex/rgb/magic-px for themeable properties; brand changes go through the theme object; fonts through the sanctioned `next/font` wiring.
- [ ] **Lint/format clean.** Biome (no ESLint/Prettier); no new permanent `warn` override (or it's inline-justified); no broad `--unsafe` sweep.
- [ ] **Tests honest.** Vitest/Playwright as the runners; real suites not faked or deleted to go green; new user features carry smoke coverage of the critical path.
- [ ] **A11y.** Interactive surfaces are keyboard-operable with a visible focus state and semantic markup; Biome a11y rules at error (downgrades documented).
- [ ] **Conventions hold.** Standard script vocabulary, canonical layout, `README`/`AGENTS.md` present plus a `CLAUDE.md` that `@import`s `AGENTS.md`; per-repo CI deltas are declared inputs, not pipeline forks.
- [ ] **Privacy still true.** No PII/pod content/tokens in logs/telemetry/bundles; any new third party passed the [Privacy §2](./privacy-engineering.md) network-behavior review.

---

*If a situation isn't covered here, fall back to the one principle: **would this make this repo
different from its siblings?** If yes — stop, write the reason down, and bring it to review.* 🎛️
