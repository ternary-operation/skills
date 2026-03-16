---
name: gitlab-cli
description: >
  Use this skill whenever the user wants to interact with GitLab from the command line using the GitLab CLI (`glab`).
  Trigger this skill for ANY task involving glab commands — including authentication, managing issues, merge requests,
  CI/CD pipelines, repositories, releases, snippets, variables, runners, users, labels, milestones, SSH keys, GPG keys,
  tokens, and more. Also trigger when the user asks how to install glab, configure it for self-managed/dedicated instances,
  use it in CI/CD pipelines, or automate GitLab workflows from the terminal. If the user says "glab", "gitlab cli",
  "gitlab command line", or asks how to do anything GitLab-related from a terminal or shell script, use this skill.
---
 
# GitLab CLI (`glab`) Skill
 
`glab` is the official open-source GitLab CLI. It lets you manage GitLab resources directly from your terminal,
without switching to a browser.
 
**Command structure:** `glab <command> <subcommand> [flags]`
 
---
 
## Installation
 
| Platform | Method |
|---|---|
| macOS | `brew install glab` |
| Linux (snap) | `snap install glab` |
| Linux (script) | `curl -s "https://gitlab.com/gitlab-org/cli/-/raw/main/scripts/install.sh" \| sudo bash` |
| Windows (winget) | `winget install --id GitLab.GLAB` |
| Windows (scoop) | `scoop install glab` |
| Build from source | Clone repo, run `make build` |
 
Verify install: `glab version`
 
---
 
## Authentication
 
```bash
# Interactive login (recommended)
glab auth login
 
# Login with token directly
glab auth login --token <your-pat>
 
# Login for a self-managed instance
glab auth login --hostname gitlab.example.com
 
# Token via stdin
glab auth login --stdin < token.txt
 
# Check auth status
glab auth status
```
 
**Environment variables:**
- `GITLAB_TOKEN` — PAT or OAuth token for API requests
- `GITLAB_HOST` / `GL_HOST` — Override default host (`https://gitlab.com`)
- `GLAB_ENABLE_CI_AUTOLOGIN=true` — Auto-login in GitLab CI using `CI_JOB_TOKEN`
 
**Required token scopes:** `api`, `read_user`, `write_repository`
 
---
 
## Key Commands Reference
 
### Issues (`glab issue`)
```bash
glab issue list                         # List open issues
glab issue list --assignee @me          # Your assigned issues
glab issue list --label bug             # Filter by label
glab issue view 42                      # View issue #42
glab issue create                       # Interactive create
glab issue create -t "Title" -d "Body"  # Non-interactive create
glab issue update 42 --label "bug"      # Update issue
glab issue close 42                     # Close issue
glab issue reopen 42                    # Reopen issue
glab issue note 42 -m "comment"         # Add a comment
glab issue subscribe 42                 # Subscribe to notifications
```
 
### Merge Requests (`glab mr`)
```bash
glab mr list                            # List open MRs
glab mr list --author @me              # Your authored MRs
glab mr view 10                         # View MR #10
glab mr create                          # Interactive create
glab mr create -t "Title" -d "Body"     # Non-interactive
glab mr for 42                          # Create MR for issue #42
glab mr checkout 10                     # Check out MR branch
glab mr approve 10                      # Approve MR
glab mr revoke 10                       # Revoke approval
glab mr merge 10                        # Merge MR
glab mr close 10                        # Close MR
glab mr diff 10                         # Show diff
glab mr note 10 -m "comment"            # Add comment
glab mr todo 10                         # Add to your to-do list
```
 
### CI/CD Pipelines (`glab ci` / `glab pipeline` / `glab job`)
```bash
glab ci view                            # Interactive pipeline view
glab ci list                            # List pipelines
glab ci run                             # Run a pipeline
glab ci run -b main                     # Run on specific branch
glab ci status                          # Current branch pipeline status
glab ci retry                           # Retry failed jobs
glab ci cancel                          # Cancel running pipeline
glab ci lint                            # Lint .gitlab-ci.yml
glab ci trace                           # Stream job logs live
 
glab job list                           # List jobs for current pipeline
glab job trace <id>                     # Stream job log
 
glab pipeline list                      # List pipelines
glab pipeline delete <id>               # Delete a pipeline
```
 
### Repository (`glab repo`)
```bash
glab repo clone owner/repo              # Clone a repo
glab repo clone owner/repo --depth 1   # Shallow clone
glab repo view                          # View current repo info
glab repo list                          # List your repos
glab repo fork owner/repo               # Fork a repo
glab repo create                        # Create a new repo
glab repo archive owner/repo            # Archive repo
glab repo search "query"                # Search repositories
glab repo transfer owner/repo group     # Transfer repo
```
 
### Releases (`glab release`)
```bash
glab release list                       # List releases
glab release view v1.0.0                # View a release
glab release create v1.0.0              # Interactive create
glab release create v1.0.0 --name "v1" --notes "notes"
glab release upload v1.0.0 ./dist/*     # Upload release assets
glab release download v1.0.0            # Download assets
glab release delete v1.0.0              # Delete a release
```
 
