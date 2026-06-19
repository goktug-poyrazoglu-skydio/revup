# Scripts

Utility scripts for working with and analyzing revup usage in a repository.

## Prerequisites

- [GitHub CLI](https://cli.github.com/) (`gh`) for exporting pull request data
- Python 3.8+
- `python-dateutil` (`pip install python-dateutil`)

## `analyze_prs.py`

Analyzes how many merged pull requests in a repository were created with revup, and ranks contributors by PR count.

Revup branches include `/revup/` in the branch name (`headRefName`), which this script uses to detect revup PRs.

### Usage

1. Export merged PRs from GitHub (set `--limit` higher than your total merged PR count):

```sh
gh pr list --state merged \
  --json author --json headRefName --json mergedAt --json number \
  --limit 20000 > pr_list.json
```

2. Run the analysis:

```sh
python3 scripts/analyze_prs.py --filename pr_list.json
```

### Options

| Flag | Description |
|------|-------------|
| `--filename` | Path to the JSON file from `gh pr list` (required) |
| `--limit_date` | Only include PRs merged within the date window |
| `--date-months` | Months to look back when `--limit_date` is set (default: 3) |
| `--num-users` | Number of contributors to show in the ranking (default: 15) |
| `--sort-by-revup` | Sort contributors by revup PR count instead of total PR count |

### Examples

Limit analysis to the last 6 months:

```sh
python3 scripts/analyze_prs.py --filename pr_list.json --limit_date --date-months 6
```

Show the top 10 contributors ranked by revup PRs:

```sh
python3 scripts/analyze_prs.py --filename pr_list.json --num-users 10 --sort-by-revup
```
