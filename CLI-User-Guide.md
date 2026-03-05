# track CLI — User Guide

`track` is a unified command-line interface for interacting with issue trackers and knowledge bases. It supports **YouTrack**, **Jira**, **GitHub**, and **GitLab** backends through a single consistent command surface.

---

## Installation

```bash
# Build from source
git clone https://github.com/OrekGames/track-cli.git
cd track-cli
cargo install --path crates/track
```

---

## Configuration

### Config file locations

| Priority | Location |
|----------|----------|
| 1 (lowest) | Defaults |
| 2 | `~/.config/track/config.toml` (global) |
| 3 | `.track.toml` in current directory (project) |
| 4 | Environment variables |
| 5 (highest) | CLI flags (`--url`, `--token`, `--backend`) |

### Initialise a project config

```bash
track init --url https://example.youtrack.cloud --token perm-YOUR_TOKEN --project PROJ
track init --backend jira --url https://acme.atlassian.net --email user@acme.com --token ATATT...
track init --backend github --token ghp_... --owner MyOrg --repo my-repo
track init --backend gitlab --token glpat-... --url https://gitlab.com/api/v4 --project-id 12345
```

### Config file reference

```toml
default_project = "PROJ"

[youtrack]
url   = "https://example.youtrack.cloud"
token = "perm-..."

[jira]
url   = "https://acme.atlassian.net"
email = "user@acme.com"
token = "ATATT..."

[github]
token = "ghp_..."
owner = "MyOrg"
repo  = "my-repo"
# api_url = "https://api.github.com"   # optional override

[gitlab]
token      = "glpat-..."
url        = "https://gitlab.com/api/v4"
project_id = "12345"
```

### Environment variables

| Variable | Purpose |
|----------|---------|
| `TRACKER_URL` | Generic tracker URL |
| `TRACKER_TOKEN` | Generic token |
| `TRACKER_BACKEND` | Default backend |
| `YOUTRACK_URL` / `YOUTRACK_TOKEN` | YouTrack-specific |
| `JIRA_URL` / `JIRA_EMAIL` / `JIRA_TOKEN` | Jira-specific |
| `GITHUB_TOKEN` / `GITHUB_OWNER` / `GITHUB_REPO` | GitHub-specific |
| `GITLAB_TOKEN` / `GITLAB_URL` / `GITLAB_PROJECT_ID` | GitLab-specific |

---

## Global flags

```
-b, --backend <youtrack|jira|github|gitlab|gh|gl>
-o, --format  <text|json>       default: text
    --config  <PATH>            path to config file
    --url     <URL>             override tracker URL
    --token   <TOKEN>           override auth token
```

---

## Issue commands

| Full command | Alias | Description |
|---|---|---|
| `track issue get <ID>` | `track i g <ID>` or `track <ID>` | Get an issue |
| `track issue search <QUERY>` | `track i s <Q>` | Search issues |
| `track issue create -p PROJ -s "Title"` | `track i c ...` | Create an issue |
| `track issue update <ID> [flags]` | `track i u <ID>` | Update an issue |
| `track issue delete <ID>` | `track i d <ID>` | Delete an issue |
| `track issue comment <ID> -m "text"` | `track i cm <ID>` | Add a comment |
| `track issue comments <ID>` | `track i cms <ID>` | List comments |
| `track issue link <FROM> <TO> -t <type>` | `track i lk ...` | Link issues |

### Get an issue

```bash
track PROJ-42           # bare shortcut
track issue get PROJ-42
track issue get PROJ-42 --full    # include description + links
track -o json issue get PROJ-42   # JSON output
```

### Search issues

```bash
# YouTrack query language
track i s "project: PROJ #Unresolved"
track i s "assignee: me" --limit 20 --skip 0

# Jira (JQL)
track -b jira i s "project = PROJ AND status = Open"

# GitHub
track -b github i s "is:open label:bug"

# GitLab
track -b gitlab i s "state=opened labels=bug"

# Fetch all pages automatically
track i s "project: PROJ #Unresolved" --all
```

### Create an issue

```bash
track issue create -p PROJ -s "Bug: login fails"
track issue create -p PROJ -s "Title" -d "Description" --tag bug --tag high-priority
track issue create -p PROJ -s "Title" --field "Priority=High" --field "Type=Bug"

# Create with a parent (subtask)
track issue create -p PROJ -s "Child task" --parent PROJ-10
track -b jira issue create -p PROJ -s "Subtask" --parent PROJ-10
track -b github issue create -p owner/repo -s "Sub-issue" --parent 5
track -b gitlab issue create -p mygroup/myproject -s "Task" --parent 3
```

### Update an issue

```bash
track issue update PROJ-42 --summary "New title"
track issue update PROJ-42 --state "In Progress"
track issue update PROJ-42 --description "Updated desc"
track issue update PROJ-42 --state closed        # GitHub: close instead of delete

# Re-parent an issue
track issue update PROJ-42 --parent PROJ-10
```

### Link issues

```bash
# General links
track issue link PROJ-1 PROJ-2 -t relates     # Relates to
track issue link PROJ-1 PROJ-2 -t depends     # Depends on
track issue link PROJ-1 PROJ-2 -t duplicates  # Duplicates

# Parent-child / subtask links (works across all backends)
track issue link CHILD PARENT -t subtask       # Set CHILD as subtask of PARENT
track issue link PARENT CHILD -t parent        # Set PARENT as parent of CHILD
```

