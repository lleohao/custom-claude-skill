---
name: GitHub CLI
description: Manage GitHub repositories, issues, pull requests, releases, and workflows using the gh CLI
dependencies: gh>=2.0.0

# GitHub CLI Helper

A skill for interacting with GitHub using the `gh` CLI tool.

## Quick Reference

### Repository Operations
| Task | Command |
|------|---------|
| Clone repo | `gh repo clone owner/repo` |
| Fork repo | `gh repo fork owner/repo` |
| View repo | `gh repo view owner/repo` |
| Create repo | `gh repo create my-repo --public --clone` |

### Issues
| Task | Command |
|------|---------|
| List issues | `gh issue list` |
| Create issue | `gh issue create --title "Bug" --body "..."` |
| View issue | `gh issue view 123` |
| Close issue | `gh issue close 123` |

### Pull Requests
| Task | Command |
|------|---------|
| List PRs | `gh pr list` |
| View PR | `gh pr view 123` |
| Checkout PR | `gh pr checkout 123` |
| Create PR | `gh pr create --title "feat: ..." --body "..."` |
| Merge PR | `gh pr merge 123 --squash --delete-branch` |

### Releases
| Task | Command |
|------|---------|
| List releases | `gh release list` |
| Create release | `gh release create v1.0.0 --title "v1.0.0"` |
| Download asset | `gh release download v1.0.0 -p "*.zip"` |

### Workflows
| Task | Command |
|------|---------|
| List runs | `gh run list` |
| View run | `gh run view 12345` |
| Rerun job | `gh run rerun 12345` |
| Watch run | `gh run watch 12345` |

### Search
| Task | Command |
|------|---------|
| Search repos | `gh search repos javascript --limit 10` |
| Search issues | `gh search issues "bug" --repo owner/repo` |

### API Calls
```bash
# REST API
gh api repos/:owner/:repo/issues --method POST --field title="Bug" --field body="..."

# GraphQL API
gh api graphql -f query='{ viewer { login } }'
```

## Common Flags
- `--web`: Open in browser
- `-q`: Quiet output (JSON)
- `--jq`: Format with jq
- `--limit N`: Limit results (default 30)
