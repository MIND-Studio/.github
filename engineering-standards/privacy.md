# 🛡️ Mind — Privacy Engineering Guardrails

> **Audience: us, the dev team.** Not marketing. This is the working reference for *how* we
> keep the promise the [vision](./vision.md) makes — and the list of things every one of us
> must keep an eye on so we never quietly break it.
>
> Companion docs: [vision.md](./vision.md) (warm register) · [privacy-and-sovereignty.html](./privacy-and-sovereignty.html) (user-facing) · [MIND-IDENTITY.md](../identity/MIND-IDENTITY.md) (canon).

---

## 🧭 The one principle everything else serves

> **Privacy by architecture, not by promise. The apps structurally cannot hoard the user,
> because they never hold the user's data.**

Every decision below is downstream of one idea: **the data lives on the user's cube (or a host
they chose), and we read it in place — we never need a copy, so we never keep one.** When you're
unsure what the "right" call is, ask: *does this choice create a copy of the user's data, or a
record about them, that lives somewhere they don't control?* If yes, it's wrong until proven
otherwise.

### The honest boundary (memorize this)

We can **fully eliminate** the *privacy* problem (third-party surveillance, central honeypots,
data leaving the user's control). We **cannot** eliminate the *security* floor — protecting data
on a device the user holds. That floor is irreducible for all software. **Never let copy or code
claim "fully private."** We sell **sovereignty and control**, and we engineer honestly toward it.

---

## 🗺️ How to use this doc

- Each **domain** below has: **The rule** (non-negotiable), **Watch** (things to keep an eye on),
  and 🚫 **Red lines** (instant review-blockers).
- 🟢 = established / enforced · 🟡 = open decision, must resolve before GA · 🔴 = known gap to close.
- The [Watchlist](#-the-living-watchlist) at the end is the consolidated "keep an eye on" set.
- The [PR privacy gate](#-pr-privacy-gate-definition-of-done) is the per-change checklist.

---

## 1. 🗄️ Data residency & flow

**The rule.** The **Pod** is the single source of truth. Apps and Workers read/write it over HTTP;
they never copy user data into their own stores. Views are *computed* (unions over the pod), never
*copied*. Bytes of user content never transit a third party.

**Watch.**
- Indexers and caches (the read-fast Workers) are **derived state** — they must be rebuildable from
  the pod and must never become a second home for data the pod doesn't have. Treat every cache as
  disposable and scope-bound.
- "Temporary" buffers on a Worker (uploads in flight, render scratch) are still user data — bound
  their lifetime, encrypt if persisted, and delete on completion.
- Logs are data too. A request log with full URLs leaks pod paths (which reveal content structure).

🚫 **Red lines.** Persisting user content in an app/worker database "for convenience." Sending
content bytes through any third-party service. A cache without an eviction + rebuild story.

---

## 2. 🧩 Third-party dependencies & the supply chain

**The rule.** **Zero third-party trackers, analytics SDKs, or ad code. Ever.** Self-host fonts,
JS libraries, and assets — never load them from a vendor CDN (that leaks every user's IP and
referer). The client must make **no network call we didn't deliberately author**.

**Watch.**
- 🟡 **Supply chain is now our biggest residual risk.** With trackers gone, the threat is a
  dependency (or a transitive one) that exfiltrates or has a CVE. Pin versions, lockfile-audit on
  CI, review new deps for network behavior, prefer fewer/smaller deps.
- Google Fonts, Sentry's default DSN, map tiles, gravatar, embed iframes (YouTube → `nocookie` at
  minimum, ideally none), "share" buttons — each is a silent third party. Catch them in review.
- OS webview runtimes (WebView2 → Microsoft, WKWebView/Android WebView → Apple/Google) have their
  own telemetry we don't fully control. Document it; it's not ad-tracking, but be honest about it.

🚫 **Red lines.** Any analytics/ads SDK. Any asset loaded from a domain we don't run. A new
dependency that phones home, added without a network-behavior note in the PR.

---

## 3. 🔐 First-party data discipline (what *we* collect)

**The rule.** With third parties gone, **we** become the only possible watcher. On every Worker,
hosted pod, and update/relay server we run: **collect the minimum, retain the briefest, log the
least.** "No third party" must never become an excuse for first-party hoarding.

**Watch.**
- **IP + timestamp + path** is itself a behavioral record. Truncate/avoid storing IPs; if needed
  for abuse defense, hash + short TTL. Strip or coarsen pod paths in logs.
- Define a **retention policy per data class** and enforce it with automated deletion, not goodwill.
- Metrics must be **aggregate and non-identifying** by construction (counts, not per-user rows).
- Error/crash reports must be **scrubbed of PII and pod content** before they leave the device.

🚫 **Red lines.** Indefinite log retention. Per-user behavioral tables "we might need later."
Joining IP logs to WebIDs. Crash payloads containing pod content or tokens.

---

## 4. 🪪 Identity, auth, sessions & cookies

**The rule.** Identity is **WebID + Solid-OIDC**. One sign-in, no per-app passwords. Tokens are
the keys to the user's life — treat them accordingly.

**Watch.**
- Session cookies (where used): `HttpOnly; Secure; SameSite=Lax|Strict; Path` scoped, short TTL.
- **Token storage on the client:** prefer the OS keychain / secure enclave over plain disk or
  `localStorage`. Never log tokens. Short-lived access tokens + rotating refresh.
- **Scope every grant to least privilege** — an app/agent token should reach exactly the paths it
  needs, nothing pod-wide by default.
- Provide a real **logout = revoke**: kill the session *and* the refresh token server-side, and use
  `Clear-Site-Data` for any web surface.

🚫 **Red lines.** Tokens in `localStorage` on a surface exposed to injected script. Long-lived
pod-wide tokens handed to a single app. Tokens or WebIDs in logs/analytics/crash reports.

---

## 5. 🛂 Access control (the heart of sharing)

**The rule.** Access is **granular, revocable, time-boxable** (Solid WAC/ACP). Grant exactly one
path, time-box it, revoke instantly. Default to **deny**; sharing is always an explicit user act.

**Watch.**
- 🟡 **Revocation must be real and prompt.** When a grant is revoked, derived indexes, caches, and
  any already-issued tokens for that path must stop working. Design for this from day one.
- Sharing is a **boundary crossing** (see §8). Once data reaches another party's pod, *their* pod
  holds a copy — our revocation can't reach it. Be honest in the UX: "they keep their copy."
- ❤️ **Health and similar sensitive domains**: default to time-boxed grants, surface expiry clearly,
  and make the audit of "who has access to what, until when" a first-class view.

🚫 **Red lines.** Any default-open ACL. A share flow that grants more scope than the UI implies.
Revocation that leaves a working cache/token behind.

---

## 6. 🤖 Agents & AI — the memory ≠ inference rule

**The rule (the one we're most likely to fumble).** **Storing memory locally is not the same as
thinking locally.** The agent's memory, skills, and audit trail live in the user's Workspace. But
*inference* sends the prompt **plus retrieved memory** to whatever model runs it.

- When inference runs **on-device / on-cube** → nothing leaves. Say so, loudly.
- When inference uses an **external model** (our hosted inference or a third-party model) → only
  *that turn's request* goes out, the user **chose** that model, and it's visible in the open.

**Watch.**
- 🔴 **Never let UI or copy imply conversations are private when inference is remote.** "Your memory
  is yours" is a claim about *where data lives*; keep it literal. (This is the exact gap flagged in
  the vision review — see [vision.md](./vision.md) §AI.)
- **Minimize what's sent at inference:** retrieve only the memory the turn needs, support redaction,
  and make the outbound context inspectable. Don't ship the whole memory to the model "to be safe."
- **Data-processing posture of model vendors:** ensure no-training / no-retention terms for any
  third-party model we route to; surface the vendor + its policy to the user at model-select time.
- **Audit log (Compass):** every agent action that touches data or crosses a boundary must be
  tamper-evident and user-visible. Agents act *for* the user, never around them.
- **Agent permissions** follow §5 — an agent gets scoped, revocable, least-privilege grants, not the
  keys to the whole pod.

🚫 **Red lines.** Sending full memory to a model by default. A remote model without no-retention
terms. Any agent action that bypasses the audit log. Copy that conflates local memory with local
inference.

---

## 7. 🔒 Encryption — at rest, in transit, end-to-end

**The rule.** TLS everywhere in transit (no exceptions, HSTS on). User data **at rest** on the
cube and on any hosted pod must be encrypted. Key management is part of the product, not an
afterthought.

**Watch.**
- 🟡 **Pod-to-pod messaging (Chat) and sensitive shares:** decide and document the **end-to-end
  encryption** posture. If a hosted relay or the recipient's host can read message bodies, the
  privacy claim is weaker than the marketing implies — resolve before Chat GA.
- 🟡 **Key custody:** where do device/pod encryption keys live, who can recover them, and what's the
  story if a user loses a device? Recovery vs. zero-knowledge is a real tradeoff — decide it
  deliberately, don't default into it.
- On hosted pods (pods.mind), prefer **encryption the host can't trivially undo** for the most
  sensitive classes; at minimum, strong at-rest encryption + tenant isolation.

🚫 **Red lines.** Any plaintext user data at rest. Any non-TLS endpoint. Shipping Chat as "private"
without a written, reviewed E2E decision.

---

## 8. 🌐 Network metadata & boundary crossings

**The rule.** Even with TLS and no trackers, **metadata leaks**: SNI/DNS reveal which hosts a user
contacts; pod-to-pod messages reveal who talks to whom; phone-home calls reveal who's running what.
Minimize the boundary crossings, and be honest that the remaining ones exist.

**Watch.**
- **Enumerate every outbound call** the client and cube make: pod reads, sync, agent inference,
  **update checks**, **push notifications** (route via Apple/Google — unavoidable third-party
  touchpoint if used; minimize payload, never put content in a push), telemetry, time sync.
- **Sync between the user's own devices** is a controlled boundary crossing — encrypt it, scope it,
  and make it user-visible. "It moves only when you send it, only where you send it."
- Update servers and license/heartbeat pings are a behavioral signal — make them content-free,
  low-frequency, and ideally non-identifying.

🚫 **Red lines.** Content (even snippets) inside a push notification payload. An undocumented
outbound call. Update/heartbeat pings that carry a stable user identifier without need.

---

## 9. 🖥️ Client app hardening (Tauri / native)

**The rule.** The native shell is now the only thing touching the data, so **its integrity is the
user's security.** Lock the webview down to first-party only and store secrets in OS-secure storage.

**Watch.**
- **CSP in `tauri.conf.json`:** `default-src 'self'`; no remote script/style/img. The webview must
  refuse to load anything we didn't bundle. No remote code execution paths.
- Disable/deny webview powers not needed (Permissions-Policy equivalents, devtools in prod, file
  access scope). Validate all IPC between webview and the Rust/native core — treat the webview as
  untrusted input.
- Store keys/tokens in the **OS keychain / secure enclave**, not plain files. Encrypt the local
  data-at-rest store. Sign and verify auto-updates (no unsigned update path).
- Be aware of and document **OS webview telemetry** (§2) — it's the runtime layer we don't own.

🚫 **Red lines.** A webview that can load remote origins. Unsigned auto-update. Secrets in plaintext
on disk. Unvalidated IPC that lets the webview drive privileged native calls.

---

## 10. ☁️ Hosted pods (pods.mind) — where "trust us" temporarily returns

**The rule.** Hosting is the on-ramp for people without a cube — and it's the **one place we *do*
hold user data.** That's a legitimate, honest tradeoff, but it must be labeled as exactly that, not
hidden behind cube-grade language.

**Watch.**
- 🟡 **Scope the absolute claims.** "Zero copies on our servers" and "never leaves your control" are
  literally true for the **local cube** and **weaker for a hosted pod**. Marketing and product copy
  must scope these to the cube, or qualify them for hosting. (Vision review §"cube vs host".)
- Strong tenant isolation, at-rest encryption, minimal operator access (break-glass + audited), and
  a clear migration path **off** us (true portability is a value, not a feature flag).
- A real **DPA, retention policy, and breach plan** for the hosted tier — because here, a breach
  *is* possible (the decentralized model's honeypot-immunity only holds for self-hosted cubes).

🚫 **Red lines.** Cube-grade privacy copy applied to hosted pods. Operator access to pod content
without audit. No documented exit/migration path.

---

## 11. 🔁 Sync, multi-device & sharing

**The rule.** A user has a cube *and* a phone *and* maybe collaborators. Every such link is a
deliberate, encrypted, scoped, revocable boundary crossing — never an implicit copy.

**Watch.**
- Conflict resolution and merge must not silently fan data out to a service that sees plaintext.
- Collaboration means the other party's pod **keeps its copy** — reflect that truthfully in UX and
  in revocation expectations (§5).

🚫 **Red lines.** A sync service that reads plaintext content. A "share" that can't be revoked or
that the user can't see the scope of.

---

## 12. ⚖️ Compliance, transparency & honesty contract

**The rule.** Our architecture makes most compliance *easy* — use that, don't squander it.

**Watch.**
- **GDPR/CCPA:** data minimization and erasure are nearly free in this model (the user holds the
  data; "delete" actually deletes). Make sure the hosted tier and any logs honor erasure too.
- **App Store / Play privacy labels:** declare honestly — ideally "data not collected." If a build
  adds telemetry or remote inference, the label must reflect it. Re-check on every release.
- **App Tracking Transparency (iOS):** if we never cross-track, we need no prompt — keep it that way.
- **The marketing↔engineering honesty contract:** engineering owns the truth of what ships. If copy
  claims something the build doesn't earn (esp. §6 AI, §10 hosting), it's our job to flag it. Proof
  pages must carry the device-security floor (§"honest boundary"), not just the warm claim.

🚫 **Red lines.** A privacy label that under-declares what a build does. Shipping copy that overclaims
relative to the running code. Telemetry added without updating labels + policy.

---

## 13. 🚨 Incident response

**The rule.** Decentralization shrinks the blast radius but doesn't remove it — the hosted tier,
the supply chain, the update channel, and shared infra are all real attack surfaces.

**Watch.**
- Have a written breach/disclosure plan for: hosted-pod compromise, a malicious/compromised
  dependency, a poisoned update, and a leaked signing key.
- Tamper-evident audit logs (Compass) and signed releases are prevention *and* forensics.

🚫 **Red lines.** No disclosure plan. No release signing. A dependency/update compromise with no
detection path.

---

## ✅ The living watchlist

The consolidated "keep an eye on" set — review this each milestone.

| # | Watch item | Status | Owner area |
|---|---|---|---|
| 1 | Supply-chain: dep audits, pinned versions, network-behavior review on new deps | 🟡 | Client + Workers |
| 2 | No third-party assets/SDKs sneaking in (fonts, embeds, CDNs, crash DSNs) | 🟢 enforce in review | All |
| 3 | First-party log/metric minimization + enforced retention deletion | 🟡 | Workers + hosted |
| 4 | Token storage in OS keychain; no tokens in logs; logout = revoke | 🟡 | Client + auth |
| 5 | Revocation is real (kills caches + issued tokens) | 🔴 design now | Access control |
| 6 | **Memory ≠ inference**: copy never implies remote inference is local | 🔴 | AI + product copy |
| 7 | No-retention/no-train terms for any external model; vendor surfaced to user | 🟡 | AI |
| 8 | Outbound model context minimized + inspectable | 🟡 | Agents |
| 9 | Pod-to-pod / Chat E2E encryption decision documented | 🟡 | Protocol + Chat |
| 10 | Key custody & device-loss recovery story decided | 🟡 | Core |
| 11 | CSP locks webview to first-party; signed updates; encrypted local store | 🟡 | Client (Tauri) |
| 12 | No content in push payloads; outbound calls enumerated & content-free | 🟡 | Client + infra |
| 13 | Hosted-pod claims scoped (not cube-grade); DPA + breach plan + exit path | 🔴 | pods.mind |
| 14 | App-store privacy labels match the build every release | 🟡 | Release |
| 15 | OS webview telemetry documented & disclosed | 🟢 document | Client |
| 16 | Incident/disclosure plan + release signing in place | 🔴 | Infra |

---

## 🚦 PR privacy gate (definition of done)

Before merging anything that touches data, network, auth, or the agent, confirm:

- [ ] **No new third party.** No SDK, CDN asset, embed, or dependency that phones home was added
      without a network-behavior note and review.
- [ ] **No new copy of user data.** Nothing persists pod content outside the pod; new caches are
      disposable and scoped.
- [ ] **Outbound calls accounted for.** Every new network request is enumerated, content-minimized,
      and justified. No content in push/telemetry/update payloads.
- [ ] **Least privilege.** Any new token/grant is path-scoped, time-boxable, and revocable; secrets
      go to secure storage, never logs.
- [ ] **AI honesty.** If the agent is involved: outbound context is minimized, the model + its
      retention terms are surfaced, and no UI implies local privacy for remote inference.
- [ ] **Logs are clean.** No PII, pod paths, tokens, or WebIDs in logs/metrics/crash reports.
- [ ] **Claims match code.** Any user-facing privacy copy this change enables is true for what
      actually ships (scoped to cube vs. hosted where relevant).

---

*If a situation isn't covered here, fall back to the one principle: **does this create a copy of the
user's data, or a record about them, somewhere they don't control?** If yes — stop, and bring it to
review.* 🧊
