# Development

The repository is a uv workspace containing two independent runtime
distributions and one code-free convenience metapackage.

```bash
uv sync --all-packages --group dev --frozen
uv run ruff format --check .
uv run ruff check .
uv run mypy packages/labtasker-client/src packages/labtasker-server/src
uv run pytest
uv build --all-packages
```

Use `uv run --python 3.11 pre-commit install` to install the Git hooks.
The hooks need Python 3.11 or newer to resolve a patched `filelock` through
`virtualenv`. The packages and tests still support Python 3.10.

Build and preview the documentation with the pinned Zensical development
dependency:

```bash
uv run zensical serve
uv run zensical build --clean
```

The generated `site/` directory is ignored. CI builds the site from scratch.
Pushes that change documentation on `main` publish the `dev` version to
GitHub Pages. A `vVERSION` tag publishes `VERSION`, moves the `latest` alias, and
updates the site's default redirect. Versioning uses Zensical's temporary Mike
integration until native Zensical versioning is available.

Use Conventional Commits for repository history: `type: summary` or
`type(scope): summary`. Choose the narrowest semantic type, such as `feat`,
`fix`, `refactor`, `test`, `docs`, `chore`, `build`, `ci`, or `perf`.

Configure GitHub Pages to deploy from the root of the `gh-pages` branch. The
documentation workflow retains older versions on that branch, so it deliberately
does not use the single-artifact Pages deployment flow.

## Dependency and release automation

Dependabot checks the uv workspace and GitHub Actions each week. Python updates
are lockfile-only: they refresh the versions exercised by the ordinary test
matrix without silently raising the distributions' declared lower bounds.
Runtime lower bounds move only when implementation, upstream support, or a
security requirement needs a newer version, and the affected minimum-version
test must move with them. A dependency may have a higher floor on a newer Python
version when the older release cannot run there; those markers are also exercised
by the minimum matrix. GitHub reads `.github/dependabot.yml` from the repository's
default branch.

Publishing a GitHub Release runs the complete ordinary gate, the real Linux
distributed suite, clean-wheel smoke tests, and then publishes all three
distributions through PyPI Trusted Publishing. Before the first run:

1. Create protected GitHub environments named `pypi`, `pypi-client`, and
   `pypi-server`, preferably with required reviewers.
2. Register `luocfprime/labtasker` and workflow `release.yml` as a Trusted
   Publisher for all three PyPI projects. Use environment `pypi-client` for
   `labtasker-client`, `pypi-server` for `labtasker-server`, and `pypi` for
   `labtasker`. Use a
   [pending publisher](https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/)
   for a project that does not exist yet.

The publishing workflow has no manual trigger. It accepts only a published
GitHub Release whose `vVERSION` tag exactly matches every maintained version
field. Separate jobs and environments publish the Client first, the Server
second, and the code-free metapackage last. Existing files are skipped on a retry
so a partially completed multi-project publication can resume without replacing
immutable PyPI files.

## Agent workflows

Repository-aware coding agents should start with the root `AGENTS.md`. It records
the product boundary, architectural invariants, source-of-truth order, and
validation expectations without loading the full specification into every task.

Repeatable, task-specific workflows live under `.agents/skills/`. Use the
`release` skill for versioning and release readiness, and the
`public-contract-change` skill when changing behavior across HTTP, Python, CLI,
persistence, and documentation surfaces. Use `documentation` for maintained
user guidance. Use `skill-development` when changing the public Agent Skill: it
uses a separate examiner and fresh candidate agents restricted to the public
skill, its bundled references, and task-facing public interfaces. The examiner
provisions temporary Servers and databases, checks observable results, and keeps
holdout questions and rubrics hidden from the reviser. Revisions are bounded;
failed or unexecuted cases remain visible in the report.

### Public interface approval

Before implementing any addition, removal, or observable change to a public
Python API, HTTP endpoint, CLI command or option, configuration field, or
persisted contract, present the exact proposed interface separately for the
maintainer to review. Include its name or signature, inputs, defaults, outputs,
errors, and compatibility effect as applicable. Obtain explicit approval for
that interface before implementing it.

Do not treat approval of a long specification, implementation plan, or broader
feature as approval for public interfaces embedded inside it. The review must
make the changed public surface easy to identify without rediscovering it in a
large document. After approval, update the specification, implementation,
tests, and user documentation together.

