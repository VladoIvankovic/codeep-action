# Codeep Review — GitHub Action

Run the [Codeep](https://www.npmjs.com/package/codeep) offline code reviewer on your pull requests — **inline annotations** + a **sticky summary comment**, with a configurable severity gate.

It's a thin CI wrapper around the Codeep CLI's `review` subcommand: deterministic, **offline, no API key**. The action scopes the review to the PR's changed files and renders the results.

The one exception is the optional [`fix`](#fixing-what-it-finds) input, which hands the findings to an agent — that runs a model, and needs a key. Reviewing never does.

## What it does

On each pull request it:

1. Resolves the PR's **changed files** via the GitHub REST PR-files API (robust to shallow clones — no `git diff` depth issues).
2. Runs `codeep review <files> --json --fail-on <level>` (the same reviewer you can run locally).
3. Posts a single **self-updating** summary comment (score, severity table, issues grouped by file).
4. Emits **inline annotations** on the changed lines.
5. **Fails the check** when an issue at or above `fail-on` is found (or stays green with `fail-on: none`).

## Quick start

Add `.github/workflows/codeep-review.yml` to your repo:

```yaml
name: Codeep Review
on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write   # needed to post the summary comment

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: VladoIvankovic/codeep-action@v2
        with:
          fail-on: error          # error | warning | info | none
          codeep-version: "4"     # the default; pin an exact version (e.g. "4.0.0") for reproducible reviews
```

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `codeep-version` | `4` | npm version, range or dist-tag of `codeep` to run. `4` is the newest 4.x release. Pin an exact version for reproducibility. |
| `fail-on` | `error` | Severity that fails the check: `error` \| `warning` \| `info` \| `none`. `none` = informational only. |
| `comment` | `true` | Post/update the sticky PR summary comment. |
| `annotate` | `true` | Emit inline annotations for each issue. |
| `files` | `""` | Space-separated file list to review, overriding PR-derived changes. Leave empty for normal use. |
| `max-annotations` | `50` | Cap on inline annotations emitted. |
| `max-issues-per-file` | `10` | Issues shown per file in the comment before `...and N more`. |
| `fix` | `false` | Hand the findings to an agent and open a pull request with the result. See [Fixing what it finds](#fixing-what-it-finds). |
| `fix-min-severity` | `warning` | Lowest severity a fix may act on: `error` \| `warning`. Suggestions are never eligible. |
| `fix-branch-prefix` | `codeep/fix` | Branch prefix for fix pull requests. The reviewed PR's number is appended. |
| `fix-timeout` | `600` | Seconds the fix agent may run (minimum 60). Separate from the review's own, much tighter bound. |
| `github-token` | `${{ github.token }}` | Token to read PR files + post the comment. |

## Outputs

| Output | Description |
|--------|-------------|
| `score` | Codeep score 0–100 (empty when skipped). |
| `total-issues` | Total issues found (`0` when skipped/clean). |
| `exit-code` | `codeep review` exit code (`0` passed, `1` tripped). |
| `skipped` | `true` when no review ran (not a PR, or no reviewable files). |
| `fix-pr` | URL of the pull request opened by `fix`, or empty when none was. |

```yaml
      - uses: VladoIvankovic/codeep-action@v2
        id: codeep
      - run: echo "Score ${{ steps.codeep.outputs.score }}, issues ${{ steps.codeep.outputs.total-issues }}"
        if: always()
```

## Fixing what it finds

Off by default. With `fix: true` the action hands what the review found to an agent, lets it edit the code, and **opens a second pull request** against the branch under review.

Codeep 4 ships no provider list and reads a key from the environment only at an address you approved, so the job sets up a provider before the action runs: import a [recipe](https://codeep.dev/docs/providers/#recipes) into a fresh config folder and approve the variable for that provider's address. The variable's name goes on the command line, never its value.

```yaml
permissions:
  contents: write        # to push the fix branch
  pull-requests: write   # to open the fix PR and post the comment

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - name: Give Codeep a provider
        run: |
          echo "CODEEP_CONFIG_DIR=$RUNNER_TEMP/codeep" >> "$GITHUB_ENV"
          export CODEEP_CONFIG_DIR="$RUNNER_TEMP/codeep"
          curl -fsSL -o "$RUNNER_TEMP/anthropic.json" https://codeep.dev/docs/providers/recipes/anthropic.json
          npx --yes codeep@4 provider import "$RUNNER_TEMP/anthropic.json" --yes
          npx --yes codeep@4 keys approve anthropic https://api.anthropic.com ANTHROPIC_API_KEY
      - uses: VladoIvankovic/codeep-action@v2
        with:
          fix: true
          fix-min-severity: warning
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

If your repository already keeps a `providers.json`, point `CODEEP_CONFIG_DIR` at its folder instead of importing a recipe, and still approve the variable.

> **One repository setting is required, and it is off by default.**
> Turn on **Settings → Actions → General → Workflow permissions → "Allow GitHub Actions to create and approve pull requests"**. Without it the review runs, the agent fixes the code, and the branch is pushed — and only the final step is refused with a 403, leaving the work stranded on a branch with no pull request. A workflow's own `permissions:` block **cannot** grant this one.

**The key goes in `env`, not `with`.** Reviewing needs none; the fix agent runs a model and does. Name the variable `<SOMETHING>_API_KEY`: the action looks for a non-empty variable ending in `_API_KEY` before it starts the agent, and without one it says so and skips the fix rather than failing quietly.

### What it will not do

- **Never pushes to the branch under review.** Your PR is left exactly as you left it; fixes arrive as a separate PR you can read, amend, or close.
- **Never merges anything.**
- **Never touches suggestions.** Only `error` and `warning` — acting on opinion produces churn and buries the findings that matter.
- **Never runs on fork PRs.** GitHub issues a read-only token there, so pushing a branch cannot work.
- **Runs with no shell, no git, no network.** The agent gets file editing and the test runner, enforced by the same capability boundary as any custom Codeep agent — not by asking it nicely in a prompt.

The fix step runs *after* the review is reported, and **never changes the check's outcome**. A failed fix cannot turn a passing review red.

### If the fix runs out of time

Reviewing is regex over a diff and finishes in seconds. A fix reads files, edits them and runs your test suite, so it gets its own budget — `fix-timeout`, 600 seconds by default. Running out is reported as a warning and the check keeps the review's result.

If you hit it regularly, raise `fix-timeout` or narrow what the agent takes on with `fix-min-severity: error`.

## Fork PRs (important)

On pull requests **from forks**, GitHub forces `GITHUB_TOKEN` to **read-only** regardless of the `permissions:` block — by design. The review still runs and you still get **inline annotations + a pass/fail check**; only the summary **comment** is skipped (you'll see a `::warning::` in the log). **Findings are never lost.**

> **Do not switch to `pull_request_target` just to comment on fork PRs.** That trigger runs with a write token; checking out and executing untrusted PR code under it leaks the token and your secrets. If you must comment on fork PRs, use the two-workflow `workflow_run` pattern (see GitHub Security Lab, "pwn requests").

## Upgrading from v1

- **Codeep 4 is the default.** `@v1` ran the newest Codeep 3.x; `@v2` runs the newest 4.x. Reviewing works the same way and still needs no key.
- **The fix agent needs a provider set up first**, as shown in [Fixing what it finds](#fixing-what-it-finds). Codeep 4 has no built-in provider list and does not read a key from the environment until you approve it.
- **No dashboard.** The `dashboard-token` and `dashboard-url` inputs are gone, with the codeep.dev dashboard they posted to. A workflow that still passes them keeps working: GitHub notes an unexpected input and the review runs as before. You can delete the `CODEEP_DASHBOARD_TOKEN` secret.
- To stay on Codeep 3 for now, set `codeep-version: "3"`. The action tells it not to report usage anywhere.

## How it relates to the Codeep CLI

This action wraps the `codeep` npm package's `review` subcommand:

```sh
codeep review [files...] --json --fail-on <error|warning|info|none>
```

The same deterministic, offline reviewer you can run locally or in any CI. The action just scopes it to the PR diff and renders the output. See the [Codeep CLI](https://www.npmjs.com/package/codeep) and `codeep review --help`.

## Security notes

- File paths are passed to the CLI via an **args array** (`shell: false`) with a `--` separator and a `./`-prefix guard against option injection; traversal/absolute/NUL paths are dropped.
- Comment writes are **best-effort**; the pass/fail check derives **solely** from `codeep review`'s exit code.
- The action talks only to the GitHub API and npm. It sends no analytics anywhere.
- Zero runtime dependencies beyond Node 24 built-ins.

## Versioning

Pin the action (`@v2` or a commit SHA) and `codeep-version` for reproducible reviews. Patch/minor updates land on the `v2` tag; `@v1` stays where it is and keeps running Codeep 3.

## License

MIT © Vlado Ivankovic
