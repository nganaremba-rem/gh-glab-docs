# 🐙 `gh` & 🦊 `glab` — CLI Cheat Sheet (TLDR Style)

Quick, copy-paste reference for the **GitHub CLI** (`gh`) and the **GitLab CLI** (`glab`).
Every command below was verified against the actually-installed binaries.

| Tool | Command | Version (verified) | What it is |
|------|---------|--------------------|------------|
| GitHub CLI | `gh` | **2.94.0** (2026-06-11) | Work with GitHub from your terminal |
| GitLab CLI | `glab` | **1.102.0** | Work with GitLab from your terminal |

```bash
# Check your versions any time
gh --version
glab --version
```

> 💡 **TLDR reading guide:** each section = one command group. **What it does** in one line,
> then the handy subcommands, then real examples you can paste. Replace `OWNER/REPO`,
> `123`, etc. with your own values.

---

## 📑 Contents

- [Part 1 · GitHub CLI (`gh`)](#part-1--github-cli-gh)
  - [auth](#gh-auth) · [repo](#gh-repo) · [pr](#gh-pr) · [issue](#gh-issue) · [release](#gh-release)
  - [run](#gh-run) · [workflow](#gh-workflow) · [gist](#gh-gist) · [label](#gh-label)
  - [secret](#gh-secret) · [variable](#gh-variable) · [api](#gh-api) · [search](#gh-search)
  - [browse](#gh-browse) · [codespace](#gh-codespace) · [project](#gh-project) · [status](#gh-status)
  - [Other gh commands](#other-gh-commands)
- [Part 2 · GitLab CLI (`glab`)](#part-2--gitlab-cli-glab)
  - [auth](#glab-auth) · [repo](#glab-repo) · [mr](#glab-mr) · [issue](#glab-issue)
  - [ci](#glab-ci) · [release](#glab-release) · [label](#glab-label) · [milestone](#glab-milestone)
  - [snippet](#glab-snippet) · [variable](#glab-variable) · [api](#glab-api) · [schedule](#glab-schedule)
  - [token](#glab-token) · [Other glab commands](#other-glab-commands)
- [Part 3 · `gh` ↔ `glab` translation table](#part-3--gh--glab-translation-table)

---

# Part 1 · GitHub CLI (`gh`)

## `gh auth`
**What it does:** log in/out and manage credentials for GitHub.

| Subcommand | Purpose |
|------------|---------|
| `login` | Log in to a GitHub account |
| `logout` | Log out |
| `status` | Show who you're logged in as |
| `refresh` | Refresh / add token scopes |
| `setup-git` | Configure git to use `gh` for auth |
| `token` | Print the current auth token |

```bash
gh auth login                      # interactive login (browser or token)
gh auth status                     # am I logged in? which scopes?
gh auth refresh -s project,repo    # add extra OAuth scopes
gh auth setup-git                  # use gh as the git credential helper
```

## `gh repo`
**What it does:** create, clone, fork, view, and manage repositories.

| Subcommand | Purpose |
|------------|---------|
| `create` / `clone` / `fork` | Make, copy, or fork a repo |
| `view` / `list` | Inspect a repo or list your repos |
| `edit` | Change settings (description, visibility, topics) |
| `set-default` | Pick the default repo for this directory |
| `sync` / `rename` / `delete` / `archive` | Maintenance |

```bash
gh repo create my-app --public --clone   # new repo + clone locally
gh repo clone cli/cli                     # clone OWNER/REPO
gh repo view --web                        # open current repo in browser
gh repo list OWNER --limit 50             # list someone's repos
gh repo fork --clone                      # fork current repo and clone it
```

## `gh pr`
**What it does:** create, review, and merge pull requests.

| Subcommand | Purpose |
|------------|---------|
| `create` / `list` / `status` | Open, list, or see your PRs |
| `checkout` (alias `gh co`) | Check out a PR branch locally |
| `view` / `diff` / `checks` | Inspect a PR and its CI |
| `review` / `comment` | Approve / request changes / comment |
| `merge` / `ready` / `close` / `reopen` | Move a PR along |

```bash
gh pr create --fill                       # PR from current branch, auto title/body
gh pr list --state open --label bug       # list open PRs labelled "bug"
gh pr checkout 123                         # check out PR #123 locally
gh pr view 123 --web                       # open PR in browser
gh pr review 123 --approve                 # approve
gh pr merge 123 --squash --delete-branch   # squash-merge and clean up
```

## `gh issue`
**What it does:** manage issues.

| Subcommand | Purpose |
|------------|---------|
| `create` / `list` / `status` | Open, list, or see your issues |
| `view` / `comment` / `edit` | Inspect or update |
| `close` / `reopen` / `pin` / `transfer` | Lifecycle actions |
| `develop` | Create a linked branch for an issue |

```bash
gh issue create --label bug --title "Crash on save"   # new issue
gh issue list --assignee @me --state open             # my open issues
gh issue view 123 --comments                          # read issue + comments
gh issue comment 123 --body "On it 👍"                 # add a comment
gh issue close 123                                    # close it
```

## `gh release`
**What it does:** publish and download releases.

| Subcommand | Purpose |
|------------|---------|
| `create` / `edit` / `delete` | Manage a release |
| `list` / `view` | Browse releases |
| `upload` / `download` / `delete-asset` | Manage attached assets |
| `verify` | Verify a release attestation |

```bash
gh release create v1.0.0 --generate-notes        # release with auto changelog
gh release create v1.0.0 ./dist/*.tar.gz         # release + upload assets
gh release list                                  # list releases
gh release download v1.0.0                       # grab all assets
gh release view v1.0.0                           # show release details
```

## `gh run`
**What it does:** view and control GitHub Actions workflow runs.

| Subcommand | Purpose |
|------------|---------|
| `list` / `view` | Browse runs and their logs |
| `watch` | Live-follow a run until it finishes |
| `rerun` / `cancel` / `delete` | Control a run |
| `download` | Download run artifacts |

```bash
gh run list --limit 10                 # recent runs
gh run watch                           # live-watch the latest run
gh run view 1234567 --log              # full logs of a run
gh run rerun 1234567 --failed          # rerun only failed jobs
gh run download 1234567                 # download artifacts
```

## `gh workflow`
**What it does:** list, enable/disable, and trigger workflows.

```bash
gh workflow list                              # all workflows
gh workflow view deploy.yml                    # details of one workflow
gh workflow run deploy.yml --ref main          # trigger a workflow_dispatch
gh workflow run deploy.yml -f env=prod         # pass an input
gh workflow disable deploy.yml                 # turn a workflow off
```

## `gh gist`
**What it does:** share quick code snippets as gists.

```bash
gh gist create script.sh --public          # public gist from a file
gh gist create -                            # gist from stdin (paste, Ctrl-D)
gh gist list                                # your gists
gh gist view <gist-id>                      # show a gist
gh gist edit <gist-id>                      # edit it in your $EDITOR
```

## `gh label`
**What it does:** manage repo labels.

```bash
gh label list                                   # list labels
gh label create urgent --color E11D21 --description "Drop everything"
gh label edit bug --color FF0000                # recolor a label
gh label clone OWNER/REPO                        # copy labels from another repo
```

## `gh secret`
**What it does:** set encrypted secrets for Actions / Codespaces / Dependabot.

```bash
gh secret set API_TOKEN                        # prompts for the value (hidden)
gh secret set API_TOKEN --body "$TOKEN"        # set from a variable
gh secret set API_TOKEN --env production       # environment-scoped secret
gh secret list                                 # list secret names
gh secret delete API_TOKEN                      # remove it
```

## `gh variable`
**What it does:** set plaintext (non-secret) Actions/Dependabot variables.

```bash
gh variable set REGION --body "us-east-1"     # create/update a variable
gh variable list                               # list variables
gh variable get REGION                         # read one value
gh variable delete REGION                       # remove it
```

## `gh api`
**What it does:** make authenticated REST or GraphQL API calls (the power tool).

```bash
gh api /user                                          # who am I (REST)
gh api repos/{owner}/{repo}/issues --paginate          # all issues, auto-paged
gh api -X POST repos/{owner}/{repo}/issues \
  -f title="Bug" -f body="Details"                     # create an issue via API
gh api graphql -f query='{ viewer { login } }'         # GraphQL query
```
> `{owner}`/`{repo}`/`{branch}` are auto-filled from the current repo.

## `gh search`
**What it does:** search across all of GitHub.

```bash
gh search repos cli --language go --limit 20      # find Go repos matching "cli"
gh search issues "memory leak" --state open       # search issues
gh search prs --author @me --state merged          # your merged PRs
gh search code "func main" --language go           # search code
```
> To exclude a qualifier, use `--`: `gh search issues -- "query -label:bug"`.

## `gh browse`
**What it does:** jump from terminal to the right web page.

```bash
gh browse                       # open the repo home page
gh browse 123                   # open issue/PR #123
gh browse src/main.go           # open a file on the web
gh browse --settings            # open repo settings
gh browse -n src/main.go        # just print the URL (don't open)
```

## `gh codespace`
**What it does:** create and connect to cloud dev environments (alias `gh cs`).

```bash
gh codespace create -R OWNER/REPO       # create a codespace
gh codespace list                       # your codespaces
gh codespace code                       # open one in VS Code
gh codespace ssh                        # SSH into one
gh codespace stop                       # stop a running codespace
```

## `gh project`
**What it does:** work with GitHub Projects (boards). Needs the `project` token scope.

```bash
gh project list --owner OWNER                       # list projects
gh project view 5 --owner OWNER --web               # open project #5
gh project item-add 5 --owner OWNER --url <issue>   # add an issue/PR to a board
gh project item-create 5 --owner OWNER --title "Idea"
```

## `gh status`
**What it does:** a personal dashboard across all your repos.

```bash
gh status                       # assigned issues/PRs, mentions, review requests
gh status -o my-org             # limit to one org
gh status -e cli/cli            # exclude a noisy repo
```

### Other `gh` commands
| Command | What it does |
|---------|--------------|
| `gh alias` | Create shortcuts, e.g. `gh alias set prc 'pr create'` |
| `gh config` | Get/set gh settings, e.g. `gh config set editor vim` |
| `gh extension` | Install community commands: `gh extension install owner/gh-foo` |
| `gh ssh-key` / `gh gpg-key` | Add/list/delete your account SSH & GPG keys |
| `gh cache` | List/delete Actions caches: `gh cache delete --all` |
| `gh org` | `gh org list` — orgs you belong to |
| `gh attestation` | Verify artifact build provenance |
| `gh completion` | Shell completions: `gh completion -s zsh` |

---

# Part 2 · GitLab CLI (`glab`)

> 🔧 Most `glab` commands accept `-R OWNER/REPO` (or `--repo`) to target a specific
> project instead of the current directory's repo.

## `glab auth`
**What it does:** authenticate `glab` with a GitLab instance (gitlab.com or self-managed).

| Subcommand | Purpose |
|------------|---------|
| `login` / `logout` | Sign in / out |
| `status` | Show auth status |
| `configure-docker` | Use glab as a Docker credential helper |

```bash
glab auth login                                   # interactive login
glab auth login --hostname gitlab.example.com     # self-managed instance
glab auth status                                  # check current auth
```

## `glab repo`
**What it does:** create, clone, fork, view, and manage GitLab projects.

| Subcommand | Purpose |
|------------|---------|
| `create` / `clone` / `fork` | Make, copy, or fork a project |
| `view` / `list` / `search` | Inspect or find projects |
| `update` / `transfer` / `delete` | Maintenance |
| `members` | Manage project members |
| `mirror` / `contributors` | Mirroring & contributor list |

```bash
glab repo create my-app --public          # new project
glab repo clone group/project             # clone by path
glab repo clone -g my-group               # clone every repo in a group
glab repo view --web                      # open current project in browser
glab repo fork group/project --clone      # fork and clone
```

## `glab mr`
**What it does:** GitLab's pull requests — **merge requests**. Create, review, merge.

| Subcommand | Purpose |
|------------|---------|
| `create` / `list` / `view` | Open, list, inspect MRs |
| `checkout` / `diff` | Check out branch / view changes |
| `approve` / `revoke` / `note` | Review actions & comments |
| `merge` / `rebase` / `close` / `reopen` | Move the MR along |
| `for` | Create an MR for an existing issue |

```bash
glab mr create --fill                        # MR from current branch, auto-filled
glab mr list --assignee=@me                  # my MRs
glab mr checkout 42                          # check out MR !42 locally
glab mr view 42                              # show MR details
glab mr approve 42                           # approve
glab mr merge 42 --squash --remove-source-branch
```

## `glab issue`
**What it does:** manage GitLab issues.

| Subcommand | Purpose |
|------------|---------|
| `create` / `list` / `view` | Open, list, inspect |
| `note` / `update` | Comment / edit |
| `close` / `reopen` / `delete` | Lifecycle |
| `board` | Work with issue boards |

```bash
glab issue create --title "Bug" --label bug      # new issue
glab issue list --assignee=@me                   # my issues
glab issue view 7 --comments                     # read issue + notes
glab issue note 7 --message "Looking into it"    # comment
glab issue close 7                               # close it
```

## `glab ci`
**What it does:** work with GitLab CI/CD pipelines and jobs (the heart of GitLab).

| Subcommand | Purpose |
|------------|---------|
| `run` / `status` / `list` / `get` | Trigger and inspect pipelines |
| `view` | Interactive TUI: run, retry, cancel jobs |
| `trace` | Stream a job's log live |
| `lint` | Validate `.gitlab-ci.yml` |
| `retry` / `cancel` / `trigger` | Job control |
| `artifact` | Download artifacts |

```bash
glab ci lint                          # is my .gitlab-ci.yml valid?
glab ci run                           # start a new pipeline on current branch
glab ci status                        # status of the latest pipeline
glab ci view                          # interactive pipeline/jobs viewer
glab ci trace                         # live-tail a running job's log
glab ci artifact main build-job       # download artifacts from a job
```

## `glab release`
**What it does:** create and manage GitLab releases.

```bash
glab release create v1.0.0 --notes "First release"   # create a release
glab release create v1.0.0 ./dist/*                  # release + upload assets
glab release list                                    # list releases
glab release download v1.0.0                         # download assets
glab release view v1.0.0                             # show details
```

## `glab label`
**What it does:** manage project/group labels.

```bash
glab label list                                  # list labels
glab label create --name urgent --color "#FF0000" --description "ASAP"
glab label get <label-id>                        # one label by ID
glab label delete urgent                          # remove it
```

## `glab milestone`
**What it does:** manage project or group milestones.

```bash
glab milestone list                              # list milestones
glab milestone create --title "v2.0" --description "Q3 goals"
glab milestone get 5                             # show milestone #5
glab milestone edit 5 --state close              # close it
```

## `glab snippet`
**What it does:** create and manage code snippets.

```bash
glab snippet create -t "Helper" helper.sh        # snippet from a file
glab snippet create -t "Note" -f notes.txt       # reads from stdin if piped
glab snippet create -t "Quick" --private script.py
```

## `glab variable`
**What it does:** manage CI/CD variables for a project or group.

```bash
glab variable set TOKEN "s3cr3t"                 # create a variable
glab variable set TOKEN "s3cr3t" --masked        # mask it in job logs
glab variable list                               # list variables
glab variable get TOKEN                          # read one
glab variable update TOKEN "new-value"           # update
glab variable delete TOKEN                        # remove
```

## `glab api`
**What it does:** make authenticated GitLab REST/GraphQL API requests.

```bash
glab api user                                            # current user
glab api projects/:id/issues --paginate                   # all issues, auto-paged
glab api -X POST projects/:id/issues -f title="Bug"       # create via API
glab api groups/:id/projects                              # list a group's projects
```
> `:id`, `:fullpath`, etc. placeholders resolve from the current project.

## `glab schedule`
**What it does:** manage CI/CD pipeline schedules (cron-like runs).

```bash
glab schedule list                               # list schedules
glab schedule create --cron "0 2 * * *" --description "Nightly" --ref main
glab schedule run 10                             # run schedule #10 now
glab schedule delete 10                           # delete it
```

## `glab token`
**What it does:** create and manage personal / project / group access tokens.

```bash
glab token create my-token --scope api,read_repository   # create a token
glab token list                                          # list tokens
glab token rotate my-token                               # rotate (new value)
glab token revoke my-token                               # revoke
```

### Other `glab` commands
| Command | What it does |
|---------|--------------|
| `glab alias` | Shortcuts: `glab alias set mrc 'mr create'` |
| `glab config` | Get/set glab settings: `glab config set editor vim` |
| `glab changelog generate` | Build a changelog from commit history |
| `glab incident` | Manage GitLab incidents (close/list/note/view) |
| `glab ssh-key` / `glab gpg-key` | Add/list/delete your account keys |
| `glab user events` | View a user's activity |
| `glab todo list` | Your GitLab to-do list (`todo done <id>` to clear) |
| `glab snippet` / `glab deploy-key` | Snippets & per-project deploy keys |
| `glab cluster` | Manage GitLab Agents for Kubernetes |
| `glab stack` | Stacked diffs / merge requests *(experimental)* |
| `glab search semantic` | Natural-language code search *(beta)* |
| `glab completion` | Shell completions: `glab completion -s zsh` |

---

# Part 3 · `gh` ↔ `glab` translation table

Same idea, different platform. GitHub "pull requests" are GitLab "merge requests".

| Task | GitHub (`gh`) | GitLab (`glab`) |
|------|---------------|-----------------|
| Log in | `gh auth login` | `glab auth login` |
| Clone a repo | `gh repo clone OWNER/REPO` | `glab repo clone group/project` |
| Create a repo | `gh repo create` | `glab repo create` |
| Open in browser | `gh repo view --web` | `glab repo view --web` |
| **Pull / Merge requests** | `gh pr ...` | `glab mr ...` |
| Create PR/MR | `gh pr create --fill` | `glab mr create --fill` |
| Check out PR/MR | `gh pr checkout 123` | `glab mr checkout 123` |
| Merge PR/MR | `gh pr merge 123 --squash` | `glab mr merge 123 --squash` |
| Issues | `gh issue create` | `glab issue create` |
| CI: watch a run | `gh run watch` | `glab ci trace` / `glab ci view` |
| CI: trigger | `gh workflow run` | `glab ci run` |
| Releases | `gh release create v1.0.0` | `glab release create v1.0.0` |
| Secrets / variables | `gh secret set` / `gh variable set` | `glab variable set [--masked]` |
| Raw API call | `gh api /user` | `glab api user` |
| Labels | `gh label create` | `glab label create` |
| Shell completion | `gh completion -s zsh` | `glab completion -s zsh` |

---

### 📚 Learn more
- `gh <command> --help` and `glab <command> --help` for full flags on any command.
- GitHub CLI manual: <https://cli.github.com/manual>
- GitLab CLI docs: <https://gitlab.com/gitlab-org/cli>

*Generated against `gh` 2.94.0 and `glab` 1.102.0 — every command verified via `--help`.*
