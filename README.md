# gh-runner-kit

`gh-runner-kit` is a GitHub CLI extension for managing GitHub Actions
self-hosted runners and listing organization and enterprise GitHub-hosted
runner pools.

It provides commands to list runners, cordon/uncordon them to control job scheduling without deleting the registration, and to download, register, and run the runner agent itself.

## Installation

```sh
gh extension install srz-zumix/gh-runner-kit
```

## Shell Completion

Shell completion scripts for bash, zsh, fish, and PowerShell can be generated with the `completion` command.

```sh
gh runner-kit completion <shell>
```

Run `gh runner-kit completion --help` for details on how to load the script for your shell.

## Dashboard

Install the Copilot CLI canvas extension to render the `metrics` reports as an interactive dashboard for one repository or a whole organization:

```sh
gh runner-kit copilot extension install actions-metrics
```

The command installs the extension to `~/.copilot/extensions/actions-metrics/` by default. Use `--scope repo` to install into the current repository, `--ref REF` to select a source revision, or `--prefix PATH` to choose another installation directory.

The extension is discovered automatically when you work in a clone of this repository. Use `gh runner-kit copilot extension status`, `update`, or `uninstall` to manage an installed copy.

See [.github/extensions/actions-metrics/README.md](.github/extensions/actions-metrics/README.md).

Large snapshots stay in the Go CLI: the dashboard reads compact metadata through
`metrics snapshot` and streams run/job rows rather than decoding the entire raw
snapshot into one Node.js string. Period filtering uses the same offline command,
preserving exact IDs, historical attempts and pricing inputs without API requests.

### Install the Actions metrics dashboard

```sh
gh runner-kit copilot extension install [actions-metrics] [--dry-run] [--force] [--prefix PATH] [--ref REF] [--scope user|repo]
```

