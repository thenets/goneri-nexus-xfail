---
name: public-xfail-hygiene
description: >
  Keep this public xfail repository free of internal investigation details.
  Use whenever adding, editing, reviewing, or committing xfail/skip entries
  (backend.md, playwright.md, README, PRs, commit messages), when the user
  asks to skip, xfail, or quarantine a test, or when pasting flake triage
  into this repo. TRIGGER on: xfail, skip test, playwright.md, backend.md,
  goneri-nexus-xfail, public skip list, quarantine.
---

# Public xfail hygiene

This repository is **public**. Everything committed or posted on a PR is
world-readable. Treat every line as leakable.

The list only needs a **test id** and a **generic skip reason**. Internal
root-cause write-ups belong in private trackers or local notes, not here.

## When this skill applies

- Adding or editing `backend.md` / `playwright.md`
- Writing commit messages or PR titles/bodies for this repo
- Reviewing a diff that might copy investigation notes into markdown

## What to write

**Allowed**

- Pytest node id (`path/to/test.py::test_name`)
- Playwright heading (`relative/spec.ts: test title`)
- A short generic reason: `skip due to flakiness`, `flakiness`, `non-deterministic`

**Do not write** (in files, commits, PRs, or comments)

- Failure logs, stack traces, assertion text, screenshots, traces
- CI/CD run URLs, job names, artifact names, commit SHAs used as evidence
- Issue-tracker keys or links, chat logs, email, customer or user data
- Credentials, tokens, hostnames, cluster names, or environment dumps
- Flake rates, pass/fail counts, or step-by-step root-cause analysis
- Product implementation notes (function names, race descriptions, patches)

If the user pastes a private investigation, extract **only** the test id.
Use `skip due to flakiness` as the reason unless they explicitly supply
another equally generic phrase.

## Formats

Backend (H1 = pytest node id):

```markdown
# tests/e2e/example/test_foo.py::test_bar

skip due to flakiness
```

Playwright (H1 = spec path, colon, test title; nested describes optional):

```markdown
# some.spec.ts: test title as shown in the runner

skip due to flakiness
```

Do not add `Action:`, `Source:`, or any URL under the heading.

## Before commit / PR

1. Read the staged diff.
2. Strip anything that is not a test id or a generic reason.
3. Keep the PR body to “skip due to flakiness” — no evidence section.
