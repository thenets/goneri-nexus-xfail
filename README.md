# nexus-xfail

Centralized xfail list for the Nexus test suites, maintained by #wg-nexus-ci-stability.

This repository is **public**. Record only the test id and a generic skip
reason (for example `skip due to flakiness`). Do not add logs, tracker links,
or investigation notes.

## Format

Each `.md` file corresponds to a test suite:

- `backend.md` — pytest node ids
- `playwright.md` — Playwright UI tests (`spec.ts: test title`)

```markdown
# tests/e2e/example/test_foo.py::test_bar

skip due to flakiness
```

```markdown
# example.spec.ts: test title as shown in the runner

skip due to flakiness
```

## Usage

The Nexus backend Makefile fetches `backend.md` automatically and passes it to
pytest via `--xfail-from-url`. To override or disable:

```bash
# Use the default xfail list (automatic)
make test-e2e

# Override with a different URL
make test-e2e XFAIL_URL=https://raw.githubusercontent.com/…/backend.md

# Disable xfail entirely
make test-e2e XFAIL_URL=
```
