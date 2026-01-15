# GitHub CLI Skill for Claude

A custom Claude skill for interacting with GitHub using the `gh` CLI.

## Structure

```
skills/
├── skill-rules.json      # Skill trigger rules
└── morden-gh/
    └── SKILL.md          # GitHub CLI reference documentation
```

## Skills

### morden-gh

Manage GitHub repositories, issues, pull requests, releases, and workflows using the `gh` CLI.

**Triggers:** `gh`, `github`, `issue`, `pr`, `repo`, `release`, `workflow`, `run`, `gist`, `search`

## Installation

1. Copy the `skills/` directory to your Claude configuration
2. Or install via `/plugin install /path/to/gh-skill.zip`

## Usage

When you mention GitHub-related keywords, this skill provides:
- Repository operations (clone, fork, create, view)
- Issue management (list, create, view, close)
- Pull request operations (list, checkout, create, merge)
- Release management
- Workflow/run management
- Search functionality
- API calls (REST & GraphQL)