Each backend handles subtask/parent links natively:
- **YouTrack**: Uses subtask issue links
- **Jira**: Sets the `parent` field (requires compatible issue types, e.g. Epic → Task)
- **GitHub**: Uses the Sub-Issues API
- **GitLab**: Uses the GraphQL work item hierarchy API (parent must be Issue type, child must be Task type)

---

## Project commands

```bash
track project list                    # List all projects
track project get PROJ                # Get project details
track project fields PROJ             # List custom field definitions
track project create -n "Name" -s SHORT  # Create project (YouTrack/Jira only)
```

---

## Article / Knowledge Base commands

Supported backends: **YouTrack** (articles), **Jira** (Confluence), **GitHub** (wiki pages).

```bash
track article list [-p PROJECT]           # List articles
track article list --all                  # Fetch all pages
track article get <ID>                    # Get an article
track article search <QUERY>              # Search articles
track article create -p PROJ -s "Title" --content "Markdown body"
track article update <ID> -s "New title" --content "Updated body"
track article delete <ID>                 # Delete an article
track article move <ID> --parent <PARENT> # Move article
track article comments <ID>               # List article comments
track article comment <ID> -m "text"      # Add comment (YouTrack only)
track article tree [-p PROJECT]           # Show article tree
```

### GitHub Wiki

When using the GitHub backend, articles map to GitHub Wiki pages. The wiki is cloned locally to `~/.cache/track/wikis/<owner>/<repo>/` and synced on each operation.

Slug is derived automatically from the article title (lowercase, spaces to hyphens).

---

## Tags / Labels commands

```bash
track tags list                         # List all tags/labels
track tags create <NAME> --tag-color "#ff0000" -d "Description"
track tags update <NAME> --tag-color "#00ff00"
track tags delete <NAME>
```

---

## Cache commands

The cache stores issue context locally to reduce API calls during AI coding sessions.

```bash
track cache status              # Show cache age and hit counts
track cache refresh             # Refresh cache for current project
track cache refresh --if-stale  # Only refresh if older than threshold
```

---

## Context / AI helper commands

```bash
track context                   # Dump current project context (for AI)
track context --full            # Include issue descriptions
```

---

## Pagination

All search and list commands support:

```
--limit <N>   Number of results (default: 20)
--skip  <N>   Results to skip (default: 0)
--all         Fetch all results automatically (conflicts with --limit/--skip)
```

When a full page is returned and more results exist, `track` prints a hint to stderr:

```
i 20 results shown — use --limit / --skip to paginate, or --all to fetch everything.
```

---

## Output formats

All commands support `--format text` (default, human-readable) and `--format json` (machine-readable, suitable for piping to `jq`).

```bash
track -o json issue search "is:open" | jq '.[].summary'
track -o json project list | jq '.[].short_name'
```

---

## Shell completions

```bash
track completions bash  > ~/.bash_completion.d/track
track completions zsh   > ~/.zsh/completions/_track
track completions fish  > ~/.config/fish/completions/track.fish
```

---

## Connection test

```bash
track config test       # Test backend connectivity
track config get        # Show resolved config values
track config keys       # List all config keys
```

---

## Backend capabilities

| Feature | YouTrack | Jira | GitHub | GitLab |
|---------|----------|------|--------|--------|
| Issues (CRUD) | Yes | Yes | Yes | Yes |
| Issue links | Yes | Yes | No (reference via #N) | Yes |
| Subtasks / Parent | Yes (link) | Yes (parent field) | Yes (sub-issues API) | Yes (GraphQL API) |
| Delete issue | Yes | Yes | No (close only) | Yes |
| Comments | Yes | Yes | Yes | Yes |
| Tags / Labels | Yes | Yes | Yes | Yes |
| Projects | Yes | Yes | repos | Yes |
| Create project | Yes | No | No | No |
| Knowledge base | Yes (articles) | Yes (Confluence) | Yes (wiki) | No |
| Custom fields | Yes | Yes | simulated | simulated |

### Backend-specific notes

- **YouTrack**: Bearer token auth. Uses `$type` discriminators for polymorphic JSON. POST for updates. Subtasks via issue links.
- **Jira**: Basic Auth (email + API token). Uses ADF (Atlassian Document Format) for rich text. Parent-child requires compatible types (e.g. Epic as parent of Task). JQL for search. Knowledge base via Confluence API (uses numeric page/space IDs).
- **GitHub**: Bearer token auth. Repository-scoped (owner/repo). Issues use numeric IDs. Cannot delete issues (close instead). No general issue links. Subtasks via Sub-Issues REST API. Wiki pages for knowledge base.
- **GitLab**: Private token auth. Project-scoped (project_id). Issues use IID with `#` prefix (e.g. `#42`). PUT for updates. Subtasks via GraphQL work item hierarchy (parent = Issue type, child = Task type). Notes = comments.

---

## Tips for AI coding sessions

1. Run `track context` at session start to load project context.
2. Use `track -o json` for structured output that AI can parse reliably.
3. Use `track cache refresh --if-stale` to avoid redundant API calls.
4. Issue IDs are always `PROJECT-NUMBER` (e.g. `DEMO-42`) for YouTrack/Jira; `NUMBER` for GitHub; `#NUMBER` for GitLab.
5. Use `--parent` on `issue create` or `issue update` to set parent-child relationships across all backends.
6. Use `issue link -t subtask` or `issue link -t parent` for post-creation parent-child changes.