# Upgrade Strategy: Syncing with Upstream OpenClaw

This repo is a **permanent fork** of [openclaw/openclaw](https://github.com/openclaw/openclaw) with custom Google Antigravity patches maintained on the `antigravity-patches` branch.

## Branch Layout

| Branch                | Purpose                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------- |
| `main`                | Clean mirror of upstream `openclaw/openclaw`. **Never commit local changes here.**          |
| `antigravity-patches` | Our custom patches rebased on top of `main`. **This is the branch you build and run from.** |

## Remotes

| Remote     | Points To                                                  |
| ---------- | ---------------------------------------------------------- |
| `upstream` | `https://github.com/openclaw/openclaw.git` (official repo) |
| `origin`   | `https://github.com/atrokhym/openclaw.git` (personal fork) |

## Upgrade Workflow

Run these steps whenever you want to pull in upstream updates:

```bash
# 1. Sync main with upstream
git checkout main
git pull upstream main

# 2. Push updated main to your fork (optional, keeps fork's main current)
git push origin main

# 3. Rebase your patches on top of new main
git checkout antigravity-patches
git rebase main

# 4. Resolve any conflicts if needed, then:
git push origin antigravity-patches --force-with-lease

# 5. Rebuild
npm run build  # or your build command
```

## Resolving Conflicts

Conflicts are most likely in these files (where our patches touch upstream code):

- `src/agents/model-selection.ts` — allowlist logic for Antigravity models
- `src/agents/pi-tools.schema.ts` — schema sanitization
- `src/agents/model-forward-compat.ts` — forward-compat model candidates
- `pnpm-lock.yaml` — lockfile (accept upstream, then `pnpm install`)
- `CHANGELOG.md` — accept upstream version

Most of our changes are **new files** (extension, tests, fetch modules) and won't conflict.

## What Our Patches Change

### New Files (conflict-free)

- `extensions/google-antigravity-auth/` — full auth plugin
- `src/infra/provider-usage.fetch.antigravity.ts` — Antigravity usage fetcher
- `src/agents/pi-embedded-runner.google-sanitize-thinking.test.ts`
- `src/agents/model-forward-compat.antigravity-gemini31.test.ts`
- `src/commands/auth-choice.apply.google-antigravity.ts`

### Modified Files (potential conflicts on upstream changes)

- `src/agents/model-selection.ts` — Antigravity forward-compat allowlist
- `src/agents/pi-tools.schema.ts` — `patternProperties` sanitization
- `src/agents/pi-embedded-runner/google.ts` — thinking tag handling
- `src/agents/model-forward-compat.ts` — Gemini 3.1 candidates
- `src/commands/models/list.registry.ts` — model list display