Install the bundled Actions metrics dashboard. The extension name is optional because it is the only bundled extension. The default user scope installs to `$COPILOT_HOME/extensions/actions-metrics/`, or `~/.copilot/extensions/actions-metrics/` when `COPILOT_HOME` is unset.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--dry-run` | `false` | Resolve and show the installation without writing files |
| `--force` | `false` | Overwrite an existing unmanaged extension directory |
| `--prefix` | - | Installation directory, overriding `--scope` |
| `--ref` | `main` | Git ref to install, overriding the bundled source ref |
| `--scope` | `user` | Installation scope: `user` or `repo` |

## Agentic Actions inspection

Two permanent [GitHub Agentic Workflows](https://github.github.io/gh-aw/) inspect
this repository: a baseline that uses `gh api` without runner-kit, and an
optimized backend that collects runner-kit snapshots once per UTC day and reuses
them offline. Both use the same deterministic checks and bounded Copilot
interpretation. Neither replaces the other.

The selectable checks are `reliability` (failures, reruns and observed recoveries),
`performance` (job waits, durations and slow steps), and `configuration`
(actionlint, offline zizmor and available Actions permission settings). Select
one or any comma-separated combination. Evidence does not prove flakiness or a
root cause; job-created-to-start wait includes dependencies and concurrency gates.

Organization-billed Copilot requests must be enabled for this repository.
Commit both Markdown sources and their generated `.lock.yml` files to the default
branch before running them. No personal Copilot token is required. The coordinator
runs daily at **09:00 JST**; scheduled defaults are in
[config.json](.github/aw/actions-inspection/config.json).

### Run both inspection backends

```sh
gh workflow run actions-inspection.yml
gh workflow run actions-inspection.yml -f checks=reliability,performance -f days=7 -f daily_limit=1000 -f mode=report
gh workflow run actions-inspection.yml -f checks=configuration -f mode=issue
```

All inputs are optional:

| Input | Default | Description |
| --- | --- | --- |
| `checks` | `reliability,performance,configuration` | One or more distinct check names |
| `daily_limit` | `1000` | Maximum unique runs per intersecting UTC day, from 1 to 1000 |
| `days` | `7` | Rolling days before `until`, from 1 to 31; ignored when `since` is supplied |
| `mode` | `report` | `report` retains artifacts only; `issue` also creates one report issue per available backend |
| `since` | `until` minus `days` | Inclusive RFC3339 start, with timezone and whole seconds |
| `until` | Execution time | Exclusive RFC3339 end, with timezone and whole seconds; cannot be in the future |

The period cannot exceed 31 days. A rolling seven-day period can intersect eight
UTC dates; each partial boundary day has its own cap. Truncation, unavailable
history/settings and failed collection remain explicit, not successful zeroes.

### Run one inspection backend

```sh
gh workflow run actions-inspection-baseline.lock.yml -f checks=reliability
gh workflow run actions-inspection-runner-kit.lock.yml -f checks=reliability
```

Both standalone backends accept the same optional collection inputs above, except
`mode`: standalone runs always produce reports and never create issues.
`expected_sha` optionally requires an exact default-branch revision; `correlation`
is an optional coordinator identifier. Run from the default branch only.

### Read inspection reports

Open the coordinator's Actions summary for links to both runs and, in issue mode,
both report issues. Its `inspection-pair` artifact retains the two assembled
reports and exact run identities. Each child also retains `inspection-report`,
`inspection-evidence` (full deterministic results and optimized snapshots), and
the detection-gated `inspection-analysis`. Artifacts expire after 30 days.

There is **no automatic comparison, API-call counting or benchmark**. Compare the
two reports/issues yourself. Stable finding keys support manually creating
subtasks; the workflow never creates subtasks. Repeating the same backend,
revision, resolved period and checks reuses its existing issue instead of posting
a duplicate. Live observations can differ even with matching periods.

The coordinator stops waiting after 60 minutes and requests cancellation of
unfinished children. Collection is bounded to 30 minutes per backend; agent
analysis to 15 minutes and 50 AI Credits, with a separate 5-minute/50-credit
threat-detection limit. Budget exhaustion is reported, not automatically
re-dispatched. Agents receive aggregates and at most 20 evidence items per check.
Both backends request `auto` for analysis and threat detection, overriding gh-aw's
model variables and its default `detection` selector. This aligns the requested
selectors, not necessarily the models used: automatic selection and fallback can
differ between stages or runs. Reports record the requested selector and available
credits. Inspect each run's native gh-aw agent and detection usage artifacts for
model names when available; names may reflect requests rather than verified
responses. Missing usage is unavailable, not zero. Timings alone do not establish
an optimization.

Report mode has no issue/comment write permissions, including failure reporters.
Issue publishing is a separate, serialized job that requires successful source,
artifact and detection validation. A failed backend does not erase the other
report; no additional failure issues are created.

### Develop inspection workflows

```sh
gh extension install github/gh-aw --pin v1.2.2
node --test .github/aw/actions-inspection/*.test.mjs
gh aw compile actions-inspection-baseline actions-inspection-runner-kit --validate --actionlint --no-check-update
```

Edit the shared check components under
[shared/actions-inspection](.github/workflows/shared/actions-inspection/) and the
workflow-only helpers under [actions-inspection](.github/aw/actions-inspection/).
Recompile both backends together. Narrow actionlint exceptions cover only
compiler-generated syntax unsupported by actionlint 1.7.12; gh-aw validates those
features itself. No runner-kit CLI command or dashboard configuration is changed.

## Usage

Use `--format markdown` (or `--format md`) to write GitHub-flavored Markdown
instead of a terminal table on the commands that list it below. With
`--name-only`, Markdown output is a bulleted list. `--jq` and `--template`
require `--format json`.

```sh
gh runner-kit metrics report --section summary --section queue \
  --format markdown > runner-report.md
```

### List self-hosted runners available to a repository

```sh
gh runner-kit available [--repo [HOST/]OWNER/REPO] [--status online|offline|active|idle] [--name-only] [--fields FIELD,...] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

List every self-hosted runner a repository can schedule jobs on: the runners registered to the repository itself plus the organization runners belonging to each runner group that is visible to the repository.

Use `--status` to keep only the runners in one status, and `--fields` to choose the table columns. The runner APIs only report `online` and `offline`, so `--status active` and `--status idle` match the online runners that are respectively running a job and waiting for one.

Listing the organization runner groups requires organization owner permission. Runner groups are an organization feature, so only the repository-level runners are listed for a user-owned repository.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--fields` | `ID,NAME,OS,STATUS,BUSY,CORDONED,LABELS` | Table columns to display: `{BUSY\|CORDONED\|ID\|LABELS\|NAME\|OS\|STATUS}` |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name-only` | `false` | Print only the runner names |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--status` | all statuses | Keep only the runners in this status: `{online\|offline\|active\|idle}` |
| `-t`, `--template` | - | Format JSON output using a Go template |

### Add a self-hosted runner to an organization runner group

```sh
gh runner-kit group runner add <group> <runner> [--repo [HOST/]OWNER/REPO | --owner OWNER] [--dryrun]
```

Move an organization self-hosted runner into a runner group. The `<group>` and `<runner>` arguments are required and select the runner group and the runner by name or by ID. A runner belongs to exactly one group, so it is removed from its current group.

Managing runner groups requires organization owner permission.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |

### Cordon self-hosted runners so they stop receiving new jobs

```sh
gh runner-kit cordon [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] (--id ID | --name NAME | --label LABEL) [--strategy group|label] [--group NAME] [--group-visibility selected|all|private] [--label-prefix PREFIX] [--dryrun]
```

Cordon marks self-hosted runners so that no new jobs will be scheduled on them, without deleting the runner registration.

Runners are selected with `--id`, `--name` or `--label`. Exactly one of them is required, and `--label` cordons every runner that carries the given label.

Organization-level runners are targeted by default. Use `--type repo` to target the runners registered to a repository instead; passing `--repo` explicitly implies `--type repo`.

Two strategies are available:

- `group` (default, organization-level only): moves the runner into an isolated runner group with restricted visibility so no `runs-on:` in any repository can match it.
- `label`: renames the runner's custom labels with a `cordoned-` prefix so `runs-on:` references using those custom labels no longer match. This does not remove the built-in `self-hosted`/OS/architecture labels, so a workflow using only `runs-on: self-hosted` can still match the runner.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--group` | `gh-runner-kit-cordoned` | Name of the isolated runner group used by the `group` strategy |
| `--group-visibility` | `selected` | Visibility of the isolated runner group when it is created: `{selected\|all\|private}` |
| `--id` | - | Select the runner to cordon by ID |
| `--label` | - | Select every runner that has this label |
| `--label-prefix` | `cordoned-` | Prefix applied to custom labels by the `label` strategy |
| `--name` | - | Select the runner to cordon by name |
| `--owner` | current repository owner | Select an organization by owner name (for organization-level runners) |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--strategy` | `group` | Cordon strategy: `{group\|label}` |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |

### Create an organization runner group

```sh
gh runner-kit group create <name> [--repo [HOST/]OWNER/REPO | --owner OWNER] [--visibility selected|all|private] [--allows-public-repositories] [--dryrun] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Create a runner group in an organization. The `<name>` argument is required.

The group is created without any repository access, so grant it afterwards from the organization settings unless `--visibility all` is used.

Managing runner groups requires organization owner permission.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--allows-public-repositories` | `false` | Let public repositories use the runner group |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--visibility` | `selected` | Which repositories can use the runner group: `{selected\|all\|private}` |

### Delete an organization runner group

```sh
gh runner-kit group delete <group> [--repo [HOST/]OWNER/REPO | --owner OWNER] [--dryrun]
```

Delete an organization runner group. The `<group>` argument is required and selects the runner group by name or by ID.

The runners of the group are not deleted; they are returned to the default runner group.

Managing runner groups requires organization owner permission.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |

### Download, register and run a self-hosted runner agent

```sh
gh runner-kit run [--repo [HOST/]OWNER/REPO | --owner OWNER] [--name NAME] [--labels LABELS] [--no-default-labels] [--runner-group GROUP] [--dir DIR] [--work DIR] [--version VERSION] [--replace] [--ephemeral] [--remove-on-exit]
```

Run downloads the `actions/runner` agent (if not already present in `--dir`), registers it with the target repository or organization, and runs it in the foreground. Press `Ctrl+C` to stop the runner.

Use `--no-default-labels` to register the runner with only the labels given by `--labels`. The runner name is used as the label when `--labels` is omitted.

Use `--runner-group` to register an organization runner into an existing runner group instead of the default one.

Use `--remove-on-exit` to delete the runner registration from GitHub once the agent has stopped, leaving the downloaded agent in `--dir`.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--dir` | `.actions-runner` | Directory to install and run the runner agent in |
| `--ephemeral` | `false` | Register the runner as ephemeral (it deregisters itself after one job) |
| `--labels` | runner name with `--no-default-labels` | Comma-separated list of custom labels to add to the runner |
| `--name` | hostname | Runner name |
| `--no-default-labels` | `false` | Register the runner without the default labels (`self-hosted`, OS and architecture) |
| `--owner` | current repository owner | Select an organization by owner name (for organization-level runners) |
| `--remove-on-exit` | `false` | Delete the runner registration from GitHub after the agent stops |
| `--replace` | `false` | Replace any existing runner registration with the same name |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--runner-group` | `Default` | Runner group to register the runner into (organization-level runners only) |
| `--version` | `latest` | `actions/runner` version to download |
| `--work` | `_work` | Working directory used by the runner agent |

### List GitHub-hosted runners

```sh
gh runner-kit hosted list [--repo [HOST/]OWNER/REPO] [--owner OWNER] \
  [--exclude-inherited] [--name-only] [--fields FIELD,...] \
  [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
gh runner-kit hosted list --enterprise [HOST/]ENTERPRISE \
  [--name-only] [--fields FIELD,...] [--format json|markdown|md] \
  [--jq EXPRESSION] [--template TEMPLATE]
```

List the GitHub-hosted runner pools configured in an organization or enterprise,
including larger runners.

The organization is taken from `--owner`, or from the owner of `--repo` or of the
current repository. Organization listing also includes the pools of runner
groups inherited from the enterprise, which only needs organization admin
permission; use `--exclude-inherited` to list only the organization pools.
Use `--enterprise [HOST/]ENTERPRISE` to list pools configured
in an enterprise instead. It cannot be combined with `--owner` or `--repo`.
Enterprise listing requires the `manage_runners:enterprise` scope for classic
personal access tokens. This does not list standard hosted runner labels such as
`ubuntu-latest`. Reading organization hosted runners requires organization
administration read permission. Use `--fields` to choose the table columns.

All options are optional. When `--enterprise` is used, its enterprise slug is
required and its host prefix is optional. Table output is used by default; JSON
output includes the full API runner objects, regardless of `--fields`.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--enterprise` | - | Select an enterprise using `[HOST/]ENTERPRISE`; mutually exclusive with `--owner` and `--repo` |
| `--exclude-inherited` | `false` | Do not list the pools of runner groups inherited from the enterprise; mutually exclusive with `--enterprise` |
| `--fields` | `ID,NAME,PLATFORM,STATUS,GROUP,MAXIMUM_RUNNERS,PUBLIC_IP_ENABLED` | Table columns to display: `{GROUP\|ID\|MAXIMUM_RUNNERS\|NAME\|PLATFORM\|PUBLIC_IP_ENABLED\|STATUS}` |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name-only` | `false` | Print only the runner names |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format; its owner is the target organization |
| `-t`, `--template` | - | Format JSON output using a Go template |

### List organization runner groups

```sh
gh runner-kit group list [--repo [HOST/]OWNER/REPO | --owner OWNER] [--name-only] [--fields FIELD,...] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

List the runner groups configured in an organization.

The organization is taken from `--owner`, or from the owner of `--repo` or of the current repository. Reading runner groups requires organization owner permission.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--fields` | `ID,NAME,VISIBILITY,DEFAULT,INHERITED` | Table columns to display: `{DEFAULT\|ID\|INHERITED\|NAME\|PUBLIC_REPOSITORIES\|RESTRICTED_TO_WORKFLOWS\|VISIBILITY}` |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name-only` | `false` | Print only the runner group names |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `-t`, `--template` | - | Format JSON output using a Go template |

### List self-hosted runners

```sh
gh runner-kit list [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--exclude-inherited] [--status online|offline|active|idle] [--name-only] [--fields FIELD,...] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
gh runner-kit list --enterprise [HOST/]ENTERPRISE [--status online|offline|active|idle] [--name-only] [--fields FIELD,...] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

List self-hosted runners, including their cordon status.

Organization-level runners are listed by default. Use `--type repo` to list the runners registered to a repository instead; passing `--repo` explicitly implies `--type repo`. Use `--status` to keep only the runners in one status, and `--fields` to choose the table columns. The runner APIs only report `online` and `offline`, so `--status active` and `--status idle` match the online runners that are respectively running a job and waiting for one.

Organization listing also includes the runners of runner groups inherited from
the enterprise, which only needs organization admin permission. Use
`--exclude-inherited` to list only the runners registered to the organization.

Use `--enterprise [HOST/]ENTERPRISE` to list the self-hosted runners registered
to an enterprise instead. The enterprise slug is required when this option is
used; the host prefix is optional. This requires enterprise runner management
permission (`manage_runners:enterprise` for a classic personal access token).
It cannot be combined with `--owner`, `--repo` or `--type`. The remaining options
are optional and work the same way for enterprise runners. This does not list
GitHub-hosted runner pools or every runner registered to the enterprise's
organizations and repositories.

The runner list APIs do not report the runner group of each runner, so use `gh runner-kit group runner list` to list the runners of an organization runner group.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--enterprise` | - | Select an enterprise using `[HOST/]ENTERPRISE`; mutually exclusive with `--owner`, `--repo` and `--type` |
| `--exclude-inherited` | `false` | Do not list the runners of runner groups inherited from the enterprise; mutually exclusive with `--enterprise` |
| `--fields` | `ID,NAME,OS,STATUS,BUSY,CORDONED,LABELS` | Table columns to display: `{BUSY\|CORDONED\|ID\|LABELS\|NAME\|OS\|STATUS}` |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name-only` | `false` | Print only the runner names |
| `--owner` | current repository owner | Select an organization by owner name (for organization-level runners) |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--status` | all statuses | Keep only the runners in this status: `{online\|offline\|active\|idle}` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |

### List the billing usage lines of an organization, user or enterprise

```sh
gh runner-kit billing usage [--repo [HOST/]OWNER/REPO | --owner OWNER | --user USER | --enterprise [HOST/]ENTERPRISE] \
  [--year YYYY] [--month M] [--day D] [--hour H] [--cost-center ID] [--product PRODUCT] \
  [--group-by date|org|product|repo|sku] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

List the lines of the billing usage report: the date, product, SKU, quantity, unit,
price and gross, discount and net amounts of what was used.

The account is taken from `--enterprise`, `--user` or `--owner`, or from the owner of
`--repo` or of the current repository. Only the lines of `--product` are shown
(default: `actions`; pass an empty value for every product). The report covers the
current year unless `--year`, `--month`, `--day` or `--hour` narrow it, and only the last
24 months are available.

The billing API has no repository endpoint, so `--repo` reports the organization and keeps
the lines of that repository. Use `--group-by` to sum the lines by date, org, product, repo
or sku instead of listing them. Reading organization usage requires organization owner or
billing manager access; enterprise usage requires enterprise owner or billing manager
access. The enhanced billing platform is required. Amounts are in USD and are not an invoice.

All options are optional. Table output is used by default; JSON output is the list of lines,
or of sums with `--group-by`.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--cost-center` | - | Report a single cost center by ID (enterprise only) |
| `--day` | whole month | Report a single day, 1-31 |
| `--enterprise` | - | Select an enterprise using `[HOST/]ENTERPRISE`; mutually exclusive with `--owner`, `--user` and `--repo` |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--group-by` | - | Sum the usage lines by `{date\|org\|product\|repo\|sku}` instead of listing them |
| `--hour` | whole day | Report a single hour, 0-23 (organization and user only) |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--month` | whole year | Report a single month, 1-12 |
| `--owner` | current repository owner | Select an organization by owner name; mutually exclusive with `--user` |
| `--product` | `actions` | Report only this billing product; empty reports every product |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format; the lines of that repository are kept |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--user` | - | Select a user account by name; mutually exclusive with `--repo` |
| `--year` | current year | Report a single year, with four digits |

### List the repositories that can use an organization runner group

```sh
gh runner-kit group repos <group> [--repo [HOST/]OWNER/REPO | --owner OWNER] [--name-only] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

List the repositories that have access to an organization runner group. The `<group>` argument is required and selects the runner group by name or by ID.

Only runner groups whose visibility is `selected` have a repository access list.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name-only` | `false` | Print only the repository names |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `-t`, `--template` | - | Format JSON output using a Go template |

### List the self-hosted runners of an organization runner group

```sh
gh runner-kit group runner list <group> [--repo [HOST/]OWNER/REPO | --owner OWNER] [--status online|offline|active|idle] [--name-only] [--fields FIELD,...] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

List the self-hosted runners belonging to an organization runner group. The `<group>` argument is required and selects the runner group by name or by ID.

The organization is taken from `--owner`, or from the owner of `--repo` or of the current repository. Reading runner groups requires organization owner permission.

Use `--status` to keep only the runners in one status, and `--fields` to choose the table columns. The runner APIs only report `online` and `offline`, so `--status active` and `--status idle` match the online runners that are respectively running a job and waiting for one.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--fields` | `ID,NAME,OS,STATUS,BUSY,CORDONED,LABELS` | Table columns to display: `{BUSY\|CORDONED\|ID\|LABELS\|NAME\|OS\|STATUS}` |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name-only` | `false` | Print only the runner names |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--status` | all statuses | Keep only the runners in this status: `{online\|offline\|active\|idle}` |
| `-t`, `--template` | - | Format JSON output using a Go template |

### Remove a self-hosted runner from an organization runner group

```sh
gh runner-kit group runner remove <group> <runner> [--repo [HOST/]OWNER/REPO | --owner OWNER] [--dryrun]
```

Remove an organization self-hosted runner from a runner group. The `<group>` and `<runner>` arguments are required and select the runner group and the runner by name or by ID. The runner is returned to the default runner group.

Managing runner groups requires organization owner permission.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |

### Show when every job and step of a workflow run ran

```sh
gh runner-kit job timeline <RUN> [--repo [HOST/]OWNER/REPO] [--attempt N] [--job PATTERN]... [--show-waiting=false] [--no-cache] [--refresh] [--input FILE] [--format json|mermaid|table|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Show when every job and step of one workflow run attempt ran, on a time axis
starting at the attempt start or an earlier queued job, like
[Kesin11/actions-timeline](https://github.com/Kesin11/actions-timeline) does.

The `<RUN>` argument is required. It is a run ID or the URL of a run, of one of its attempts or of one of its jobs, such as `https://github.com/OWNER/REPO/actions/runs/RUN_ID/attempts/2`. A run ID takes the repository from `--repo` or the current directory. A job URL keeps only that job and, unless `--attempt` is given, shows the attempt the job belongs to.

The default table lists every job with its runner wait and duration, followed by
its steps, with `OFFSET` measured from the timeline origin (the attempt start
or an earlier queued job). `--format mermaid` writes a Mermaid Gantt chart with
one section per job, an `active` bar for the time the job waited for a runner
and one bar per step, marked `crit` when it failed, which renders directly in a
GitHub Markdown file or a job summary. `--format json` writes the whole
timeline with durations in nanoseconds and the run and job IDs quoted;
`RunStartedAt` is the attempt start, while `StartedAt` is the timeline origin.

`--attempt` selects an earlier attempt than the latest one, and only the jobs of that attempt are shown. The jobs of a completed attempt are cached on disk, like the `metrics` subcommands do.

Optional `--input FILE` reads a `metrics collect` snapshot without API requests (`-` reads stdin). Earlier attempts require a snapshot collected with `--all-attempts`. A bare run ID uses the snapshot repository; organization snapshots require an unambiguous run or an explicit repository. Missing runs and attempts are errors. `--input` cannot be combined with `--no-cache` or `--refresh`.

```sh
gh runner-kit job timeline https://github.com/OWNER/REPO/actions/runs/RUN_ID --format mermaid >> "$GITHUB_STEP_SUMMARY"
```

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--attempt` | latest attempt | Show this attempt of the run instead of the latest one. Must agree with the attempt in a `<RUN>` URL |
| `--format` | `table` | `json`, `mermaid`, `table`, `markdown` or `md` |
| `--input` | none | Read a metrics snapshot without API requests; `-` reads stdin |
| `-q`, `--jq` | - | Filter JSON output using a jq expression. Requires `--format json` |
| `--job` | all jobs | Keep only the jobs whose name matches this pattern, which accepts a `*` wildcard (repeatable) |
| `--no-cache` | `false` | Do not read or write the cached jobs of the run |
| `--refresh` | `false` | Ignore the cached jobs of the run and fetch them again |
| `-R`, `--repo` | repository of `<RUN>`, or the current repository | Select a repository using the `[HOST/]OWNER/REPO` format. Must agree with the repository in a `<RUN>` URL |
| `--show-waiting` | `true` | Show how long every job waited for a runner |
| `-t`, `--template` | - | Format JSON output using a Go template. Requires `--format json` |

### Recommend how many runners each runs-on label set needs

```sh
gh runner-kit metrics capacity [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--target-wait DURATION] [--target-utilization RATIO] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Size every `runs-on` label set against a target queue time.

`LOAD` is the offered load in Erlangs: the total duration of the label set's jobs divided by the window length, equivalently its arrival rate multiplied by its mean duration. `RECOMMENDED` is the smallest pool that keeps both the modelled mean queue time at or below `--target-wait` and the utilization at or below `--target-utilization`, and `DELTA` is how many runners to add, or to remove when negative.

The model is an M/M/c queue, which assumes jobs arrive independently of each other and that any runner of the pool can serve any of its jobs. Workloads driven by a scheduled burst or by fan-out inside a single workflow break the first assumption, so compare `EST WAIT` against the measured `WAIT P95` before acting on `DELTA`.

Jobs that ran on GitHub-hosted runners are excluded.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `--target-utilization` | `0.7` | Highest share of the time a runner may be busy, greater than 0 and at most 1 |
| `--target-wait` | `1m0s` | Mean queue time the recommended pool aims for, such as `60s` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Collect the workflow activity every other metrics command reports from

```sh
gh runner-kit metrics collect [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--all-attempts] [--pricing] [--usage] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--progress] [--output PATH]
```

Collect the runner inventory, the workflow runs and their jobs once, and write the result to a snapshot file.

Every other `metrics` command accepts the resulting file through `--input` instead of issuing its own API requests, so a fleet dashboard that runs several reports over the same window pays for the collection only once instead of once per report.

`--usage` additionally reads per-run billable usage, repository visibility and current hosted-runner definitions, including pools inherited from enterprise runner groups, so that the snapshot can also serve `metrics cost --input`. It costs one extra usage request per run plus inventory requests.

Optional `--all-attempts` (default `false`) retains historical attempt metadata and jobs as well as the latest listing. Carried-over jobs are deduplicated by execution ID; missing historical job lists produce warnings. Run budgets still count workflow runs, not attempts. Optional `--pricing` (default `false`) collects visibility and hosted machine inventory without requesting billable usage.

Completed historical attempt metadata is cached on disk independently of its job
list. Retrying after a rate limit reuses that metadata even when the previous job
request failed. `--refresh` bypasses both caches; `--no-cache` disables both.
The CLI exits on an exhausted retry budget; automatic resume after reset is a
dashboard feature, not a background CLI process.

Interrupted API reads (`EOF` or `unexpected EOF`) are retried with exponential
backoff, for at most five total attempts. A paginated job listing is restarted
in full; incomplete results are never cached. Cancellation interrupts the wait,
and exhausted retries remain errors rather than silently dropping jobs.

Run searches are split into nonoverlapping time windows when they reach GitHub's 1,000-result search limit. `--max-runs 0` removes the application budget; a single second that still saturates the API limit is an explicit error rather than silently incomplete data.

Run discovery reads the first page, then fetches the remaining advertised pages
in parallel, bounded by `--concurrency` (default `6`; `1` is sequential).
Only pages needed by `--max-runs` are requested, and results retain page order.
Servers without a last-page link use sequential pagination.

Run discovery caches complete UTC days ending at least 24 hours ago for up to
one hour. The latest 24 hours and partial boundary days are always searched
afresh. Adjacent cache misses use one search window, so a quiet cold or expired
cache does not add one request per day. Saturated searches prefer UTC-midnight
splits, and fully covered days are saved as soon as their searches finish,
without waiting for the rest of the window. A failed or interrupted later search
leaves these checkpoints available to the next attempt until they expire.
Incomplete days and capped prefixes are never marked complete. Freshness starts
at the earliest request contributing to each saved day, not at the start or end
of the entire collection; ancestor searches do not extend its TTL. Entries are
isolated by host, owner, repository, credentials, branch, event and workflow,
with `0700`/`0600` permissions. Expired entries are pruned on collection.
Historical reruns, status changes and deletions can take up to one hour to
appear. `--refresh` bypasses and rewrites eligible entries; `--no-cache`
disables both listing and per-run caches. The first collection still needs
to read the history, and the cache also survives extension restarts.

Optional `--until TIME` sets the exclusive collection end (default now).
Use it with `--since TIME` for an explicit `[since, until)` period, or with
`--days N` for N days ending at that time. Dates without a timezone use UTC.
Run selection uses creation time. Future ends, invalid dates and reversed
bounds fail before API collection.

The snapshot is written to `--output`, `-` for stdout by default, and gzip-compressed when the name ends in `.gz`.

Optional `--progress` (default `false`) writes versioned NDJSON progress records
to stderr alongside ordinary diagnostics, leaving snapshot stdout unchanged.
Records have `type: "runner-kit.metrics.progress"` and `version: 1`. They report
the current stage and repository, with processed/total and cached/fetched/skipped
listings for jobs, historical attempts and usage. Counts are stage-local records,
not API requests or an overall percentage. A historical attempt counts as cached
only when both its metadata and job list are reused. The `complete` stage means
API/cache collection finished, not that writing the snapshot succeeded.

During run discovery, optional `runSearch` reports the current `created` search
period, its `searches` ordinal and `discovered` unique run IDs seen so far in
that repository. Updates precede and follow each search, not each API page.
Split searches may revisit IDs; discovered counts deduplicate them but are not
the final selected total or a percentage. `cachedWindows` counts complete UTC
days reused from the discovery cache, separately from API searches; newly saved
checkpoints do not increase this hit count until a later attempt reads them. A wholly
cached historical window can have zero searches. Discovery still precedes
reading the completed-job caches.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-attempts` | `false` | Retain jobs and metadata from every available run attempt |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--output` | `-` | Write the snapshot to this file instead of stdout |
| `--pricing` | `false` | Collect repository visibility and hosted machine inventory without billable usage |
| `--progress` | `false` | Stream versioned stage progress NDJSON to stderr, mixed with diagnostics |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC |
| `--usage` | `false` | Also collect billable usage, repository visibility and hosted machine inventory for `metrics cost --input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Show how many jobs ran at the same time over the window

```sh
gh runner-kit metrics concurrency [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--bucket DURATION] [--time-zone IANA_ZONE] [--label LABEL]... [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Reconstruct the number of jobs that occupied a runner at the same time from their start and completion timestamps, one time bucket at a time.

`PEAK` is the highest number of jobs running at the same instant inside the bucket, and comparing it against `RUNNERS` shows whether the fleet ran out of capacity and when. `UTIL` is the busy time of the bucket divided by the bucket length multiplied by `RUNNERS`, so it stays comparable across buckets even though the last one is cut off at the end of the window.

`--label` keeps only the jobs whose `runs-on` set carries every given label, and counts only the runners that can serve that set. Jobs that ran on GitHub-hosted runners are excluded.

`--time-zone` is optional and defaults to empty, keeping buckets anchored to the
collection window's start. Set an IANA zone such as `Asia/Tokyo`, `UTC` or
`America/New_York` to align buckets to local midnight. Subdaily buckets advance
by elapsed duration and reset each calendar day; the final subdivision is cut
off at the next midnight. A `24h` bucket spans a whole calendar day, including
23-hour and 25-hour daylight-saving days. With a zone, `--bucket` must be at most
`24h`. The original collection window is unchanged: first and last buckets are
clipped to it, and `UTIL` uses each bucket's actual clipped duration. This also
applies with `--input`.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--bucket` | `1h` | Width of one time bucket, such as `15m` or `1h` |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--label` | all labels | Keep only the jobs requesting this label. Repeatable |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--time-zone` | empty (window start) | Align buckets to local midnight in this IANA zone; requires `--bucket` at most `24h` |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Report the billable time GitHub-hosted runners consumed

```sh
gh runner-kit metrics cost [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--rate KEY=PRICE]... [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Estimate GitHub-hosted execution costs by billing SKU and machine specification.

Standard workflow labels and organization Larger-runner definitions select current USD list prices, distinguishing CPU, architecture and GPU variants. The report shows `OS`, `RUNNER CLASS`, `CPU`, `RAM/GB`, `RUNS`, `JOBS`, `BILLABLE`, `RATE/MIN` and `EST COST`. Each job is rounded up to whole minutes; usage durations take precedence over job timestamps. Standard runners are free for public repositories, but Larger runners are billed even there. Self-hosted infrastructure costs are excluded.

Unknown hardware, unavailable repository visibility and missing permissions leave prices **unknown**, or `null` in JSON. `KnownCost` and `UnpricedJobs` expose the known subtotal and missing coverage. No standard rate is assumed for custom labels or OS-only usage. `--rate KEY=PRICE` is optional and repeatable: a billing SKU such as `linux_8_core=0.022` overrides one machine price; an OS such as `ubuntu=0.006` deliberately overrides every machine of that OS. The default is automatic SKU pricing.

Skipped jobs and cancellations before runner allocation or any started step are excluded from execution counts, minutes and unknown-price coverage. Cancellations after execution began remain included. A positive per-job usage duration also establishes execution; job timestamps alone do not.

Collection reads jobs and usage per run, repository visibility and current hosted-runner definitions, including enterprise pools inherited through organization runner groups. Reading pools and groups requires organization administration or runner/runner-group read permissions; enterprise-wide management access is not needed for inherited pools. Completed jobs and usage are cached. Keep `--max-runs` in mind; `--input` reuses captured inventory without API requests. Older snapshots without inventory can still report known standard labels when visibility is available, but cannot infer custom machine prices; recollect to include inherited definitions. OS-only usage without per-job durations is retained with an explicit rounding warning.

Current pool definitions and repository visibility cannot prove historical hardware or visibility. Included minutes, discounts, storage and historical price changes are not modelled; estimates are not invoices. Rates are bundled from [Actions runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing).

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--rate` | automatic SKU pricing | Override a per-minute USD price as `SKU=PRICE` or `OS=PRICE`. Repeatable |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Publish the fleet metrics for monitoring

```sh
gh runner-kit metrics export [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--summary] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format prometheus|json] [--jq EXPRESSION] [--template TEMPLATE]
```

Publish the fleet overview, the queue time of every `runs-on` label set and the demand for every label in a form a monitoring system can ingest, which is what a scheduled workflow needs.

The default `--format prometheus` writes a Prometheus text exposition to standard output, ready to be served by a static file or pushed to a Pushgateway. Durations are expressed in seconds and ratios in the `0..1` range. `--format json` emits the same report as a single JSON document instead.

`--summary` additionally appends a Markdown version of the report to the file named by `$GITHUB_STEP_SUMMARY`, so the numbers show up on the workflow run page. It fails outside GitHub Actions, where that variable is not set.

The report also carries the per-repository coverage of the collection, as `Repos[].Runs` and `Repos[].Truncated` in JSON and as the `repository_runs` and `repository_truncated` series in Prometheus. Under `--all-repos` this is what tells a quiet repository apart from one whose collection `--max-runs` cut short.

Jobs that ran on GitHub-hosted runners are excluded from the job metrics.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | `prometheus` | Output format: `{json\|prometheus}` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression. Requires `--format json` |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `--summary` | `false` | Also append a Markdown report to `$GITHUB_STEP_SUMMARY` |
| `-t`, `--template` | - | Format JSON output using a Go template. Requires `--format json` |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Summarize the collected workflow activity by repository

```sh
gh runner-kit metrics repository [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Roll up the workflow rows to the repository level so that a single repository can be compared against the others in an organization-wide report. The totals are built from the normalized job records, so counts stay consistent with the per-workflow view. Percentiles like `WAIT P50` are not exposed at the repository level because they cannot be safely reconstructed from per-workflow data; only raw additive counts and derived rates are shown.

`FAIL` is the failure rate: `FAILED / DECIDED`. `RETRY` is the retry rate: `RETRIED / RUNS`.

Jobs that ran on GitHub-hosted runners are excluded.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### List the jobs behind the metrics

```sh
gh runner-kit metrics jobs [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--label LABEL]... [--runner PATTERN]... [--exclude-runner PATTERN]... [--kind all|self-hosted|github-hosted] [--limit N] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|ndjson|table|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

List every job the metrics were aggregated from, one row each, so a downstream tool can group them on an axis this extension does not report, such as the busy timeline of a single runner.

The rows come from the same collection and the same local job cache the other `metrics` subcommands use, so this issues no extra API request when it follows one of them over the same window.

`QUEUED`, `STARTED` and `COMPLETED` are the timestamps GitHub recorded; `WAIT` is the time between the first two and `DURATION` the time between the last two. A job that never started has no `STARTED`, no `COMPLETED` and no `DURATION`.

Unlike the aggregated reports the listing keeps the jobs that were skipped and the jobs that have not finished yet, so that it shows every job the workflow-run jobs endpoint returned, including the ones that never occupied a runner.

JSON and NDJSON expose `RunStartedAt` for the job's run attempt, or null when
its start is unavailable. `ExecutionStarted` is based on runner allocation, a
started non-skipped step or positive per-job usage. A cancelled job can have
start/end timestamps without ever occupying a runner.

`--kind self-hosted` also keeps the jobs whose runner could not be identified, the same way the other reports count them as fleet activity.

`--runner` selects the runner names to keep and `--exclude-runner` the ones to drop, the latter winning when a name matches both.

Hosted instance IDs are dropped from `RUNNER` only when the suffix matches `RunnerID`: `GitHub Actions 123` becomes `GitHub Actions`, and `ubuntu-latest-large-123` becomes `ubuntu-latest-large`. Listings, aggregation and `--runner` / `--exclude-runner` filters use these stable names. `RunnerID` remains available in job rows, step rows and run timelines. Self-hosted and unidentified runner names are left untouched.

The output is large: a busy organization produces hundreds of thousands of rows over the default window. Prefer `--format ndjson`, which writes one JSON object per line, and narrow it with `--label`, `--runner`, `--exclude-runner` or `--limit`. With `--format json` or `--format ndjson`, the collection warnings and the number of repositories that reached `--max-runs`, as `truncated_repos=N`, go to stderr.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--exclude-runner` | - | Drop the jobs that ran on this runner name, which accepts a `*` wildcard. Repeatable, and it wins over `--runner` |
| `--format` | `json` | `json`, `ndjson`, `table`, `markdown` or `md` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression. Requires an explicit `--format json` |
| `--kind` | `all` | Keep only the jobs of this runner kind: `{all\|self-hosted\|github-hosted}` |
| `--label` | all label sets | Keep only the jobs requesting this label. Repeatable, and a job must carry every one of them |
| `--limit` | `0` | Stop after this many rows, counted after the filters. `0` keeps every row |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--runner` | all runners | Keep only the jobs that ran on this runner name, which accepts a `*` wildcard. Repeatable, and a job matching any of them is kept |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `-t`, `--template` | - | Format JSON output using a Go template. Requires an explicit `--format json` |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Compare the demand for each label against the runners that carry it

```sh
gh runner-kit metrics label [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--include-unused] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Match the labels the jobs requested against the labels the registered runners carry, one label at a time.

`STATUS` is `orphan` when jobs asked for the label but no runner carries it, so those jobs cannot start until a runner picks the label up. Orphan rows are listed first.

Labels no job requested in the window are left out, because a large fleet carries many of them. Pass `--include-unused` to list them as `unused`, which usually points at a typo or at a label that outlived its workflow.

`RUNNERS` is the current inventory, because the API keeps no history of the labels a runner used to carry. Jobs that ran on GitHub-hosted runners are excluded.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--include-unused` | `false` | List the labels no job requested in the window |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Show how long each runs-on label set waited

```sh
gh runner-kit metrics queue [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Group the jobs by the `runs-on` label set they requested and report how long each set waited for a runner.

`RUNNERS` counts the registered runners that carry every label of the set, `PEAK` is the highest number of jobs of that set which ran at the same time, and `SATURATION` is `PEAK` divided by `RUNNERS`. A saturation above `1.00` combined with a high `WAIT P95` means the label set asked for more runners at once than it has, so adding capacity would cut the wait time. A low saturation with a high wait instead points at the jobs themselves, for example at `needs` dependencies or concurrency groups, because the wait time is measured from job creation and not from the moment the job became runnable.

Jobs that ran on GitHub-hosted runners are excluded.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Print several metrics reports from one collection

```sh
gh runner-kit metrics report [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--section SECTION]... [--group-by name|label|group] [--bucket DURATION] [--time-zone IANA_ZONE] [--label LABEL]... [--self-hosted-only] [--include-unused] [--target-wait DURATION] [--target-utilization RATIO] [--rate KEY=PRICE]... [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Collect the fleet once and print several of the other metrics reports from it, which is cheaper than running each of them on its own when API rate limits are a concern.

`--format markdown` writes each section under its own Markdown heading and
includes the same coverage footer as terminal output.

Pass `--section` one or more times to pick which reports to print, or leave it unset to get every section except `cost`, which needs one extra billable-usage request per run. Accepted sections: `summary`, `runner`, `queue`, `concurrency`, `label`, `workflow`, `repository`, `capacity`, `cost`.

`--group-by`, `--bucket`, `--time-zone`, `--label`, `--self-hosted-only`,
`--include-unused`, `--target-wait`, `--target-utilization` and `--rate` configure
their matching section the same way its own `metrics` command does; `--label`
only narrows the `concurrency` section, no other section accepts a label filter.
Optional `--time-zone` defaults to empty (window-start anchoring) and only changes
concurrency bucket alignment, not collection boundaries or other sections. For
example, `--bucket 24h --time-zone Asia/Tokyo` uses local calendar days with
clipped first and last buckets; widths above `24h` are rejected when a zone is set.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--bucket` | `1h` | Width of each concurrency section time bucket, such as `15m` |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--group-by` | `name` | Aggregate the runner section by this key: `{name\|label\|group}` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--include-unused` | `false` | List the label section's labels no job requested in the window |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--label` | all labels | Keep only the concurrency section jobs whose runs-on set carries this label (repeatable) |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--rate` | automatic SKU pricing | Override a per-minute USD price in the cost section as `SKU=PRICE` or `OS=PRICE`. Repeatable |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--section` | every section except `cost` | Print only this section: `{capacity\|concurrency\|cost\|label\|queue\|repository\|runner\|summary\|workflow}` (repeatable) |
| `--self-hosted-only` | `false` | Exclude the workflow section jobs that ran on GitHub-hosted runners |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `--target-utilization` | `0.7` | Highest share of the time a runner may be busy in the capacity section, greater than 0 and at most 1 |
| `--target-wait` | `1m0s` | Mean queue time the capacity section aims for, such as `60s` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--time-zone` | empty (window start) | Align concurrency buckets to local midnight in this IANA zone; requires `--bucket` at most `24h` |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Show per runner activity

```sh
gh runner-kit metrics runner [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--group-by name|label|group] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Break the fleet activity down per runner, per `runs-on` label set or per runner group.

Grouping by name gives every registered runner a row, including the ones that picked up no work at all, which is how idle and cordoned capacity becomes visible. Ephemeral runners get a fresh name on every job, so group them by label or by group instead.

Utilization divides the busy time of the row by the length of the aggregation window, and `STATUS` and `CORDONED` describe the runner right now rather than during the window. Jobs that ran on GitHub-hosted runners are excluded.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--group-by` | `name` | Aggregate the jobs by this key: `{name\|label\|group}` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### List workflow runs behind the metrics

```sh
gh runner-kit metrics runs [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|ndjson|table|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

List every workflow run returned by the collection, one row each. The command uses
the same run collection as the other metrics commands. It does not fetch per-run jobs
or usage. Historical run listings use the same one-hour cache as other metrics
commands; `--refresh` bypasses it and `--no-cache` disables it. It exposes
`CREATED` and `STARTED`; it
does not treat `UPDATED` as an authoritative completion time because GitHub may update
it after the run finished. Use `--format ndjson` to consume rows one at a time. Under
`--all-repos`, `--max-runs` applies independently to each repository.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | `json` | `json`, `ndjson`, `table`, `markdown` or `md` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--refresh` | `false` | Ignore cached run listings and fetch them again |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Inspect or filter a collected metrics snapshot without API requests

```sh
gh runner-kit metrics snapshot --input FILE [--since TIME] [--until TIME] [--output FILE]
```

Read a collected snapshot and print compact JSON metadata, including its version,
collection time, scope, contents, inventory, latest-job coverage, warnings and
run/job counts. Raw runs, attempts, jobs and usage stay in the snapshot instead
of stdout, avoiding JavaScript's single-string size limit for dashboard loading.

`--input` is required; `-` reads uncompressed JSON from stdin. All other options
are optional. `--since` and `--until` select runs by creation time in a
closed-open window within the original collection. Omitted boundaries use the
snapshot's start and end. All attempts, jobs and usage of selected runs remain,
including carried-over jobs outside the narrower window; inventory and coverage
warnings remain those of the original collection. IDs and durations retain
their exact integer values.

`--output` writes the resulting full snapshot atomically to a file and compresses
names ending in `.gz`. By default no snapshot file is written. `--output -` is
not allowed because stdout always carries metadata. The input is unchanged
unless explicitly named as the output. No GitHub requests are made.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--input` | required | Snapshot file, or `-` for uncompressed JSON on stdin |
| `--output` | none | Also write the full resulting snapshot to this file; `.gz` enables compression |
| `--since` | snapshot start | Inclusive creation-time boundary as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC |
| `--until` | snapshot end | Exclusive creation-time boundary as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC |

### Report how long each step of every job takes

```sh
gh runner-kit metrics steps [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--job PATTERN]... [--step PATTERN]... [--merge-matrix] [--label LABEL]... [--runner PATTERN]... [--exclude-runner PATTERN]... [--kind all|self-hosted|github-hosted] [--limit N] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|ndjson|table|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Report how long each step of every job takes across the collected runs.

Unlike `metrics jobs`, the default output is an aggregated table rather than JSON: one line per step of every job, keyed by workflow file, job name and step. A step whose name repeats inside the same job is suffixed with a space and `#N`, so the occurrences are not merged. A workflow name shared by several workflow files is followed by the file in parentheses. `RUNS` is how many jobs started the step and `PRESENCE` how many of the selected jobs that is, `SKIPPED` how many skipped it and `FAILURE` the share of the started steps that failed or timed out. `DUR P50`, `DUR P90` and `DUR MAX` describe the step duration, `SHARE` is the median fraction of the job duration the step took, and `OFFSET` the median time between the job start and the step start. The lines of a job are ordered by `OFFSET`, and a `REPO` column is added when the steps span several repositories.

`--format json` and `--format ndjson` instead write the steps unaggregated, one row each, with the identity of the job that ran them, so a downstream tool can build its own statistics. `StepOccurrence` is N for the Nth step of the job with that name, which tells a repeated step apart from one literally named like its `StepKey`. `--format ndjson` writes one row at a time and quotes the run and job IDs. With these formats, the collection warnings and the number of repositories that reached `--max-runs`, as `truncated_repos=N`, go to stderr.

The steps come from the same collection and the same local job cache as `metrics jobs`, so this issues no extra API request when it follows another `metrics` subcommand over the same window. GitHub only records step timestamps to the second. Live collection uses the latest attempt; `--input` also includes historical executions retained by `metrics collect --all-attempts`.

`--job` and `--step` keep the jobs and the steps whose name matches the pattern, where `*` stands for any sequence of characters, including a slash. A step filter does not change the `PRESENCE` denominator, which still counts every selected job.

`--merge-matrix` folds the variants of a matrix job, such as `test (ubuntu, 1.22)` and `test (macos, 1.22)`, into one job named `test`, shown with the number of variants as `test [x2]`. A job name is only folded when another job of the same workflow shares its prefix. It applies to the terminal and Markdown tables, not to JSON or NDJSON rows.

The output of a busy organization is large. To bound the API requests rather than the output, combine `--workflow` with `--max-runs`.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--exclude-runner` | - | Drop the jobs that ran on this runner name, which accepts a `*` wildcard. Repeatable, and it wins over `--runner` |
| `--format` | `table` | `json`, `ndjson`, `table`, `markdown` or `md` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression. Requires an explicit `--format json` |
| `--job` | all jobs | Keep only the jobs whose name matches this pattern, which accepts a `*` wildcard (repeatable) |
| `--kind` | `all` | Keep only the jobs of this runner kind: `{all\|self-hosted\|github-hosted}` |
| `--label` | all label sets | Keep only the jobs requesting this label. Repeatable, and a job must carry every one of them |
| `--limit` | `0` | Stop after this many rows with `--format json\|ndjson`, or this many table lines, which still aggregates every step. `0` keeps everything |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--merge-matrix` | `false` | Fold the variants of a matrix job into one job in the table |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--runner` | all runners | Keep only the jobs that ran on this runner name, which accepts a `*` wildcard. Repeatable, and a job matching any of them is kept |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `--step` | all steps | Keep only the steps whose name matches this pattern, which accepts a `*` wildcard (repeatable) |
| `-t`, `--template` | - | Format JSON output using a Go template. Requires an explicit `--format json` |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Show a self-hosted runner fleet overview

```sh
gh runner-kit metrics summary [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Summarize how the self-hosted runner fleet behaved over a time window.

The runner counts describe the fleet right now, because the API keeps no history of when each runner was online. Every job metric covers the window selected by `--days` or `--since` and excludes the jobs that ran on GitHub-hosted runners.

Wait time is measured from the moment a job was created until it started, so it also includes the time the job spent waiting on `needs` dependencies and concurrency groups. Utilization divides the total busy time by the window length multiplied by the number of registered runners, and the failure rate counts failed and timed out jobs against the jobs that produced a pass or fail outcome.

Skipped jobs never occupied a runner and are excluded, together with the label-less entries the jobs API returns for a skipped reusable workflow call. `metrics jobs` lists them.

The footer always states the window and the number of runs the report is based on.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Show the failure rate and the duration of each workflow

```sh
gh runner-kit metrics workflow [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--self-hosted-only] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Break the collected jobs down per workflow.

Workflows are grouped by their repository and workflow file, so two workflows that share a display name, whether they live in different repositories (common under `--all-repos`) or are different files in the same repository, are reported on separate rows. The `REPOSITORY` and `PATH` columns identify each row (a dash is shown when that metadata is unavailable).

The table exposes the raw counts behind the rates: `DECIDED` is the number of jobs that produced a pass or fail verdict, `FAILED` is how many of those failed or timed out, and `RETRIED` is how many runs were restarted at least once. `FAIL` is `FAILED / DECIDED`, and `RETRY` is `RETRIED / RUNS`. The API only exposes retry at the run level: a job list only ever covers a run's last attempt, so a job retried inside one attempt cannot be distinguished from one that ran once.

Unlike the other metrics reports this one includes the jobs that ran on GitHub-hosted runners, so that a workflow can be judged as a whole. Pass `--self-hosted-only` to narrow it down to the fleet, and `--workflow` to collect a single workflow file to begin with.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--self-hosted-only` | `false` | Exclude the jobs that ran on GitHub-hosted runners |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Show the per-repository workflow summary

```sh
gh runner-kit metrics repository [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] [--days N | --since TIME] [--until TIME] [--all-repos] [--include-repo PATTERN]... [--exclude-repo PATTERN]... [--branch BRANCH] [--event EVENT] [--workflow FILE] [--max-runs N] [--concurrency N] [--no-cache] [--refresh] [--input FILE] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Aggregate the collected workflow activity by repository.

The row groups every workflow in a repository into a single summary. `RUNS` counts the workflow runs used for the repository, `JOBS` counts the self-hosted jobs in that scope, `DECIDED` counts pass/fail verdicts, `FAILED` counts the jobs that failed or timed out, `RETRIED` counts runs restarted at least once, and `FAIL` / `RETRY` are the corresponding rates. Under `--all-repos` this is what makes a quiet repository visible next to one whose collection `--max-runs` cut short.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all-repos` | `false` | Collect the workflow runs of every repository in the organization |
| `--branch` | all branches | Keep only the workflow runs of this branch |
| `--concurrency` | `6` | Maximum parallel requests for run-list pages and per-run data |
| `--days` | `7` | Aggregate over N days ending at `--until` (now by default). Mutually exclusive with `--since` |
| `--event` | all events | Keep only the workflow runs triggered by this event |
| `--exclude-repo` | none | Drop the repositories matching this pattern, such as `octo/*` or `[HOST/]OWNER/REPO` (repeatable) |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `--include-repo` | all repositories | Keep only the repositories matching this pattern, such as `octo/*`, `owner/repo` or `[HOST/]OWNER/REPO` (repeatable) |
| `--input` | - | Read a snapshot `metrics collect` wrote instead of collecting from the API, `-` for stdin. Mutually exclusive with every collection flag |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--max-runs` | `300` | Stop after retrieving this many workflow runs from each repository. `0` retrieves every run |
| `--no-cache` | `false` | Do not read or write cached run listings or per-run metrics data |
| `--owner` | current repository owner | Select an organization by owner name |
| `--refresh` | `false` | Ignore cached run listings and per-run metrics data and fetch them again |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--since` | - | Aggregate since this time, as `YYYY-MM-DD` or RFC3339. Mutually exclusive with `--days` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |
| `--until` | now | Exclusive end as `YYYY-MM-DD` or RFC3339; dates without timezones use UTC. Cannot be combined with `--input` |
| `--workflow` | all workflows | Keep only the runs of this workflow file, such as `ci.yml` |

### Show the billing usage summary of an organization, user or enterprise

```sh
gh runner-kit billing summary [--repo [HOST/]OWNER/REPO | --owner OWNER | --user USER | --enterprise [HOST/]ENTERPRISE] \
  [--year YYYY] [--month M] [--day D] [--cost-center ID] [--product PRODUCT] [--sku SKU] \
  [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Show the billing usage summary: the gross, discount and net quantity and amount of each
product and SKU used in the period.

The account is taken from `--enterprise`, `--user` or `--owner`, or from the owner of
`--repo` or of the current repository. Only `--product` is summarized (default: `actions`;
pass an empty value for every product), optionally narrowed to one `--sku`. `--repo`
summarizes a single repository of the organization. The summary covers the current year
unless `--year`, `--month` or `--day` narrow it, and only the last 24 months are available.

This API is in public preview and may change. Reading organization usage requires
organization owner or billing manager access; enterprise usage requires enterprise owner
or billing manager access. Amounts are in USD and are not an invoice.

All options are optional. Table output is used by default; JSON output is the full API summary.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--cost-center` | - | Summarize a single cost center by ID (enterprise only) |
| `--day` | whole month | Summarize a single day, 1-31 |
| `--enterprise` | - | Select an enterprise using `[HOST/]ENTERPRISE`; mutually exclusive with `--owner`, `--user` and `--repo` |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--month` | whole year | Summarize a single month, 1-12 |
| `--owner` | current repository owner | Select an organization by owner name; mutually exclusive with `--user` |
| `--product` | `actions` | Summarize only this billing product; empty summarizes every product |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format; only that repository is summarized |
| `--sku` | every SKU | Summarize only this SKU, such as `actions_linux` |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--user` | - | Select a user account by name; mutually exclusive with `--repo` |
| `--year` | current year | Summarize a single year, with four digits |

### Show the settings of an organization runner group

```sh
gh runner-kit group view <group> [--repo [HOST/]OWNER/REPO | --owner OWNER] [--fields FIELD,...] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Show the settings of an organization runner group. The `<group>` argument is required and selects the runner group by name or by ID.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--fields` | all fields | Fields to display: `{DEFAULT\|ID\|INHERITED\|NAME\|PUBLIC_REPOSITORIES\|RESTRICTED_TO_WORKFLOWS\|VISIBILITY}` |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `-t`, `--template` | - | Format JSON output using a Go template |

### Uncordon self-hosted runners so they can receive new jobs again

```sh
gh runner-kit uncordon [--repo [HOST/]OWNER/REPO | --owner OWNER] [--type org|repo] (--id ID | --name NAME | --label LABEL | --all) [--label-prefix PREFIX] [--dryrun]
```

Uncordon reverses a previous cordon operation, restoring each runner's original runner group and/or custom labels based on the marker labels recorded by `cordon`. Runners whose original runner group could not be recorded are returned to the default runner group.

Runners are selected with `--id`, `--name`, `--label` or `--all`. Exactly one of them is required, and `--all` uncordons every currently cordoned runner.

Organization-level runners are targeted by default. Use `--type repo` to target the runners registered to a repository instead; passing `--repo` explicitly implies `--type repo`.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--all` | `false` | Select every currently cordoned runner |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--id` | - | Select the runner to uncordon by ID |
| `--label` | - | Select every runner that has this label |
| `--label-prefix` | `cordoned-` | Prefix that was applied to custom labels by the `label` strategy |
| `--name` | - | Select the runner to uncordon by name |
| `--owner` | current repository owner | Select an organization by owner name (for organization-level runners) |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `--type` | `org` (`repo` when `--repo` is given) | Runner type to target: `{org\|repo}` |

### Update the settings of an organization runner group

```sh
gh runner-kit group update <group> [--repo [HOST/]OWNER/REPO | --owner OWNER] (--name NAME | --visibility selected|all|private | --allows-public-repositories) [--dryrun] [--format json|markdown|md] [--jq EXPRESSION] [--template TEMPLATE]
```

Update the settings of an organization runner group. The `<group>` argument is required and selects the runner group by name or by ID.

Only the settings given on the command line are changed, and at least one of `--name`, `--visibility` and `--allows-public-repositories` is required.

Managing runner groups requires organization owner permission.

Options:

| Option | Default | Description |
| --- | --- | --- |
| `--allows-public-repositories` | unchanged | Let public repositories use the runner group |
| `-n`, `--dryrun` | `false` | Show what would be done without making any changes |
| `--format` | terminal table | `json`, `markdown` or `md` |
| `-q`, `--jq` | - | Filter JSON output using a jq expression |
| `--name` | unchanged | Rename the runner group |
| `--owner` | current repository owner | Select an organization by owner name |
| `-R`, `--repo` | current repository | Select a repository using the `[HOST/]OWNER/REPO` format |
| `-t`, `--template` | - | Format JSON output using a Go template |
| `--visibility` | unchanged | Which repositories can use the runner group: `{selected\|all\|private}` |

## Global Options

| Option | Default | Description |
| --- | --- | --- |
| `--http-timeout` | `30s` | Timeout for each GitHub API request |
| `-L`, `--log-level` | `info` | Set log level: `{debug\|info\|warn\|error}` |
| `--read-only` | `false` | Run in read-only mode (prevent write operations) |

## Development

```sh
go mod tidy
go build ./...
go test ./...
```
