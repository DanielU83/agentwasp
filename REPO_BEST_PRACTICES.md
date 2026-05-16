# Repo Best Practices

A checklist of practices worth carrying into other repos. Distilled from patterns
that work well in this codebase. Use it as a baseline; trim what doesn't apply.

## 1. README structure

A README earns trust in the first screen. Order matters.

1. **One-line hero** — what the project *is*, not what it aspires to be.
2. **Install** — one paste-able command. No "first, clone, then..." prelude.
3. **What it does** — bulleted, concrete capabilities.
4. **What it is *not*** — set expectations explicitly. Cuts 80% of mismatched-issue
   tickets. ("Not a SaaS. Not multi-tenant. Not a coding agent.")
5. **Requirements** — hard numbers (RAM, disk, OS versions), not "modern system".
6. **CLI / API surface** — the commands a user will actually type.
7. **Architecture** — a 10-line ASCII diagram beats a 1000-word essay.
8. **Docs index** — links out to deeper docs, don't inline them.
9. **Status / maturity** — honest summary; link to the status doc.
10. **License + Support** — at the bottom, where readers expect them.

## 2. Honest status doc

Maintain a single source of truth (`docs/STATUS_AND_LIMITS.md` or similar) that
labels every non-trivial feature with a maturity tier:

| Tier | Meaning |
|---|---|
| **Stable** | Tested, in production, has regression coverage. |
| **Beta** | Happy path works; error cases rough. |
| **Experimental** | Wired up, but unproven / accumulates value with usage. |
| **Broken / disabled** | Known issue, do not rely on. |

Rules:
- README is marketing-adjacent. The status doc is the source of truth. State this
  explicitly at the top of the status doc.
- Every PR that adds a feature updates this table.
- Don't quietly upgrade a tier — earn it (tests, production usage, written notes).

## 3. Distribution & installer

- **One-line installer** that detects the platform and bootstraps dependencies.
- **Publish a SHA-256 checksum** next to the installer (`install.sh.sha256`) so
  users can verify before piping to a shell.
- **Document the verify-first path** in the README, not just the trust-me path.
- **Installer flags for non-interactive use** (`--yes`, `--no-start`,
  `--docker-only`) — CI and ops both need them.
- **Generate secrets at install time** (`openssl rand`) instead of shipping
  defaults. No `changeme123` in `.env.example`.

## 4. Operator CLI

Ship a single binary/script (e.g. `bin/wasp`) that wraps the lifecycle:

```
<name> start | stop | restart | status | logs | health
<name> update | backup | restore <file> | reset | uninstall
<name> onboard      # re-run configuration wizard
<name> help
```

Why: users learn one verb set instead of memorising `docker compose`, `systemctl`,
or app-specific incantations. Backups and uninstall live next to start/stop so
they're impossible to forget.

## 5. Repo hygiene files

The minimum kit:

- `README.md` — the entry point.
- `LICENSE.md` (or `LICENSE`) — choose deliberately; don't default to "MIT
  because everyone does."
- `CHANGELOG.md` — one entry per release, Keep-a-Changelog style.
- `VERSION` — single-line, machine-readable, matches the changelog.
- `.env.example` — every config var documented, with `AUTO` markers for
  installer-generated secrets. Never commit `.env`.
- `.gitignore` — committed before the first real commit.
- `CODE_OF_CONDUCT.md`, `docs/CONTRIBUTING.md` — even small projects benefit.
- `.github/` — issue templates, PR template, CI workflows.
- `CLAUDE.md` / `AGENTS.md` — invariants and entry points for AI agents that
  edit the repo (see §10).

## 6. Docs layout

Split docs by *user task*, not by *system component*:

```
docs/
  QUICKSTART.md         # first 10 minutes
  INSTALL.md            # full install reference
  DEPLOYMENT.md         # production / reverse proxy / VPS
  SECURITY.md           # threat model, disclosure policy
  STATUS_AND_LIMITS.md  # maturity map
  TROUBLESHOOTING.md    # symptom → fix
  CONTRIBUTING.md       # dev setup, release process
```

A reader with a problem should find their doc by *what they're trying to do*,
not by guessing which subsystem owns it.

## 7. Security defaults

- **One network-safety utility** shared across every code path that fetches a
  URL. Implement SSRF protection once (DNS rebinding, redirect re-validation,
  private-range blocking) and route every fetcher through it. Never re-implement
  per-skill.
- **Sandbox code execution** with layered defenses: subprocess isolation +
  `RLIMIT` + import allowlist/blocker + static AST scan as defense-in-depth.
- **Allowlists, not blocklists**, for outbound sensitive actions (e.g. recipient
  allowlist on email send).
- **Audit-log dangerous operations** (shell exec, file writes, self-modifying
  code) to a tamper-evident log.
