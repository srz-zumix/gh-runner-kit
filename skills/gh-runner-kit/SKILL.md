---
name: gh-runner-kit
description: GitHub CLI extension (gh runner-kit) for managing GitHub Actions self-hosted runners and listing organization and enterprise GitHub-hosted runner pools — listing runners, cordoning/uncordoning them to stop or resume job scheduling without deleting the registration, downloading/registering/running the actions/runner agent, and reporting fleet utilization, queue time, label demand, concurrency, recommended capacity, hosted runner cost and per-workflow activity, including the unaggregated job listing, Prometheus and step summary output, and the billing usage of an organization, user or enterprise.
---

# gh-runner-kit

Reference for gh-runner-kit — a GitHub CLI extension for GitHub Actions
self-hosted runner operations and GitHub-hosted runner pool listing for
organizations and enterprises:
listing runners, controlling whether they receive
new jobs (cordon / uncordon), running the runner agent itself, and reporting how
the fleet is used.

Version: 0.1.0

## Prerequisites

### Installation

```bash
gh extension install srz-zumix/gh-runner-kit
```

### Authentication

```bash
gh auth login
```

Repository-level runner operations require repository admin permission.
Organization-level runner operations (including the `group` cordon strategy)
require organization owner permission.

Enterprise-level self-hosted and GitHub-hosted runner listing requires runner
management permission (`manage_runners:enterprise` for a classic personal access
token).

## Repository agentic inspections

This repository permanently includes two independently runnable gh-aw workflows:
`actions-inspection-baseline.lock.yml` uses `gh api` without runner-kit, while
`actions-inspection-runner-kit.lock.yml` collects daily runner-kit snapshots and
reuses them offline. Do not remove the baseline when improving the optimized
backend. Neither workflow modifies runner registrations or settings.

The common coordinator always starts both:

```bash
gh workflow run actions-inspection.yml
gh workflow run actions-inspection.yml -f checks=reliability,performance -f days=7 -f daily_limit=1000 -f mode=report
gh workflow run actions-inspection.yml -f checks=configuration -f mode=issue
```

All coordinator inputs are optional: `checks` defaults to
`reliability,performance,configuration` (any nonempty distinct subset);
`days` to `7` (1-31); `daily_limit` to `1000` (1-1000 per intersecting UTC day);
`until` to execution time; `since` to `until` minus `days`; and `mode` to
`report` (`issue` creates one report issue per available backend).
Explicit bounds are whole-second RFC3339 timestamps; the start is inclusive,
the end exclusive and not in the future, and the period cannot exceed 31 days.
A rolling seven-day period can touch eight UTC dates, including partial days.
The daily schedule is 09:00 JST; defaults are in
`.github/aw/actions-inspection/config.json`.

Run a single backend:

```bash
gh workflow run actions-inspection-baseline.lock.yml -f checks=reliability
gh workflow run actions-inspection-runner-kit.lock.yml -f checks=reliability
```

Standalone backends accept the collection inputs but not `mode`; they always
retain reports without creating issues. Optional `expected_sha` pins the expected
default-branch commit and `correlation` identifies coordinator dispatches.

Prerequisite: organization-billed Copilot requests enabled for this repository.
The source Markdown and generated locks must be on the default branch.
Agents receive deterministic aggregates and at most 20 evidence items per check,
with 15 minutes/50 AIC for analysis. Detection has a separate 5-minute/50-AIC
budget. Collection is bounded to 30 minutes; the coordinator requests child
cancellation after its 60-minute deadline.

Use the coordinator summary's two run/issue links and `inspection-pair` artifact
for human comparison. No automatic comparison, API-call counting, benchmark or
subtask creation exists. Stable finding keys support manual subtasks. Equivalent
backend/revision/resolved-period/check settings reuse existing report issues.
Report mode never creates failure or detection issues either.

Child artifacts: `inspection-report` (compact facts/Markdown),
`inspection-evidence` (full deterministic results, definitions, and optimized
snapshots), `inspection-analysis` (detection-gated interpretation, requested
model selector, and available AIC). Retention is 30 days.

Both backends request `auto` for analysis and threat detection, overriding gh-aw's
model variables and its default `detection` selector. Automatic selection and
fallback can produce different models between stages or runs. Inspect each run's
native gh-aw agent and detection usage artifacts for model names when available;
names may reflect requests rather than verified responses. Missing usage is
unavailable, not zero. Different actual models or live observations invalidate
simplistic performance conclusions.

Checks separate reliability observations from flaky-test hypotheses; performance
wait includes dependencies/concurrency rather than pure runner queueing;
configuration uses actionlint/offline zizmor and explicitly unavailable settings.
Read current definitions as data, not proof of what historical runs executed.

For authoring, pin gh-aw to `v1.2.2`, then run:

```bash
node --test .github/aw/actions-inspection/*.test.mjs
gh aw compile actions-inspection-baseline actions-inspection-runner-kit \
  --validate --actionlint --no-check-update
```

Shared check prompts live under
`.github/workflows/shared/actions-inspection/`; workflow-only helpers under
`.github/aw/actions-inspection/`. Keep README and this skill synchronized.

## CLI Structure

```text
gh runner-kit                # Root command
├── available                # List runners a repository can use
├── billing                  # Billing usage of an organization, user or enterprise
│   ├── summary               # Gross, discount and net usage per product and SKU
│   └── usage                 # Billing usage lines, optionally summed with --group-by
├── cordon                   # Stop runners from receiving new jobs
├── extension                # Manage bundled Copilot CLI canvas extensions
│   ├── install               # Install bundled extensions
│   ├── list                  # List extensions bundled with this tool
│   ├── status                # Show installation status of extensions
│   ├── uninstall             # Uninstall extensions
│   └── update                # Update installed extensions
├── group                    # Organization runner groups
│   ├── create                # Create a runner group
│   ├── delete                # Delete a runner group
│   ├── list                  # List the runner groups of an organization
│   ├── repos                 # List the repositories that can use a group
│   ├── runner                # Runners of a runner group
│   │   ├── add                # Move a runner into a runner group
│   │   ├── list               # List the runners of a runner group
│   │   └── remove             # Remove a runner from a runner group
│   ├── update                # Update the settings of a runner group
│   └── view                  # Show the settings of a runner group
├── hosted                   # Organization and enterprise GitHub-hosted pools
│   └── list                  # List configured pools, including larger runners
├── job                      # Inspect the jobs of a single workflow run
│   └── timeline              # When every job and step of a run attempt ran
├── list                     # List self-hosted runners (organization by default)
├── metrics                  # Runner utilization and queue time reports
│   ├── capacity              # Recommended pool size per runs-on label set
│   ├── concurrency           # Jobs running at the same time, per time bucket
│   ├── cost                  # Billable time of the GitHub-hosted jobs, per OS
│   ├── export                # Prometheus or step summary output for monitoring
│   ├── jobs                  # The collected jobs, one row each, unaggregated
│   ├── label                 # Demand and supply per single label
│   ├── queue                 # Wait time per runs-on label set
│   ├── runner                # Activity per runner, label set or group
│   ├── runs                  # The collected workflow runs, one row each
│   ├── snapshot              # Inspect or filter snapshots offline, with compact metadata
│   ├── steps                 # Duration statistics per step of every job
│   ├── summary               # Fleet overview
│   └── workflow              # Failure rate, duration and retry rate per workflow
├── run                      # Download, register and run a runner agent
└── uncordon                 # Let cordoned runners receive jobs again
```

## Target Selection

`list`, `cordon` and `uncordon` target either an organization or a repository:

- `--type org` (default) — organization-level runners, using `--owner` or the
  owner of the current repository.
- `--type repo` — the runners registered to `--repo` (or the current
  repository). Passing `--repo` explicitly implies `--type repo`.

`list` additionally accepts `--enterprise [HOST/]ENTERPRISE` to list self-hosted
runners registered to an enterprise. It cannot be combined with `--owner`,
`--repo` or `--type`. Enterprise listing does not include every runner registered
to its organizations or repositories and does not list GitHub-hosted pools.

Organization listing with `list` and `hosted list` also includes the runners of
runner groups inherited from the enterprise (`inherited: true`), which only needs
organization admin permission, so enterprise-shared runners are visible without
enterprise permission. Pass `--exclude-inherited` to skip them.

`hosted list` targets an organization by default, using `--owner` or the owner of
`--repo` or the current repository. Use `--enterprise [HOST/]ENTERPRISE` to list
the pools configured in an enterprise instead; it cannot be combined with
`--owner` or `--repo`. It lists configured hosted runner pools, not standard
hosted runner labels such as `ubuntu-latest`.

`available` always targets a repository, and every `group` subcommand always
targets an organization.

`billing usage` and `billing summary` target an organization by default (`--owner`,
or the owner of `--repo` or of the current repository), or a user with `--user` or an
enterprise with `--enterprise [HOST/]ENTERPRISE`. `--enterprise` cannot be combined
with `--owner`, `--user` or `--repo`, and `--user` cannot be combined with `--repo`.
The billing API has no repository endpoint, so `--repo` reports the organization and
keeps the lines of that repository.

Every `group` subcommand that takes a `<group>` argument accepts either the
runner group name or its ID, and `group runner add` / `group runner remove`
accept the runner name or its ID the same way.