### Variables (`glab variable`)
```bash
glab variable list                      # List CI/CD variables
glab variable get KEY                   # Get a variable value
glab variable set KEY value             # Set a variable
glab variable set KEY value --masked    # Masked variable
glab variable set KEY value --protected # Protected variable
glab variable delete KEY                # Delete a variable
```
 
### Configuration (`glab config`)
```bash
glab config set editor vim              # Set default editor
glab config set browser firefox         # Set default browser
glab config set --global editor vim     # Global config
glab config set --host gitlab.example.com editor vim  # Per-host
glab config get editor                  # Get config value
glab config list                        # List all config
```
 
### Other Useful Commands
```bash
# Auth
glab auth login / logout / status
 
# API — raw API calls
glab api /projects/:id/issues
 
# Aliases — create command shortcuts
glab alias set co "mr checkout"
glab alias list
 
# Snippets
glab snippet list
glab snippet create
glab snippet view <id>
 
# SSH Keys
glab ssh-key list
glab ssh-key add --key ~/.ssh/id_ed25519.pub --title "My Key"
glab ssh-key delete <id>
 
# GPG Keys
glab gpg-key list
glab gpg-key add --key ~/.gnupg/pubkey.asc
glab gpg-key delete <id>
 
# Labels
glab label list
glab label create --name "priority::high" --color "#FF0000"
glab label delete "priority::high"
 
# Milestones
glab milestone list
glab milestone create --title "v2.0" --due "2025-12-31"
 
# Runners
glab runner list
glab runner view <id>
 
# Users
glab user get username
 
# Tokens
glab token list
glab token create --name "mytoken" --scopes "api,read_user"
 
# Changelog
glab changelog generate --version v1.0.0
 
# Duo (AI)
glab duo ask "how do I squash commits?"
 
# Work Items
glab work-items list
 
# Check for updates
glab check-update
```
 
---
 
## Targeting Repos and Groups
 
By default, `glab` auto-detects the current repo from git remotes.
 
```bash
# Explicit repo (when outside a git directory or targeting another repo)
glab issue list --repo owner/project
glab issue list -R owner/project
 
# Target a group
glab issue list --group mygroup
 
# Target a specific host
glab issue list --host gitlab.example.com
```
 
---
 
## Self-Managed / Dedicated Instances
 
```bash
# Login to self-managed
glab auth login --hostname gitlab.example.com
 
# Set as default host for the current directory
glab config set host gitlab.example.com
 
# Use self-signed certs — add CA to system store, or:
export GIT_SSL_NO_VERIFY=true   # not recommended for production
```
 
---
 
## CI/CD Usage (in GitLab pipelines)
 
```yaml
# .gitlab-ci.yml example
my_job:
  script:
    - export GLAB_ENABLE_CI_AUTOLOGIN=true
    - glab release list -R $CI_PROJECT_PATH
```
 
Or use explicit job token auth:
```bash
glab auth login --job-token $CI_JOB_TOKEN --hostname $CI_SERVER_HOST --api-protocol $CI_SERVER_PROTOCOL
```
 
---
 
## Environment Variables Quick Reference
 
| Variable | Purpose |
|---|---|
| `GITLAB_TOKEN` | PAT for authentication |
| `GITLAB_HOST` / `GL_HOST` | Override GitLab host |
| `GLAB_CONFIG_DIR` | Override config directory |
| `GLAB_ENABLE_CI_AUTOLOGIN` | Auto-login in CI |
| `NO_PROMPT` | Disable all prompts (for scripts) |
| `NO_COLOR` | Disable colored output |
| `DEBUG` | Verbose logging |
| `GLAB_DEBUG_HTTP` | HTTP request/response logging |
 
---
 
## Common Workflows
 
### Open a bug from the terminal
```bash
glab issue create -t "Login button broken" -l "bug" -a @me
```
 
### Full MR workflow
```bash
git checkout -b fix/login-bug
# make changes...
git commit -am "fix: login button"
git push origin fix/login-bug
glab mr create -t "Fix login button" --fill   # --fill uses commit info
glab mr view --web                            # Open in browser to review
glab mr merge                                 # Merge when approved
```
 
### Watch a pipeline run
```bash
glab ci view          # Interactive TUI view
glab ci trace         # Stream logs of latest running job
```
 
### Bulk close issues
```bash
for id in 10 11 12; do glab issue close $id; done
```
 
---
 
## Useful Flags (global)
```
-R, --repo        Target a specific repo (owner/name)
-g, --group       Target a group
-h, --host        Override GitLab hostname
--output          Output format: text, json
--no-color        Disable color
-p, --paginate    Paginate results
```
 
---
 
## Further Reference
 
- Full docs: https://docs.gitlab.com/cli/
- All subcommands: `glab <command> --help`
- Source: https://gitlab.com/gitlab-org/cli
- Issue tracker: https://gitlab.com/gitlab-org/cli/-/issues