- **Fail closed** — if the policy layer can't decide, deny.
- **CSRF + session binding** on every authenticated endpoint, not just the
  obvious ones.
- **Responsible disclosure path** documented in `SECURITY.md`.

## 8. Self-modifying / autonomous code (if applicable)

If the project writes or executes its own code:

- **Containment path** — writes restricted to a known prefix (e.g. `/app/src/`).
- **AST validation** before any write commits — reject syntactically broken
  patches.
- **Automatic backup** of the target file before every write.
- **`dry_run` mode** that returns a unified diff + verdict without touching the
  file.
- **Daily caps** on autonomous actions; rate-limit by category.
- **Audit log** of every modification with input, diff, and outcome.

These five together turn a scary capability into a reviewable one.

## 9. Output integrity (LLM-adjacent projects)

If the project ships LLM output to users:

- **Single chokepoint** for user-facing responses (one publish function). Never
  let response paths bypass it.
- **Bind text to actions** — verify that URLs, numbers, and capability claims
  in the response match what actually happened in the tool calls.
- **Redact prompt leaks** at the chokepoint, not at call sites.
- **Final-language guard** — enforce the requested output language at the edge.
- **No silent fallbacks** that quietly downgrade from "I did X" to "I would have
  done X."

## 10. Agent-friendly repo (CLAUDE.md)

If you expect Claude Code / Cursor / similar to edit the repo, maintain a
`CLAUDE.md` at the root with:

- **Source-tree map** — name each top-level module and what it owns.
- **Invariants** — the rules an agent must not break (e.g. "all responses go
  through `_safe_publish_response`", "every URL fetch goes through
  `utils/network_safety.py`").
- **How to add X** — adding a skill, a route, a migration, a connector. Give
  the canonical pattern so the agent matches existing style.
- **Test + lint commands** — exact invocations (`make test`, `make lint`).
- **What not to do** — anti-patterns specific to this codebase.
- **License footer** — so the agent doesn't suggest incompatible code.

Treat CLAUDE.md as a working contract, not a README rehash.

## 11. Architecture discipline

- **Event bus / queue** between surfaces (HTTP, chat, webhooks) and the core,
  not direct calls. Surfaces come and go; the core stays.
- **Plan → Critic → Execute → Reflect**, not a raw LLM-in-a-loop. Cap replans
  (`replan_budget`), detect loops (`storm_threshold`).
- **Named modules with single responsibility** — `memory/`, `policy/`,
  `scheduler/`, `skills/`, `world/`. If a new feature doesn't fit a module,
  consider whether the module taxonomy is wrong before adding a junk drawer.
- **Health probes** as first-class — every long-running service exposes a
  liveness + readiness check.

## 12. Release discipline

- Tag releases (`v2.7`) and match `VERSION` + `CHANGELOG.md` + git tag.
- Pre-release builds go through the installer too — if the installer breaks on
  a release candidate, that's a release blocker.
- Maintain a `bin/build-release.sh` (or equivalent) so releases are scripted,
  not artisanal.
- Keep an allowlist-built source tarball — ship only what you'd be comfortable
  reading aloud, not the full working tree.

## 13. License clarity

- Pick a license with a *user* in mind, not a vibe. BSL with a revenue
  threshold + sunset to Apache is fine; "we'll figure it out later" is not.
- State the license in *plain English* in the README ("you can self-host and
  modify freely below $1M aggregate revenue") alongside the formal text.
- Note the auto-conversion date if you use BSL.

## 14. Honesty as a feature

The single highest-leverage practice on this list:

- Tell users what doesn't work yet.
- Tell users what isn't multi-tenant, isn't tested at scale, isn't validated
  end-to-end.
- Put it in writing (`STATUS_AND_LIMITS.md`).
- Reference it from the README.

Projects that do this build durable trust. Projects that don't burn it on every
"why doesn't X work" issue.

---

## Quick checklist

- [ ] README follows the 10-section order
- [ ] `docs/STATUS_AND_LIMITS.md` exists and is current
- [ ] One-line installer + published SHA-256
- [ ] Operator CLI covers start/stop/status/logs/health/update/backup/restore
- [ ] `.env.example` documents every var; secrets are AUTO-generated
- [ ] Single SSRF/network-safety utility used everywhere
- [ ] Code-exec sandbox uses layered defenses (subprocess + RLIMIT + imports)
- [ ] User-facing output goes through a single binding/truth layer
- [ ] `CLAUDE.md` lists invariants and the source-tree map
- [ ] `LICENSE.md`, `CHANGELOG.md`, `VERSION`, `CODE_OF_CONDUCT.md` present
- [ ] `docs/SECURITY.md` includes a disclosure path
- [ ] Releases are scripted, tagged, and changelog-tracked