`available`, `list` and `group runner list` share the same `--status` filter.
The runner APIs only report `online` and `offline`, so `active` and `idle` are
derived from the `BUSY` field: `active` is an online runner running a job and
`idle` is an online runner waiting for one.

`cordon` and `uncordon` additionally select *which* runners to act on. Exactly
one selection flag is required:

- `--id ID` — a single runner by numeric ID.
- `--name NAME` — a single runner by name.
- `--label LABEL` — every runner carrying that label.
- `--all` (`uncordon` only) — every currently cordoned runner.

## Commands

Use `--format markdown` (or `--format md`) on commands that list it to write
GitHub-flavored Markdown tables to stdout. With `--name-only`, Markdown output
is a bulleted list. `--jq` and `--template` require `--format json`.

```bash
gh runner-kit metrics report --section summary --section queue \
  --format markdown > runner-report.md
```

### available

Lists every self-hosted runner a repository can schedule jobs on: the runners
registered to the repository itself plus the organization runners belonging to
each runner group visible to the repository (`all`, `private` for private
repositories, or `selected` when the repository is on the group's list).

```bash
gh runner-kit available [--repo [HOST/]OWNER/REPO] [--status online|offline|active|idle] \
  [--name-only] [--fields FIELD,...] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

| Option | Default | Description |
| --- | --- | --- |
| `--fields` | `ID,NAME,OS,STATUS,BUSY,CORDONED,LABELS` | Table columns to display |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name-only` | `false` | Print only the runner names |
| `-R`, `--repo` | current repository | Select a repository |
| `--status` | all statuses | Keep only the runners in this status: `online`, `offline`, `active` or `idle` |
| `-t`, `--template` | - | Format JSON output using a Go template |

Reading the organization runner groups requires organization owner permission.
Runner groups are an organization feature, so only the repository-level runners
are listed for a user-owned repository.
Use `list --type repo` instead when only repository-level runners are needed.

### billing summary

Shows the billing usage summary: the gross, discount and net quantity and amount of
each product and SKU used in the period. The API is in public preview. Reading
organization usage requires organization owner or billing manager access; enterprise
usage requires enterprise owner or billing manager access. Amounts are in USD and are
not an invoice.

```bash
gh runner-kit billing summary [--repo [HOST/]OWNER/REPO | --owner OWNER | --user USER | --enterprise [HOST/]ENTERPRISE] \
  [--year YYYY] [--month M] [--day D] [--cost-center ID] [--product PRODUCT] [--sku SKU] \
  [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

All options are optional. Table output is used by default; JSON output is the full API
summary. Only the last 24 months are available.

| Option | Default | Description |
| --- | --- | --- |
| `--cost-center` | - | Summarize a single cost center by ID (enterprise only) |
| `--day` | whole month | Summarize a single day, 1-31 |
| `--enterprise` | - | Select an enterprise using `[HOST/]ENTERPRISE`; exclusive with `--owner`, `--user` and `--repo` |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--month` | whole year | Summarize a single month, 1-12 |
| `--owner` | current repository owner | Select an organization by owner name; exclusive with `--user` |
| `--product` | `actions` | Summarize only this billing product; empty summarizes every product |
| `-R`, `--repo` | current repository | Select a repository; only that repository is summarized |
| `--sku` | every SKU | Summarize only this SKU, such as `actions_linux` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--user` | - | Select a user account by name; exclusive with `--repo` |
| `--year` | current year | Summarize a single year, with four digits |

### billing usage

Lists the lines of the billing usage report: the date, product, SKU, quantity, unit,
price and gross, discount and net amounts of what was used. Only the lines of `--product`
are shown (default `actions`). The enhanced billing platform is required. Reading
organization usage requires organization owner or billing manager access; enterprise
usage requires enterprise owner or billing manager access. Amounts are in USD and are
not an invoice.

```bash
gh runner-kit billing usage [--repo [HOST/]OWNER/REPO | --owner OWNER | --user USER | --enterprise [HOST/]ENTERPRISE] \
  [--year YYYY] [--month M] [--day D] [--hour H] [--cost-center ID] [--product PRODUCT] \
  [--group-by date|org|product|repo|sku] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

All options are optional. Table output is used by default; JSON output is the list of
lines, or of sums with `--group-by`. Only the last 24 months are available.

| Option | Default | Description |
| --- | --- | --- |
| `--cost-center` | - | Report a single cost center by ID (enterprise only) |
| `--day` | whole month | Report a single day, 1-31 |
| `--enterprise` | - | Select an enterprise using `[HOST/]ENTERPRISE`; exclusive with `--owner`, `--user` and `--repo` |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--group-by` | - | Sum the usage lines by `date`, `org`, `product`, `repo` or `sku` instead of listing them |
| `--hour` | whole day | Report a single hour, 0-23 (organization and user only) |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--month` | whole year | Report a single month, 1-12 |
| `--owner` | current repository owner | Select an organization by owner name; exclusive with `--user` |
| `--product` | `actions` | Report only this billing product; empty reports every product |
| `-R`, `--repo` | current repository | Select a repository; the lines of that repository are kept |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--user` | - | Select a user account by name; exclusive with `--repo` |
| `--year` | current year | Report a single year, with four digits |

### cordon

Marks self-hosted runners so no new jobs are scheduled on them, without deleting
the runner registration.

```bash
gh runner-kit cordon [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  (--id ID | --name NAME | --label LABEL) \
  [--strategy group|label] [--group NAME] \
  [--group-visibility selected|all|private] [--label-prefix PREFIX] [--dryrun]
```

| Option | Default | Description |
| --- | --- | --- |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--group` | `gh-runner-kit-cordoned` | Name of the isolated runner group used by the `group` strategy |
| `--group-visibility` | `selected` | Visibility of the isolated runner group when it is created |
| `--id` | - | Select the runner to cordon by ID |
| `--label` | - | Select every runner that has this label |
| `--label-prefix` | `cordoned-` | Prefix applied to custom labels by the `label` strategy |
| `--name` | - | Select the runner to cordon by name |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository |
| `--strategy` | `group` | Cordon strategy: `group` or `label` |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `org` or `repo` |

Strategies:

- `group` (default, **organization-level only**): moves the runner into an
  isolated runner group whose visibility is restricted, so no `runs-on:` in any
  repository can match it. The original runner group ID is recorded as a
  `cordoned-group-<id>` label so `uncordon` can restore it. When the original
  group cannot be determined, `cordoned-group-0` is recorded and `uncordon`
  returns the runner to the default group.
- `label`: renames the runner's custom labels with `--label-prefix` so
  `runs-on:` references using those custom labels no longer match. Built-in
  read-only labels (`self-hosted`, OS, architecture) are left untouched, so a
  workflow using only `runs-on: self-hosted` **can still match** the runner.
  Prefer the `group` strategy when full isolation is required.

Both strategies add a `cordoned` marker label, which is what `list` reports in
the `CORDONED` column and what `uncordon --all` selects on.

Runners that are already cordoned are skipped with a message on stderr.

### copilot extension install

Installs bundled Copilot CLI canvas extensions. With no name, installs every
bundled extension; pass `actions-metrics` to install the Actions metrics
dashboard. The default user scope installs under
`$COPILOT_HOME/extensions/` or `~/.copilot/extensions/` when `COPILOT_HOME` is
unset.

```bash
gh runner-kit copilot extension install [actions-metrics] [--dry-run] [--force] \
  [--prefix PATH] [--ref REF] [--scope user|repo]
```

| Option | Default | Description |
| --- | --- | --- |
| `--dry-run` | `false` | Resolve and show the installation without writing files |
| `--force` | `false` | Overwrite an existing unmanaged extension directory |
| `--prefix` | - | Installation directory, overriding `--scope` |
| `--ref` | `main` | Git ref to install, overriding the bundled source ref |
| `--scope` | `user` | Installation scope: `user` or `repo` |

Use `gh runner-kit copilot extension status`, `update`, and `uninstall` to inspect,
refresh, and remove installed extensions.

### group create

Creates a runner group in an organization. The group is created without any
repository access, so grant it afterwards from the organization settings unless
`--visibility all` is used.

```bash
gh runner-kit group create <name> [--repo [HOST/]OWNER/REPO | --owner OWNER] \
  [--visibility selected|all|private] [--allows-public-repositories] [--dryrun] \
  [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

| Option | Default | Description |
| --- | --- | --- |
| `--allows-public-repositories` | `false` | Let public repositories use the runner group |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--visibility` | `selected` | Which repositories can use the runner group: `selected`, `all` or `private` |

Managing runner groups requires organization owner permission.

### group delete

Deletes an organization runner group. The runners of the group are not deleted;
they are returned to the default runner group.

```bash
gh runner-kit group delete <group> [--repo [HOST/]OWNER/REPO | --owner OWNER] [--dryrun]
```

| Option | Default | Description |
| --- | --- | --- |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository |

Managing runner groups requires organization owner permission.

### group list

Lists the runner groups configured in an organization. The organization is taken
from `--owner`, or from the owner of `--repo` or of the current repository.

```bash
gh runner-kit group list [--repo [HOST/]OWNER/REPO | --owner OWNER] \
  [--name-only] [--fields FIELD,...] \
  [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

| Option | Default | Description |
| --- | --- | --- |
| `--fields` | `ID,NAME,VISIBILITY,DEFAULT,INHERITED` | Table columns to display |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name-only` | `false` | Print only the runner group names |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository |
| `-t`, `--template` | - | Format JSON output using a Go template |

Available `--fields` values are `DEFAULT`, `ID`, `INHERITED`, `NAME`,
`PUBLIC_REPOSITORIES`, `RESTRICTED_TO_WORKFLOWS` and `VISIBILITY`; the given
order is the column order.

Reading runner groups requires organization owner permission.

### group repos

Lists the repositories that have access to an organization runner group. Only
runner groups whose visibility is `selected` have a repository access list.

```bash
gh runner-kit group repos <group> [--repo [HOST/]OWNER/REPO | --owner OWNER] \
  [--name-only] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

| Option | Default | Description |
| --- | --- | --- |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name-only` | `false` | Print only the repository names |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository |
| `-t`, `--template` | - | Format JSON output using a Go template |

### group runner add

Moves an organization self-hosted runner into a runner group. A runner belongs to
exactly one group, so it is removed from its current group.

```bash
gh runner-kit group runner add <group> <runner> \
  [--repo [HOST/]OWNER/REPO | --owner OWNER] [--dryrun]
```

| Option | Default | Description |
| --- | --- | --- |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository |

Managing runner groups requires organization owner permission.

### group runner list

Lists the self-hosted runners belonging to an organization runner group. The
group is a required positional argument, given as a group name or a group ID.

```bash
gh runner-kit group runner list <group> [--repo [HOST/]OWNER/REPO | --owner OWNER] \
  [--status online|offline|active|idle] [--name-only] [--fields FIELD,...] \
  [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

| Option | Default | Description |
| --- | --- | --- |
| `--fields` | `ID,NAME,OS,STATUS,BUSY,CORDONED,LABELS` | Table columns to display |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name-only` | `false` | Print only the runner names |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository |
| `--status` | all statuses | Keep only the runners in this status: `online`, `offline`, `active` or `idle` |
| `-t`, `--template` | - | Format JSON output using a Go template |

Reading runner groups requires organization owner permission.

### group runner remove

Removes an organization self-hosted runner from a runner group, returning it to
the default runner group.

```bash
gh runner-kit group runner remove <group> <runner> \
  [--repo [HOST/]OWNER/REPO | --owner OWNER] [--dryrun]
```

| Option | Default | Description |
| --- | --- | --- |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository |

Managing runner groups requires organization owner permission.

### group update

Updates the settings of an organization runner group. Only the settings given on
the command line are changed, and at least one of `--name`, `--visibility` and
`--allows-public-repositories` is required.

```bash
gh runner-kit group update <group> [--repo [HOST/]OWNER/REPO | --owner OWNER] \
  (--name NAME | --visibility selected|all|private | --allows-public-repositories) \
  [--dryrun] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

| Option | Default | Description |
| --- | --- | --- |
| `--allows-public-repositories` | unchanged | Let public repositories use the runner group |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name` | unchanged | Rename the runner group |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--visibility` | unchanged | Which repositories can use the runner group: `selected`, `all` or `private` |

Managing runner groups requires organization owner permission.

### group view

Shows the settings of an organization runner group as a field/value table.

```bash
gh runner-kit group view <group> [--repo [HOST/]OWNER/REPO | --owner OWNER] \
  [--fields FIELD,...] [--format json|markdown|md] \
  [--jq EXPRESSION] [--template TEMPLATE]
```

| Option | Default | Description |
| --- | --- | --- |
| `--fields` | all fields | Fields to display |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository |
| `-t`, `--template` | - | Format JSON output using a Go template |

Available `--fields` values are the same as for `group list`.

### hosted list

Lists the GitHub-hosted runner pools configured in an organization or enterprise,
including larger runners. Reading organization hosted runners requires
organization administration read permission. Enterprise listing requires the
`manage_runners:enterprise` scope for classic personal access tokens. This does
not list standard hosted runner labels such as `ubuntu-latest`.

```bash
gh runner-kit hosted list [--repo [HOST/]OWNER/REPO] [--owner OWNER] \
  [--exclude-inherited] [--name-only] [--fields FIELD,...] \
  [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
gh runner-kit hosted list --enterprise [HOST/]ENTERPRISE \
  [--name-only] [--fields FIELD,...] [--format json|markdown|md] \
  [--jq EXPRESSION] [--template TEMPLATE]
```

All options are optional. When `--enterprise` is used, its enterprise slug is
required and its host prefix is optional. It cannot be combined with `--owner` or
`--repo`. Table output is used by default. JSON output includes the full API
runner objects, regardless of `--fields`.

| Option | Default | Description |
| --- | --- | --- |
| `--enterprise` | - | Select an enterprise using `[HOST/]ENTERPRISE`; exclusive with `--owner` and `--repo` |
| `--exclude-inherited` | `false` | Do not list the pools of runner groups inherited from the enterprise; exclusive with `--enterprise` |
| `--fields` | `ID,NAME,PLATFORM,STATUS,GROUP,MAXIMUM_RUNNERS,PUBLIC_IP_ENABLED` | Table columns: `GROUP`, `ID`, `MAXIMUM_RUNNERS`, `NAME`, `PLATFORM`, `PUBLIC_IP_ENABLED`, `STATUS` |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name-only` | `false` | Print only the runner names |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository; its owner is the target organization |
| `-t`, `--template` | - | Format JSON output using a Go template |

### job timeline

Shows when every job and step of one workflow run attempt ran, on a time axis
starting at the attempt start or an earlier queued job, like Kesin11/actions-timeline.
In JSON, `RunStartedAt` is the attempt start; `StartedAt` is the axis origin.

```bash
gh runner-kit job timeline <RUN> [--repo [HOST/]OWNER/REPO] [--attempt N] \
  [--job PATTERN]... [--show-waiting=false] [--no-cache] [--refresh] [--input FILE] \
  [--format json|mermaid|table|markdown|md]
```

| Option | Default | Description |
| --- | --- | --- |
| `--attempt` | latest attempt | Show this attempt instead of the latest one. Must agree with the attempt in a `<RUN>` URL |
| `--format` | `table` | `json`, `mermaid`, `table`, `markdown` or `md` |
| `--input` | none | Read a metrics snapshot without API calls; `-` reads stdin; incompatible with `--no-cache` and `--refresh` |
| `--job` | all jobs | Keep only the jobs whose name matches this pattern, repeatable and accepting a `*` wildcard |
| `--no-cache` | `false` | Do not read or write the cached jobs of the run |
| `--refresh` | `false` | Ignore the cached jobs of the run and fetch them again |
| `-R`, `--repo` | repository of `<RUN>`, or the current repository | Select a repository. Must agree with the repository in a `<RUN>` URL |
| `--show-waiting` | `true` | Show how long every job waited for a runner |

`<RUN>` is required: a run ID, or the URL of a run
(`.../actions/runs/RUN_ID`), an attempt (`.../attempts/N`) or a job
(`.../job/JOB_ID`, which keeps only that job and shows the attempt it belongs to
unless `--attempt` is given). A bare run ID takes the
repository from `--repo` or the current directory.

With `--input`, a bare ID uses the snapshot repository. Organization snapshots
require an unambiguous run or an explicit repository. Earlier attempts must
have been retained by `metrics collect --all-attempts`; missing runs or attempts
are errors, not a reason to fetch live data.

Table columns: `JOB`, `STEP`, `CONCLUSION`, `OFFSET`, `WAIT` (hidden by
`--show-waiting=false`), `DURATION`, `RUNNER`. Each job line is followed by its
steps, and `OFFSET` is measured from the start of the attempt.

`--format mermaid` writes a Mermaid Gantt chart with one section per job: an
`active` bar for the runner wait, then one bar per step, `crit` when it failed
and `done` when it was skipped or cancelled. Times are relative (`00:00:00` is
the attempt start), so the chart does not depend on the time zone. It renders
directly in Markdown, for example in a job summary:

```bash
gh runner-kit job timeline "$RUN_URL" --format mermaid >> "$GITHUB_STEP_SUMMARY"
```

`--format json` writes the whole timeline, durations in nanoseconds and the run
and job IDs quoted. Jobs of a completed attempt are cached like the `metrics`
job lists, and the command warns when no job matched, which is also what an
old attempt whose jobs GitHub no longer returns looks like.

### list

Lists self-hosted runners including their cordon status.
Organization-level runners are listed by default.

```bash
gh runner-kit list [--repo [HOST/]OWNER/REPO | --owner OWNER] \
  [--type org|repo] [--exclude-inherited] [--status online|offline|active|idle] \
  [--name-only] [--fields FIELD,...] \
  [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
gh runner-kit list --enterprise [HOST/]ENTERPRISE \
  [--status online|offline|active|idle] [--name-only] [--fields FIELD,...] \
  [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

The enterprise slug is required when `--enterprise` is used; the host prefix is
optional. All other options are optional. Enterprise listing requires enterprise
runner management permission and cannot be combined with `--owner`, `--repo` or
`--type`.

| Option | Default | Description |
| --- | --- | --- |
| `--enterprise` | - | Select an enterprise using `[HOST/]ENTERPRISE`; exclusive with `--owner`, `--repo` and `--type` |
| `--exclude-inherited` | `false` | Do not list the runners of runner groups inherited from the enterprise; exclusive with `--enterprise` |
| `--fields` | `ID,NAME,OS,STATUS,BUSY,CORDONED,LABELS` | Table columns to display |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name-only` | `false` | Print only the runner names |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository |
| `--status` | all statuses | Keep only the runners in this status: `online`, `offline`, `active` or `idle` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `org` or `repo` |

Table columns: `ID`, `NAME`, `OS`, `STATUS`, `BUSY`, `CORDONED`, `LABELS`.
Available `--fields` values are `BUSY`, `CORDONED`, `ID`, `LABELS`, `NAME`, `OS`
and `STATUS`; the given order is the column order.

`--jq` and `--template` require `--format json`.

`--type repo` requires a repository, so pass `--repo` or run inside one.

The runner list APIs do not report the runner group of each runner, so use
`group runner list` to list the runners of a runner group.

### metrics

Reports how the self-hosted runner fleet was used over a time window. All
subcommands share the same collection options and the same definitions.

Shared options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | - | Drop the repositories matching this pattern. Repeatable, accepts `*` wildcards, and matches `[HOST/]OWNER/REPO` or `OWNER/REPO` |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--include-repo` | - | Keep only the repositories matching this pattern. Repeatable, accepts `*` wildcards, and matches `[HOST/]OWNER/REPO` or `OWNER/REPO` |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `org` or `repo` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

Definitions to be aware of when reading the numbers:

- **Period.** Optional `--until TIME` is an exclusive end (default now).
  Combine it with `--since TIME` for `[since, until)` or `--days N` for N days
  ending there. Dates without timezones use UTC. Run selection uses creation
  time. Invalid/reversed bounds and future ends fail before collection.
  `--until` cannot be combined with `--input`.
- **Scope.** `--type` selects where the runner inventory is read from, but the
  workflow runs always come from a repository because the API has no
  organization-wide run listing. Use `--all-repos` to walk every repository of
  the organization, which issues many API requests. `--max-runs` is a budget
  **per repository**, so an organization-wide collection may retrieve up to
  `repositories x --max-runs` runs.
- **Wait time.** Measured from job creation to job start, so it also covers the
  time spent waiting on `needs` dependencies and concurrency groups. It is an
  upper bound on the pure runner queue time.
- **Busy time.** The job's start-to-completion span, clipped to the aggregation
  window.
- **Utilization.** Busy time divided by the window length; `metrics summary`
  additionally multiplies the window by the number of registered runners. The
  API keeps no history of when a runner was online, so the denominator is
  wall-clock time and not runner uptime.
- **Failure rate.** Failed and timed out jobs divided by the jobs that produced
  a pass or fail outcome. Cancelled jobs are excluded from both sides; skipped
  jobs are excluded entirely.
- **Skipped jobs.** A skipped job never occupied a runner, so it is excluded
  from every aggregate report, as is the label-less entry the jobs API returns
  for a skipped reusable workflow call. `metrics jobs` lists both, and
  `metrics steps` counts skipped steps in `SKIPPED`.
- **Hosted jobs.** Jobs identified as running on GitHub-hosted runners are
  excluded from every fleet metric and only counted in `HOSTED JOBS`; the
  `metrics workflow` report is the exception and includes them by default so a
  workflow can be judged as a whole. A job is treated
  as hosted when its runner group is `GitHub Actions` or its labels are a
  standard `ubuntu-*` / `windows-*` / `macos-*` image and it did not run on a
  registered self-hosted runner.
- **Runner status.** `STATUS`, `CORDONED`, `ONLINE` and `BUSY` describe the
  fleet right now, not during the window.

Job lists of completed runs are cached under the user cache directory
(`~/Library/Caches/gh-runner-kit/metrics/` on macOS,
`~/.cache/gh-runner-kit/metrics/` on Linux) with `0700`/`0600` permissions, keyed
by host, owner, repository, run ID and attempt. `metrics cost` caches the billable usage
of a run the same way. `metrics collect --all-attempts` also caches completed
historical attempt metadata independently of jobs, so metadata survives a later
job-request failure. Use `--refresh` to rewrite the entries and `--no-cache`
to bypass the cache entirely.

Run listings also cache fully covered UTC days ending at least 24 hours ago,
for at most one hour. The latest 24 hours and partial boundary days are always
searched afresh; adjacent misses are combined, so a quiet cold cache does not
multiply requests by the day count. Saturated searches split at UTC midnight
where possible and save fully covered days immediately, before older searches
finish. Later errors or cancellation preserve these checkpoints for retries
within their TTL; incomplete days and capped prefixes never become full-day
entries. Freshness uses the earliest request contributing to each day, excluding
discarded saturated probes; ancestor completion does not rewrite it. Entries
are scoped by host, repository, credentials, branch, event and
workflow, use the same private permissions and survive extension restarts.
Expired listing files are pruned when collecting. Historical reruns, status
changes and deletions can take up to one hour to appear. `--refresh` bypasses
and replaces eligible listings; `--no-cache` disables all metrics caches.
The initial collection and an expired cache still require historical discovery.

The table output always ends with a footer stating the window and the number of
runs, and warns when `--max-runs` truncated the data, naming how many
repositories it cut short. `metrics export` publishes the per-repository
coverage (`Repos[].Runs` and `Repos[].Truncated`), so a comparison between
repositories can tell a quiet one from one the limit cut short. Repositories the
token cannot read are reported as warnings on stderr and skipped instead of
failing the command.

### metrics capacity

Sizes every `runs-on` label set against a target queue time, without issuing any
extra API request.

```bash
gh runner-kit metrics capacity [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--target-wait DURATION] [--target-utilization RATIO] [--days N | --since TIME] [--until TIME] [--all-repos] [--format json|markdown|md]
```

| Option | Default | Description |
| --- | --- | --- |
| `--target-utilization` | `0.7` | Highest share of the time a runner may be busy, greater than 0 and at most 1 |
| `--target-wait` | `1m0s` | Mean queue time the recommended pool aims for, such as `60s` |

Table columns: `LABELS`, `JOBS`, `JOBS/H`, `AVG DUR`, `LOAD`, `RUNNERS`,
`RECOMMENDED`, `DELTA`, `EST WAIT`, `WAIT P95`.

`LOAD` is the offered load in Erlangs: the total duration of the set's jobs
divided by the window length, equivalently its arrival rate multiplied by its
mean duration. `RECOMMENDED` is the smallest pool that keeps both the modelled mean
queue time at or below `--target-wait` and the utilization at or below
`--target-utilization`; `DELTA` is `RECOMMENDED - RUNNERS`, and rows with the
largest shortfall come first.

The model is an M/M/c queue (Erlang C). It assumes jobs arrive independently and
that any runner of the pool can serve any of its jobs. Scheduled bursts and
fan-out inside a single workflow break the first assumption, so compare
`EST WAIT` against the measured `WAIT P95` before acting on `DELTA`.

### metrics collect

Collects the runner inventory, the workflow runs and their jobs once, and writes
the result to a snapshot file that every other `metrics` command can read back
with `--input` instead of issuing its own API requests. This is the fix for
running several `metrics` reports over the same window without hitting rate
limits; see `metrics report` for printing several of them from a single
collection in one command.

```bash
gh runner-kit metrics collect [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--all-attempts] [--pricing] [--usage] [--days N | --since TIME] [--until TIME] [--all-repos] [--progress] [--output PATH]
```

| Option | Default | Description |
| --- | --- | --- |
| `--all-attempts` | `false` | Retain historical attempt metadata and jobs, deduplicating carried-over execution IDs |
| `--output` | `-` | Write the snapshot to this file instead of stdout, gzip-compressed when the name ends in `.gz` |
| `--pricing` | `false` | Collect visibility and hosted machine inventory without per-run billable requests |
| `--progress` | `false` | Stream stage-local progress NDJSON to stderr, alongside diagnostics; snapshot stdout is unchanged |
| `--usage` | `false` | Also collect billable usage, repository visibility and hosted machine inventory for `metrics cost --input` |

`collect` does not accept `--input`, `--format`, `--jq` or `--template`: it is the
command that produces the input the other commands consume. `--usage` costs one
extra usage request per run plus visibility and hosted-inventory requests, the same way `metrics cost` does, so leave it off
unless the snapshot needs to serve `metrics cost` too.

Historical lists that are unavailable or empty produce warnings. Run budgets
count runs, not attempts. Saturated run searches are recursively split into
nonoverlapping time windows to overcome GitHub's 1,000-result search cap.
`--max-runs 0` removes the application budget; a saturated single second is an
explicit incomplete-coverage error.

Progress records have `type: "runner-kit.metrics.progress"` and `version: 1`.
They identify the stage and repository; jobs, historical attempts and usage
include processed/total and cached/fetched/skipped listing counts. These are not
API request counts or a cumulative overall percentage. A historical attempt counts
as cached only when both metadata and jobs are reused. The CLI exits if its
rate-limit retry budget is exhausted; automatic resume after reset is provided
by the dashboard, not by a background CLI process. The `complete` stage precedes
snapshot writing, so successful command exit is still required.

Interrupted API reads (`EOF` or `unexpected EOF`) are retried with exponential
backoff, for at most five total attempts. A paginated job listing is restarted
in full; incomplete results are never cached. Cancellation interrupts the wait,
and exhausted retries remain errors rather than silently dropping jobs.

Run discovery optionally includes `runSearch`: `created` is the current search
period, `searches` its ordinal, and `discovered` the unique run IDs seen so far
within that repository, deduplicated across split searches. Events arrive before
and after each search, not every API page. These counts are not the final
selected total and do not have a known denominator. Optional `cachedWindows`
counts complete UTC days reused, not API searches or job-cache hits. A fully
cached historical window can have zero searches. Recent runs and partial
boundary days are still read from GitHub before job caches are consulted.

Run discovery fetches the first page, then reads the remaining advertised pages
in parallel with the existing `--concurrency` limit (default 6; 1 is sequential).
It does not speculate beyond advertised pages or the run budget, preserves page
order, and falls back to sequential traversal when the server omits a last-page
link. Historical metadata can be up to one hour old; `--refresh` bypasses it.

### metrics concurrency

Reconstructs how many jobs occupied a runner at the same time, one fixed-width
time bucket at a time.

```bash
gh runner-kit metrics concurrency [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--bucket DURATION] [--time-zone IANA_ZONE] [--label LABEL]... [--days N | --since TIME] [--until TIME] [--all-repos] [--format json|markdown|md]
```

| Option | Default | Description |
| --- | --- | --- |
| `--bucket` | `1h` | Width of one time bucket, such as `15m` or `1h` |
| `--label` | all labels | Keep only the jobs requesting this label. Repeatable |
| `--time-zone` | empty (window start) | Align buckets to midnight in this IANA zone; requires `--bucket` at most `24h` |

Table columns: `START`, `END`, `JOBS`, `PEAK`, `RUNNERS`, `BUSY`, `UTIL`.

Rows are in chronological order. `PEAK` is the highest number of jobs running at
the same instant inside the bucket, so comparing it against `RUNNERS` shows when
the fleet ran out of capacity. The last bucket is cut off at the end of the
window, and `UTIL` is the busy time divided by the bucket length times
`RUNNERS`, so it stays comparable.

`--label` narrows both sides: only the jobs whose `runs-on` set carries every
given label are counted, and only the runners that can serve that set.

Optional `--time-zone` defaults to empty, preserving window-start anchoring.
Set `Asia/Tokyo`, `UTC` or another IANA zone to start the grid at local midnight.
Subdaily buckets advance by elapsed duration, resetting each calendar day and
clamping the final subdivision to the next midnight. `--bucket 24h` means a
calendar day, including 23-hour and 25-hour daylight-saving days; larger widths
are rejected when a zone is set. The collection window is never expanded:
first and last buckets are clipped, and utilization uses their actual durations.
This option works with snapshots (`--input`) too.

### metrics cost

Estimates hosted execution costs by billing SKU and machine specification,
including standard, Larger, arm64 and GPU runners.

Per-job durations are rounded up to whole minutes when the usage API provides
them. If only an aggregate duration is available, the command uses it and warns
that the estimate may be low.

Skipped jobs and cancellations without runner allocation or a started,
non-skipped step are excluded from counts, minutes and unknown-price coverage.
Started cancellations remain included, and positive per-job usage also proves
execution. Job timestamps alone do not establish that a runner was occupied.

```bash
gh runner-kit metrics cost [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--rate KEY=PRICE]... [--days N | --since TIME] [--until TIME] [--all-repos] [--max-runs N] [--format json|markdown|md]
```

| Option | Default | Description |
| --- | --- | --- |
| `--rate` | automatic SKU pricing | Override a per-minute USD price as `SKU=PRICE` or `OS=PRICE`. Optional and repeatable |

Table columns: `OS`, `RUNNER CLASS`, `CPU`, `RAM/GB`, `RUNS`, `JOBS`, `BILLABLE`,
`RATE/MIN`, `EST COST`, plus a total or known-subtotal line.

Standard workflow labels and current hosted pools select the bundled
[USD prices](https://docs.github.com/en/billing/reference/actions-runner-pricing).
Standard runners are free in public repositories; Larger runners are billed
even there. Self-hosted infrastructure costs are excluded. `--rate
linux_8_core=0.022` overrides one SKU; `--rate ubuntu=0.006` deliberately
overrides all Linux machine classes.

Missing permissions, visibility or hardware leave `Rate` and `Cost` null,
with `KnownCost`, `UnpricedJobs`, `Source`, `Reason` and `PriceVersion` in JSON.
Never treat null as zero or infer standard pricing from an arbitrary OS label.
Pool labels match configured runner names; job runner IDs identify ephemeral
instances, not pool definitions. Current pool specifications and repository
visibility cannot prove historical hardware or visibility. Included minutes,
discounts, storage and historical price changes are excluded.

Collection reads jobs and usage per run plus repository visibility and hosted
pool definitions, including enterprise pools inherited through organization
runner groups. Reading pools and groups requires organization administration
or runner/runner-group read permissions, not enterprise-wide management access.
Completed data is cached; keep
`--max-runs` in mind. `--input` never re-fetches inventory; old snapshots
without it may leave custom machine prices unknown; recollect to include
inherited definitions. `metrics collect --usage`
captures jobs, usage, visibility and hosted pools for offline cost reports.

### metrics export

Publishes the fleet overview, the queue time of every `runs-on` label set and the
demand for every label in a form a monitoring system can ingest.

```bash
gh runner-kit metrics export [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--summary] [--days N | --since TIME] [--until TIME] [--all-repos] [--format prometheus|json]
```

| Option | Default | Description |
| --- | --- | --- |
| `--format` | `prometheus` | Output format: `prometheus` or `json` |
| `--summary` | `false` | Also append a Markdown report to `$GITHUB_STEP_SUMMARY` |

The Prometheus exposition names every series `gh_runner_kit_*`, expresses
durations in seconds and ratios in the `0..1` range. Fleet-wide gauges carry no
labels; per label set gauges carry `labels="..."`, per label gauges carry
`label="..."` and `status="..."`, and per repository gauges carry
`repository="owner/name"`. `--jq` and `--template` require `--format json`.

The report carries the per-repository coverage of the collection, as
`Repos[].Runs` and `Repos[].Truncated` in JSON and as `repository_runs` and
`repository_truncated` in Prometheus. Under `--all-repos` this is what tells a
quiet repository apart from one whose collection `--max-runs` cut short.

`--summary` fails when `$GITHUB_STEP_SUMMARY` is not set, which is the case
outside GitHub Actions.

### metrics jobs

Lists every job the metrics were aggregated from, one row each, so a downstream
tool can group them on an axis the aggregated reports do not offer, such as the
busy timeline of a single runner.

```bash
gh runner-kit metrics jobs [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--label LABEL]... [--runner PATTERN]... [--exclude-runner PATTERN]... \
  [--kind all|self-hosted|github-hosted] \
  [--limit N] [--days N | --since TIME] [--until TIME] [--all-repos] [--format json|ndjson|table|markdown|md]
```

| Option | Default | Description |
| --- | --- | --- |
| `--exclude-runner` | - | Drop the jobs that ran on this runner name, repeatable, combined with OR, accepting a `*` wildcard and winning over `--runner` |
| `--format` | `json` | `json`, `ndjson`, `table`, `markdown` or `md` |
| `--kind` | `all` | Keep only the jobs of this runner kind |
| `--label` | all label sets | Keep only the jobs requesting this label, repeatable and combined with AND |
| `--limit` | `0` | Stop after this many rows, counted after the filters |
| `--runner` | all runners | Keep only the jobs that ran on this runner name, repeatable, combined with OR and accepting a `*` wildcard |

Table columns: `REPO`, `WORKFLOW`, `JOB`, `RUNNER`, `LABELS`, `STATUS`,
`QUEUED`, `WAIT`, `DURATION`.

The rows come from the same collection and the same local job cache the other
`metrics` subcommands use, so this issues **no extra API request** when it
follows one of them over the same window. Timestamps are exported as RFC3339 or
`null`, and `Wait` and `Duration` as nanoseconds. Unlike the aggregated reports
the listing keeps the jobs that were skipped and the jobs that never started, so
it shows every job the workflow-run jobs endpoint returned.
`--kind self-hosted` also keeps the jobs whose runner could not be identified.

JSON and NDJSON expose `ExecutionStarted`, based on runner allocation, a
started non-skipped step or positive per-job usage. Cancelled jobs may have
timestamps without execution. `RunStartedAt` is the job's attempt start, or
null when unavailable.

`--format ndjson` writes one JSON object per line, which is what a large listing
should use. `--jq` and `--template` require an explicit `--format json`.
With `--format json` or `ndjson`, the collection warnings and the number of
repositories that reached `--max-runs` (`truncated_repos=N`) go to stderr.
Use `--exclude-runner` to drop a noisy runner from the listing, for example
`--runner 'i-0*' --exclude-runner 'i-0deadbeef*'`.

Hosted instance IDs are dropped from `RunnerName` only when the suffix matches
`RunnerID`: `GitHub Actions 123` becomes `GitHub Actions`, and
`ubuntu-latest-large-123` becomes `ubuntu-latest-large`. Listings, aggregation
and `--runner` / `--exclude-runner` filters use these stable names. `RunnerID`
remains available in job rows, step rows and run timelines. Self-hosted and
unidentified runner names are left untouched.

### metrics label

Matches the labels the jobs requested against the labels the registered runners
carry, one single label at a time. Use `metrics queue` instead when the whole
`runs-on` set matters.

```bash
gh runner-kit metrics label [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--include-unused] [--days N | --since TIME] [--until TIME] [--all-repos] [--max-runs N] [--format json|markdown|md]
```

| Option | Default | Description |
| --- | --- | --- |
| `--include-unused` | `false` | List the labels no job requested in the window |

Table columns: `LABEL`, `STATUS`, `JOBS`, `RUNNERS`, `WAIT P50`, `WAIT P95`,
`LAST JOB`.

`STATUS` is `orphan` when jobs asked for the label but no registered runner
carries it, `unused` when a runner carries the label but nothing requested it,
and `ok` otherwise. Orphan rows are listed first. Unused rows are hidden unless
`--include-unused` is given, because a large fleet carries many labels that see
no traffic in a short window. `RUNNERS` reflects the current inventory, because
the API keeps no history of runner labels.

### metrics queue

Groups the jobs by the `runs-on` label set they requested and reports how long
each set waited for a runner.

```bash
gh runner-kit metrics queue [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--days N | --since TIME] [--until TIME] [--all-repos] [--max-runs N] [--format json|markdown|md]
```

Table columns: `LABELS`, `KIND`, `JOBS`, `WAIT P50`, `WAIT P95`, `WAIT MAX`,
`RUNNERS`, `PEAK`, `SATURATION`.

`RUNNERS` counts the registered runners carrying every label of the set, `PEAK`
is the highest number of jobs of that set running at the same time, and
`SATURATION` is `PEAK / RUNNERS`. Saturation above `1.00` with a high `WAIT P95`
means the label set needs more runners; a low saturation with a high wait points
at the workflow definitions instead.

### metrics report

Collects the fleet once and prints several of the other `metrics` reports from
it, which is cheaper than running each of them on its own when API rate limits
are a concern.

```bash
gh runner-kit metrics report [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--section SECTION]... [--bucket DURATION] [--time-zone IANA_ZONE] \
  [--days N | --since TIME] [--until TIME] [--all-repos] [--format json|markdown|md]
```

| Option | Default | Description |
| --- | --- | --- |
| `--bucket` | `1h` | Width of each concurrency bucket, such as `15m`; at most `24h` with `--time-zone` |
| `--section` | every section except `cost` | Print only this section: `capacity`, `concurrency`, `cost`, `label`, `queue`, `repository`, `runner`, `summary` or `workflow`. Repeatable |
| `--time-zone` | empty (window start) | Align only concurrency buckets to local midnight in this IANA zone |

Pass `--section` one or more times to pick which reports to print; `cost` is
opt-in because it needs one extra billable-usage request per run the other
sections never need. `--group-by`, `--bucket`, `--time-zone`, `--label`,
`--self-hosted-only`, `--include-unused`, `--target-wait`, `--target-utilization`
and `--rate`
configure their matching section the same way its own `metrics` command does;
`--label` only narrows the `concurrency` section. Terminal output uses
`== SECTION ==` headings and Markdown uses `## SECTION` headings; both
include the shared footer. JSON output is a single object keyed by lowercase
section name, so `payload.summary`,
`payload.runner`, `payload.queue` etc. use the exact same field names as the
equivalent standalone command's JSON output.

For local-day reports, use `--bucket 24h --time-zone Asia/Tokyo`. As with
`metrics concurrency`, calendar-day DST handling and clipping apply; collection
boundaries and other report sections remain unchanged.

### metrics repository

Aggregates the collected workflow activity by repository.

```bash
gh runner-kit metrics repository [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--days N | --since TIME] [--until TIME] [--all-repos] [--branch BRANCH] [--event EVENT] \
  [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] \
  [--format json|markdown|md]
```

Table columns: `REPOSITORY`, `RUNS`, `JOBS`, `DECIDED`, `FAILED`, `FAIL`,
`RETRIED`, `RETRY`, `BUSY`, `LAST JOB`.

The row groups every workflow in a repository into one summary so an
organization-wide collection can show which repositories are quiet and which ones
were cut off by `--max-runs`. `FAIL` and `RETRY` are derived from the same raw
counts that back the per-workflow report, which keeps the aggregation consistent
across repository and workflow views.

### metrics runner

Breaks the fleet activity down per runner, per label set or per runner group.

```bash
gh runner-kit metrics runner [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--group-by name|label|group] [--days N | --since TIME] [--until TIME] [--all-repos] [--format json|markdown|md]
```

| Option | Default | Description |
| --- | --- | --- |
| `--group-by` | `name` | Aggregate the jobs by this key: `name`, `label` or `group` |

Table columns: `KEY`, `STATUS`, `CORDONED`, `JOBS`, `BUSY`, `UTIL`, `FAIL`,
`WAIT P50`, `DUR P50`, `DUR P95`, `LAST JOB`.

Grouping by name gives every registered runner a row, including the ones that
picked up no work, which is how idle and cordoned capacity becomes visible.
Ephemeral runners get a fresh name on every job, so group them by `label` or
`group` instead.

### metrics runs

Lists every workflow run returned by the collection, one row each.

```bash
gh runner-kit metrics runs [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--days N | --since TIME] [--until TIME] [--all-repos] [--no-cache] [--refresh] \
  [--format json|ndjson|table|markdown|md]
```

The listing uses the same run collection as the other metrics commands. It does not
fetch per-run jobs or usage. Historical listings use the same one-hour cache:
optional `--refresh` (default false) bypasses it, and optional `--no-cache`
(default false) disables it. It exposes `CREATED`
and `STARTED`, but does not treat `UPDATED` as an authoritative
completion time because GitHub may update it after the run finished. Output
defaults to `json`. Use `--format ndjson` for row-by-row consumption, or
`--format table` or `--format markdown` for a table with a coverage footer.
Under `--all-repos`, `--max-runs` applies independently to each repository.

### metrics snapshot

Inspect or filter an existing snapshot without API requests. Stdout carries
compact JSON metadata (version, collection time, scope, contents, inventory,
latest-job coverage, warnings and run/job counts), not raw run/job/usage payloads.
The dashboard uses this command to avoid Node.js's single-string size limit.

```bash
gh runner-kit metrics snapshot --input FILE [--since TIME] [--until TIME] [--output FILE]
```

`--input` is required; all other options are optional. Omitted boundaries retain
the collected period. Filtering uses run creation time in `[since, until)` within
that period and preserves every attempt, job and usage entry of selected runs,
even when a job executed outside the narrower window. Inventory and original
coverage warnings remain unchanged. IDs and durations keep exact integer values.

| Option | Default | Description |
| --- | --- | --- |
| `--input` | required | Snapshot file, or `-` for uncompressed JSON on stdin |
| `--output` | none | Also write the resulting full snapshot atomically; `.gz` compresses it |
| `--since` | snapshot start | Inclusive creation-time boundary as `YYYY-MM-DD` or RFC3339; timezone-less dates use UTC |
| `--until` | snapshot end | Exclusive creation-time boundary as `YYYY-MM-DD` or RFC3339; timezone-less dates use UTC |

`--output -` is rejected because stdout always carries metadata. No file is
written by default, and the input is unchanged unless explicitly named as output.

### metrics steps

Reports how long each step of every job takes across the collected runs, the
statistical counterpart of `job timeline`.

```bash
gh runner-kit metrics steps [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--job PATTERN]... [--step PATTERN]... [--merge-matrix] \
  [--label LABEL]... [--runner PATTERN]... [--exclude-runner PATTERN]... \
  [--kind all|self-hosted|github-hosted] [--limit N] \
  [--days N | --since TIME] [--until TIME] [--all-repos] [--format json|ndjson|table|markdown|md]
```

| Option | Default | Description |
| --- | --- | --- |
| `--exclude-runner` | - | Drop the jobs that ran on this runner name, repeatable, accepting a `*` wildcard and winning over `--runner` |
| `--format` | `table` | `json`, `ndjson`, `table`, `markdown` or `md` |
| `--job` | all jobs | Keep only the jobs whose name matches this pattern, repeatable and accepting a `*` wildcard |
| `--kind` | `all` | Keep only the jobs of this runner kind |
| `--label` | all label sets | Keep only the jobs requesting this label, repeatable and combined with AND |
| `--limit` | `0` | Stop after this many JSON rows or table lines. The table still aggregates every step |
| `--merge-matrix` | `false` | Fold the variants of a matrix job into one job in the table |
| `--runner` | all runners | Keep only the jobs that ran on this runner name, repeatable, combined with OR and accepting a `*` wildcard |
| `--step` | all steps | Keep only the steps whose name matches this pattern, repeatable and accepting a `*` wildcard |

Table columns: `REPO` (only when several repositories appear), `WORKFLOW`,
`JOB`, `STEP`, `RUNS`, `PRESENCE`, `SKIPPED`, `FAILURE`, `DUR P50`, `DUR P90`,
`DUR MAX`, `SHARE`, `OFFSET`.

**Unlike `metrics jobs`, the default output is the aggregated table.** One line
per step of every job, keyed by workflow file, job name and step, ordered by the
median `OFFSET` from the job start. A step name repeated inside one job gets a
`#N` suffix instead of being merged, and a workflow name shared by several files
is followed by the file. `PRESENCE` is the share of the selected jobs that
started the step (a `--step` filter does not shrink it), `FAILURE` the share of
the started steps that failed or timed out, and `SHARE` the median fraction of
the job duration the step took. Percentiles use the nearest-rank method.

`--format json` / `--format ndjson` write the steps **unaggregated**, one row
each with the identity of its job (`RunID`, `JobID` and `RunnerID` are quoted strings in
ndjson), so a downstream tool such as the `actions-metrics` canvas can build
its own statistics. Identify a step by `StepName` and `StepOccurrence` rather
than `StepKey`, which a step literally named `Upload #2` shares with the second
`Upload`. `--jq` and `--template` require an explicit `--format json`.
The collection warnings and the number of repositories that reached
`--max-runs` (`truncated_repos=N`) go to stderr with these formats.

`--merge-matrix` folds `test (ubuntu, 1.22)` and `test (macos, 1.22)` into
`test [x2]` in the terminal and Markdown tables, only when another job of the
same workflow shares the prefix.

The steps come from the same collection and job cache as the other `metrics`
subcommands, so this issues **no extra API request** after one of them over the
same window. Step timestamps are recorded to the second. Live collection covers
the latest attempt; `--input` includes historical executions retained by
`metrics collect --all-attempts`.

### metrics summary

Summarizes how the fleet behaved over the window.

```bash
gh runner-kit metrics summary [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--days N | --since TIME] [--until TIME] [--all-repos] [--max-runs N] [--format json|markdown|md]
```

Reported metrics: `RUNNERS`, `ONLINE`, `BUSY`, `CORDONED`, `RUNS`, `JOBS`,
`HOSTED JOBS`, `WAIT P50`, `WAIT P95`, `DURATION P50`, `DURATION P95`,
`BUSY TIME`, `UTILIZATION`, `FAILURE RATE`, `PEAK CONCURRENCY`.

### metrics workflow

Breaks the collected jobs down per workflow.

```bash
gh runner-kit metrics workflow [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  [--self-hosted-only] [--days N | --since TIME] [--until TIME] [--all-repos] [--format json|markdown|md]
```

| Option | Default | Description |
| --- | --- | --- |
| `--self-hosted-only` | `false` | Exclude the jobs that ran on GitHub-hosted runners |

Table columns: `REPOSITORY`, `WORKFLOW`, `PATH`, `RUNS`, `JOBS`, `DECIDED`,
`FAILED`, `FAIL`, `RETRIED`, `RETRY`, `WAIT P50`, `WAIT P95`, `DUR P50`, `DUR P95`,
`BUSY`, `LAST JOB`.

Workflows are grouped by their repository and workflow file, so equally named
workflows in different repositories (common under `--all-repos`) or different
files in the same repository land on separate rows; `REPOSITORY` and `PATH`
identify each row (a dash marks unavailable metadata). This is the only metrics
report that includes GitHub-hosted jobs by default, so that a workflow can be
judged as a whole; pass `--self-hosted-only` to narrow it down to the fleet.
The table exposes the raw counts behind the rates: `DECIDED` is the number of
jobs that produced a pass or fail verdict, `FAILED` is how many of those failed
or timed out, and `RETRIED` is how many runs were restarted at least once.
`FAIL` is `FAILED / DECIDED`, and `RETRY` is `RETRIED / RUNS`. The API only
discloses retry at the run level: a job list covers a run's last attempt only,
so a job retried inside one attempt is indistinguishable from a job that ran
once.

### run

Downloads the `actions/runner` agent (if not already present in `--dir`),
registers it with the target repository or organization, and runs it in the
foreground. Press `Ctrl+C` to stop the runner gracefully.

```bash
gh runner-kit run [--repo [HOST/]OWNER/REPO | --owner OWNER] \
  [--name NAME] [--labels LABELS] [--no-default-labels] \
  [--runner-group GROUP] [--dir DIR] [--work DIR] \
  [--version VERSION] [--replace] [--ephemeral] [--remove-on-exit]
```

| Option | Default | Description |
| --- | --- | --- |
| `--dir` | `.actions-runner` | Directory to install and run the runner agent in |
| `--ephemeral` | `false` | Register the runner as ephemeral (deregisters itself after one job) |
| `--labels` | runner name with `--no-default-labels` | Comma-separated list of custom labels to add to the runner |
| `--name` | hostname | Runner name |
| `--no-default-labels` | `false` | Register the runner without the default labels (`self-hosted`, OS and architecture) |
| `--owner` | current repository owner | Select an organization by owner name |
| `--remove-on-exit` | `false` | Delete the runner registration from GitHub after the agent stops |
| `--replace` | `false` | Replace any existing runner registration with the same name |
| `-R`, `--repo` | current repository | Select a repository |
| `--runner-group` | `Default` | Runner group to register the runner into (organization-level runners only) |
| `--version` | `latest` | `actions/runner` version to download |
| `--work` | `_work` | Working directory used by the runner agent |

Notes:

- A registration token is created automatically; no manual token handling is
  needed.
- With `--no-default-labels` the runner only carries the labels given by
  `--labels`, so make sure the workflow `runs-on` matches them. When `--labels`
  is omitted, the runner name is used as the label.
- `--runner-group` requires an organization target, so pass `--owner` and not
  `--repo`. The group must already exist; create it with `group create`.
- When `--dir` already contains a configured runner, configuration is skipped
  unless `--replace` is given, so `--runner-group` only takes effect while the
  runner is being registered.
- `--remove-on-exit` deletes the registration after the agent stops, including
  after `Ctrl+C`. The downloaded agent stays in `--dir`, so the next `run` only
  needs to register again. It is a no-op when the agent already deregistered
  itself, which is what an `--ephemeral` runner does after its job.
- The agent binary is selected from the current OS/architecture
  (`linux-x64`, `osx-arm64`, `win-x64`, etc.).

### uncordon

Reverses a previous cordon, restoring each runner's original runner group and/or
custom labels from the marker labels recorded by `cordon`.

```bash
gh runner-kit uncordon [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] \
  (--id ID | --name NAME | --label LABEL | --all) \
  [--label-prefix PREFIX] [--dryrun]
```

| Option | Default | Description |
| --- | --- | --- |
| `--all` | `false` | Select every currently cordoned runner |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--id` | - | Select the runner to uncordon by ID |
| `--label` | - | Select every runner that has this label |
| `--label-prefix` | `cordoned-` | Prefix that was applied to custom labels by the `label` strategy |
| `--name` | - | Select the runner to uncordon by name |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `org` or `repo` |

Use the same `--type` (and `--label-prefix`) as the matching `cordon` call,
otherwise the cordoned runners are not found or the prefixed labels cannot be
restored to their original names.

Runners that are not cordoned are skipped with a message on stderr.

## Global Options

| Option | Default | Description |
| --- | --- | --- |
| `--http-timeout` | `30s` | Timeout for each GitHub API request |
| `-L`, `--log-level` | `info` | Log level: `debug`, `info`, `warn`, `error` |
| `--read-only` | `false` | Run in read-only mode (prevents write operations) |

## Common Workflows

### Check which runners a repository can use

```bash
gh runner-kit available -R my-org/my-repo

# Only the runners that are currently online
gh runner-kit available -R my-org/my-repo --status online
```

### Inspect the runner groups of an organization

```bash
# List the runner groups
gh runner-kit group list --owner my-org

# List the runners of one of them
gh runner-kit group runner list gpu-runners --owner my-org --status online

# The group can also be selected by ID
gh runner-kit group runner list 3 --owner my-org
```

### Move runners into a dedicated runner group

```bash
# Create the group
gh runner-kit group create gpu-runners --owner my-org --visibility selected

# Move runners into it (check first with --dryrun)
gh runner-kit group runner add gpu-runners gpu-01 --owner my-org --dryrun
gh runner-kit group runner add gpu-runners gpu-01 --owner my-org

# Review the result
gh runner-kit group view gpu-runners --owner my-org
gh runner-kit group repos gpu-runners --owner my-org

# Move a runner back to the default group
gh runner-kit group runner remove gpu-runners gpu-01 --owner my-org
```

### Drain a runner before maintenance

```bash
# Check what would happen first
gh runner-kit cordon --owner my-org --name build-01 --dryrun

# Cordon it
gh runner-kit cordon --owner my-org --name build-01

# Confirm the cordon status
gh runner-kit list --owner my-org

# Bring it back after maintenance
gh runner-kit uncordon --owner my-org --name build-01
```

### Cordon a whole class of runners by label

```bash
gh runner-kit cordon --owner my-org --label gpu --dryrun
gh runner-kit cordon --owner my-org --label gpu
```

### Restore everything

```bash
gh runner-kit uncordon --owner my-org --all
```

### Cordon repository-level runners

The `group` strategy is organization-only, so repository-level runners must use
the `label` strategy:

```bash
gh runner-kit cordon -R owner/repo --name build-01 --strategy label
gh runner-kit uncordon -R owner/repo --name build-01
```

### Start an ephemeral runner for a repository

```bash
gh runner-kit run -R owner/repo --labels self-test --ephemeral
```

### Run a temporary runner and clean up its registration

```bash
# Ctrl+C stops the agent, then the registration is deleted from GitHub
gh runner-kit run -R owner/repo --labels self-test --remove-on-exit
```

### Decide whether the fleet needs more runners

```bash
# Overall picture for the last week
gh runner-kit metrics summary --owner my-org --days 7

# Which runs-on label sets are waiting, and are they short of runners?
gh runner-kit metrics queue --owner my-org --days 7

# Which runners are actually doing the work, and which are idle?
gh runner-kit metrics runner --owner my-org --days 7
```

### Find runners that are registered but never used

```bash
gh runner-kit metrics runner --owner my-org --days 30 --format json \
  -q '.[] | select(.Jobs == 0) | .Key'
```

### Find labels that no runner can serve

```bash
# Jobs asking for a label nothing carries can never start
gh runner-kit metrics label --owner my-org --days 30 --format json \
  -q '.[] | select(.Status == "orphan") | .Label'
```

### Find out when the fleet runs out of capacity

```bash
# Hour by hour peak against the fleet size
gh runner-kit metrics concurrency --owner my-org --days 7 --bucket 1h

# Only the buckets where every runner of the pool was taken
gh runner-kit metrics concurrency --owner my-org --days 7 --label linux --format json \
  -q '.[] | select(.Peak >= .Runners and .Runners > 0) | .Start'
```

### Decide how many runners to add

```bash
# Recommended pool size per runs-on label set for a one minute target wait
gh runner-kit metrics capacity --owner my-org --all-repos --days 14 --target-wait 60s

# Only the pools that are short of runners
gh runner-kit metrics capacity --owner my-org --all-repos --days 14 --format json \
  -q '.[] | select(.Delta > 0) | {Labels, Runners, Recommended, Delta}'
```

### Estimate what moving hosted jobs to the fleet would save

```bash
# Billable time of the jobs GitHub still hosts, per operating system
gh runner-kit metrics cost --owner my-org --repo my-org/app --days 30 --max-runs 500

# With the price of a larger Linux runner
gh runner-kit metrics cost --repo my-org/app --days 30 --rate ubuntu=0.032
```

### Publish the fleet metrics from a scheduled workflow

```bash
# Prometheus exposition for a Pushgateway or a static file
gh runner-kit metrics export --owner my-org --all-repos --days 1 > fleet.prom

# Same numbers on the workflow run page
gh runner-kit metrics export --repo my-org/app --days 7 --summary > /dev/null
```

### Rebuild an axis the reports do not cover

```bash
# Every self-hosted job as NDJSON, ready to be grouped downstream
gh runner-kit metrics jobs --owner my-org --days 7 --kind self-hosted --format ndjson > jobs.ndjson

# Busy timeline of a single runner, reusing the cache the other reports filled
gh runner-kit metrics jobs --repo my-org/app --days 7 --runner 'i-0*' --format ndjson

# Longest jobs of one runs-on label set
gh runner-kit metrics jobs --owner my-org --days 7 --label self-hosted --label gpu --format json \
  -q 'sort_by(-.Duration) | .[:10] | .[] | {JobName, RunnerName, Duration}'
```

### Find the workflows that cost the fleet the most

```bash
# Busiest workflows on self-hosted runners
gh runner-kit metrics workflow --owner my-org --days 7 --self-hosted-only

# Workflows that are restarted often
gh runner-kit metrics workflow --owner my-org --days 30 --format json \
  -q '.[] | select(.RetryRate > 0.2) | {Workflow, RetryRate}'
```

## Troubleshooting

| Symptom | Cause / Resolution |
| --- | --- |
| `--strategy group is only supported for organization-level runners` | The repository runner type was targeted with the default `group` strategy. Use `--type org`, or pass `--strategy label`. |
| `--runner-group is only supported for organization-level runners` | `run` was given `--runner-group` with a repository target. Pass `--owner` instead of `--repo`. |
| `--type repo requires a repository` | `--type repo` was used outside a repository. Pass `--repo owner/name`. |
| `no runners matched` | No runner carried the given `--label` (or nothing is cordoned for `--all`). Verify with `list`, and check that `--type` matches the `cordon` call. |
| `runner ... is already cordoned` / `is not cordoned` | The runner is skipped; no action is required. |
| `runner "..." not found` | `--name` did not match any runner. Names are matched exactly; check `list`. |
| `runner group "..." not found in ...` | The group name or ID did not match any organization runner group. Check `group list`; names are matched exactly. |
| `runner "..." not found in ...` | The runner name or ID did not match any organization runner. Check `list --type org`. |
| `at least one of the flags in the group [name visibility allows-public-repositories] is required` | `group update` was called without any setting to change. |
| The runner group of a runner is not listed by `list` | The runner list APIs do not return `runner_group_id`. Use `group runner list` to list the runners of a group. |
| Jobs still run after `--strategy label` | Workflows using only `runs-on: self-hosted` still match, because built-in labels are not renamed. Use `--strategy group` for full isolation. |
| `PUT .../runner-groups/0/runners/...: 404 Not Found` | The runner was cordoned by an older version that recorded `cordoned-group-0`. Current versions return such runners to the default group; re-run `uncordon`. |
| `collecting workflow runs requires a repository` | A `metrics` command was run outside a repository without `--repo`. Pass `--repo owner/name`, or `--all-repos` to walk the whole organization. |
| `metrics` reports `JOBS 0` but `HOSTED JOBS` is high | Every job ran on GitHub-hosted runners. The metrics only cover self-hosted activity. |
| `metrics` utilization looks far too low | The denominator is the whole window multiplied by the registered runners, including offline ones. Use `metrics runner` to see the per-runner breakdown. |
| `metrics` warns that `--max-runs` was reached | The window holds more runs than the limit in at least one repository. Raise `--max-runs`, or narrow the scope with `--branch`, `--event` or `--workflow`. Under `--all-repos`, `metrics export` names the repositories that were cut short. |
| `metrics` warns `skipped the jobs of workflow run N` | GitHub answered 403, 404 or 5xx for that run. The report is built without it, so the totals are slightly low. Large repositories hit 5xx occasionally; re-run to pick the run up again. |
| `metrics` is slow the first time | Each run costs one job request. Results are cached per run, so subsequent invocations over the same window are much faster. |
| `metrics` percentiles look implausibly low | Older caches may still hold the entries that are now excluded. Re-run with `--refresh`. |
| Calling several `metrics` subcommands over the same window hits rate limits | Each subcommand collects independently. Run `metrics collect --output snapshot.json.gz` once, then pass `--input snapshot.json.gz` to every subcommand, or use `metrics report --section ...` to print several reports from a single collection in one command. |
| `metrics concurrency` shows `RUNNERS 0` | `--label` matched no registered runner, or the runner inventory could not be read. Check `metrics label` for orphan labels and the warnings on stderr. |
| `metrics concurrency` returns one row per minute | `--bucket` was set too small for the window. Widen it, for example `--bucket 1h`. |
| `metrics label` does not list a label a runner carries | No job requested it in the window, so it is hidden by default. Pass `--include-unused`. |
| `metrics label` lists a label as `unused` that is clearly in use | The jobs requesting it fall outside the window or were dropped by `--max-runs`. Widen `--days` or raise `--max-runs`. |
| `the target utilization must be greater than 0 and at most 1` | `--target-utilization` is a ratio, not a percentage. Pass `0.7`, not `70`. |
| `metrics capacity` recommends far more runners than `metrics queue` suggests | The pool is close to saturation, where the modelled wait grows steeply, or the load is bursty rather than independent. Compare `EST WAIT` with the measured `WAIT P95` and widen `--days`. |
| `metrics capacity` reports `RECOMMENDED 0` | Every retained job of that runs-on label set recorded a zero-length duration, so the set provided no positive service time from which to size a pool. |
| `metrics cost` reports `BILLABLE 0s` everywhere | The repository is public, or every job ran on a self-hosted runner. Neither is billed. |
| `metrics cost` is much slower than the other reports | It reads the usage of every run, one API request each. Lower `--max-runs`, or rely on the cache by keeping the same window. |
| `invalid rate "...", expected the OS=PRICE or SKU=PRICE format` | `--rate` takes one pair per occurrence, such as `--rate linux_8_core=0.022`. |
| `--summary requires the GITHUB_STEP_SUMMARY environment variable` | `--summary` only works inside GitHub Actions, which sets that variable. |
| `cannot use --jq without specifying --format json` | `--jq` and `--template` only apply to JSON. `metrics export` defaults to `--format prometheus`, and `metrics jobs` needs an explicit `--format json` even though JSON is its default. |
| `metrics jobs --kind self-hosted` lists more rows than `metrics summary` reports as `JOBS` | The listing keeps the skipped and the unfinished jobs the aggregated reports drop. Filter them out downstream on `Conclusion` and `Status`. |
| `metrics jobs` lists rows with an empty `RUNNER` | GitHub did not record the runner for those jobs. They are kept as collected, so a downstream tool can decide what to do with them. |
| `metrics jobs` returns an enormous document | `--format json` buffers the whole listing. Use `--format ndjson` and narrow the scope with `--label`, `--runner`, `--exclude-runner`, `--limit` or `--max-runs`. |
| `invalid --runner pattern "..."` | The pattern is matched with shell-style globbing, so an unclosed `[` is rejected. Use a plain `*` wildcard. The same applies to `--exclude-runner`. |
| `metrics workflow` shows `RETRY 0.0%` although jobs were re-run | Only whole-run restarts are visible. Re-running a single job stays inside the same attempt and cannot be detected. |
| `metrics workflow` counts more jobs than the other reports | It includes GitHub-hosted jobs by default. Pass `--self-hosted-only`. |
| Labels are not restored by `uncordon` | `--label-prefix` differs from the value used for `cordon`. |