The [agent regression suite](https://github.com/luocfprime/labtasker/tree/main/tests/skill)
lives in `tests/skill/`, outside the installed skill and ordinary pytest discovery.
Each case contains `candidate.md`, private `examiner.md`, and executable setup or
checking scripts where applicable. Its README describes running the helpers and
dispatching candidate attempts. Evaluation reports, metadata, and raw evidence belong in ignored
`tests/skill/runs/`. Record the skill snapshot, software and case versions,
candidate configuration, and results so later runs can compare the same cases.

Agent regression tests assess whether a short user request leads to correct
operations: submitting experiments, checking progress, diagnosing waiting work,
selecting and recovering Tasks, configuring a connection, or adapting a script.
Questions give goals, necessary background, environment entry points, and real
constraints. They do not prescribe commands, APIs, pagination, execution steps,
or the expected conclusion. Detailed acceptance criteria stay with the examiner,
who checks results, unintended changes, interpretation, and avoidable questions
or detours while allowing different correct approaches.

For new features, extend the user workflow they enable. Low-level retry, fencing,
type, process-tree, and database behavior belongs primarily in ordinary automated
tests. The agent suite's scripts provision environments and verify operation
results. Validate those checks before grading candidates, and keep fixture
validation distinct from an agent pass. Record changed question versions rather
than presenting results from more prescriptive prompts as evidence for new ones.

## Package boundary

- `labtasker-client` contains the Client, Worker runtime, public Python API, and CLI. It
  does not depend on FastAPI, SQLAlchemy, or the Server package.
- `labtasker-server` contains the FastAPI/SQLite service and Server CLI. It does
  not depend on the Client package.
- `labtasker` is a code-free convenience metapackage that installs matching
  Client and Server releases.

Build artifacts must preserve that independence and include the Apache-2.0
license.

## Test suites

CI runs the ordinary test suite and independent Client/Server/full wheel
installation checks on Ubuntu with Python 3.10 through 3.14. Separate
compatibility matrices install both `labtasker-client` and `labtasker-server` on
each of those Python versions with every direct runtime dependency at its
declared minimum, then run each distribution's complete test suite. Another
isolated Python 3.10 job
resolves the newest dependency versions allowed by Client metadata on every run
and runs the complete Client suite as a non-blocking compatibility canary. The
canary complements the reproducible workspace lock with a fresh resolution.
Each Python version has a separate result, and one failure does not cancel the
other versions.
Formatting, lint, type checks, and the documentation build run once on Python
3.11. Packages are built once on Python 3.11, then the same wheels are tested on
independent and full installations on Python 3.10 through 3.14. The real
distributed launcher suite runs in the release workflow.

A focused macOS/Python 3.11 CI job checks database ownership, inherited locks,
local daemon startup and recovery, Command Worker cancellation, and Worker
fork/log isolation. This catches platform-specific regressions without requiring
ML dependencies on macOS.

CI and the release workflow also check the previous published Client against
the current Server over real HTTP. Run the same check from the repository root:

```bash
uv run python tests/compatibility/check_previous_client.py --client-version 2.1.0
```

The script uses `uv` to install Client 2.1.0 from PyPI into a temporary isolated
environment and starts the current Server with a temporary SQLite database.
It checks submission, retrieval, listing, claims, heartbeats, completion, failure
reports, and an empty Queue. This check needs access to PyPI and runs separately
from ordinary `pytest` collection. For the next release after 2.2.0, update the
baseline in both workflows and this command to the immediately previous
published v2 Client.

Ordinary unit and integration tests run without ML frameworks. The explicitly
marked launcher suite exercises real `torchrun` and Accelerate installations:

```bash
uv run pytest -m distributed_integration
```

Launcher coverage includes the supported outer-wrapper topology, environment
propagation, one completion reporter, at-fork context clearing, and rejection of
an inner per-rank Worker loop.

Run the self-contained submission benchmark when changing Client transport,
Task creation, Server transactions, or CLI startup behavior:

```bash
uv run python benchmarks/submission_throughput.py
```

It gives each scenario an isolated temporary database and real HTTP Server,
excludes Server startup from the timed region, verifies the final Task counts,
and prints JSON measurements for an explicit Python Client, the function-first
Python API, and a Bash loop that starts one CLI process per Task. Use
`--python-count` and `--bash-count` to adjust the sample sizes. Compare results on
the same machine; the benchmark deliberately has no machine-dependent pass/fail
threshold and is not part of the ordinary test gate.

Measure concurrent HTTP Clients and Worker-protocol claim/completion separately:

```bash
uv run python benchmarks/concurrent_throughput.py
```

The concurrent benchmark gives submission and execution phases separate SQLite
files, warms each Client before timing, verifies final succeeded counts, and
rejects missing or duplicate Task IDs. Adjust the workload with `--tasks`,
`--clients`, and `--workers`; compare results only on the same machine.

The historical implementation remains available on branch `v1`. A maintainer
may keep a separate v1 worktree for comparison, but contributors should not
assume that local worktree exists or edit it as part of v2 work. V2 intentionally
provides no protocol, database, configuration, or import compatibility with v1.
