# Agent Harness Setup

Run in repo root. Inspect code first, so you can tailor the documentation exactly to the given repo. Fill placeholders with current facts only. Keep docs short.

````bash
mkdir -p "development docs/design-docs" "development docs/references" "development docs/plans/active" "development docs/plans/completed"
touch "development docs/plans/active/.gitkeep" "development docs/plans/completed/.gitkeep"
cat > AGENTS.md <<'EOF'
# AGENTS.md - Agent Map

Start here. This is a map, not a manual.

## Boot
1. Read `development docs/init.md`.
2. Read the repo runbook: `CLAUDE.md` or equivalent.
3. Read only task-relevant live docs.

## Live Docs
- `development docs/CONTEXT.md`: domain terms and architecture vocabulary.
- `development docs/design-docs/architecture.md`: modules, flows, invariants.
- `development docs/references/runtime-contracts.md`: services, storage, security, readiness, deployment.
- `development docs/plans/active/`: active non-trivial work.
- `development docs/plans/completed/`: historical plans only.

## Rules
- Current code and live docs are source of truth.
- Completed plans are evidence, not current design authority.
- Search code before trusting detailed doc claims.
- Record non-trivial work in an active plan; move it to completed when done.
EOF
cat > CLAUDE.md <<'EOF'
# CLAUDE.md - Runbook

## Purpose
<2-4 lines: what this repo does, stack, storage, external services.>

## Commands
```bash
<install>
<run>
<test>
<architecture-or-lint-checks>
```

## Architecture
```text
<entrypoint> -> <purpose>
<module>     -> <purpose>
```

## Runtime Facts
- Public interfaces:
- Storage:
- External services:
- Required env:
- Health/readiness:
EOF
cat > "development docs/init.md" <<'EOF'
# Development Docs Init

## Boot
1. Read `AGENTS.md`.
2. Read this file.
3. Read the runbook.
4. Read only task-relevant live docs.
5. Search code before trusting detailed doc claims.

## Structure
- `CONTEXT.md`: language and principles.
- `design-docs/architecture.md`: current shape.
- `references/runtime-contracts.md`: runtime contracts.
- `plans/active/`: active work.
- `plans/completed/`: history.

## Rules
- Keep live docs concise.
- Non-trivial changes need an active plan with goal, rationale, steps, verification.

## Recurring Grooming
Run a cautious diagnostic pass after sustained agent work or on a regular cadence. Scan for drift, fix one targeted issue at a time, and encode recurring findings in docs or checks.
EOF
cat > "development docs/CONTEXT.md" <<'EOF'
# Context

## Domain Terms
- <Term>: <definition>

## Architecture Vocabulary
- Module: interface plus implementation.
- Interface: everything callers must know.
- Depth: leverage behind a small interface.
- Seam: where behavior can vary without editing callers.
- Adapter: concrete implementation at a seam.
- Locality: change, test, and debug in one place.

## Principles
- Prefer deep modules over pass-through wrappers.
- The interface is the test surface.
- Use narrow caller-owned interfaces across layers.
- Do not add compatibility paths without an active caller and documented reason.
EOF
cat > "development docs/design-docs/architecture.md" <<'EOF'
# Architecture

## Intent
<runtime role>

## Layers
```text
<entrypoint> -> <purpose>
<module>     -> <purpose>
```

## Flows
1. <main flow step>

## Invariants
- <rule that must stay true>

## Checks
```bash
<architecture checks>
<relevant tests>
```
EOF
cat > "development docs/references/runtime-contracts.md" <<'EOF'
# Runtime Contracts

## External Services
- Service:
- Auth:
- Failure behavior:

## Storage
- Store:
- Namespaces:
- TTL:
- Ownership:

## Security
- Identity:
- Authorization:
- Side effects:
- Sensitive data:

## Readiness And Deployment
- Liveness:
- Readiness:
- Required env:
- Secrets:
EOF
````

After creation:
1. Replace placeholders by inspecting code, tests, env examples, routes, storage, clients, CI, and existing docs.
2. Keep only facts future agents need before editing code.
