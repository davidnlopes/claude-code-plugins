# claude-code-plugins

A personal marketplace of Claude Code plugins — self-contained bundles of skills, agents, and slash commands that extend Claude Code's capabilities for AI-assisted development workflows.

## Summary

This repository is both the plugin source and the marketplace registry it publishes from. Each plugin is an independently versioned, self-contained unit that Claude Code can install directly. Plugins extend Claude Code with purpose-built workflows for git, code review, documentation, UI development, backend development, and architectural governance.

## Installation

Install a plugin from this marketplace by pointing Claude Code at this repo's marketplace registry:

```bash
# Add this marketplace to Claude Code
claude plugins marketplace add https://github.com/davidnlopes/claude-code-plugins
```

Then install individual plugins:

```bash
claude plugins install review-toolkit
```

## Installation on Pi

The root `package.json` makes this repository a [Pi package](https://pi.dev) that exposes every plugin's `skills/` directory:

```bash
pi install git:github.com/davidnlopes/claude-code-plugins
```

To load a single plugin, narrow the package in `~/.pi/agent/settings.json` (or run `pi config`):

```json
{
  "packages": [
    {
      "source": "git:github.com/davidnlopes/claude-code-plugins",
      "skills": ["wordsmith/**"]
    }
  ]
}
```

Only skills are exposed. Commands, agents, hooks, MCP servers and the `status-line` plugin are Claude Code only.

## Available Plugins

| Plugin | Description |
|--------|-------------|
| `review-toolkit` | Multi-agent code review toolkit with specialized reviewers |
| `ui-dev` | UI development toolkit with headless browser automation and shadcn/ui |
| `backend-dev` | Backend development toolkit with database and API best practices |
| `status-line` | Custom Claude Code status line showing context window usage, cost, and model |
| `adr-template` | Record architecture decisions in a consistent ADR format |
| `foundations` | Establish, evolve and review `VISION.md` and `QUALITY.md`, the documents that steer every change |

## Documentation

- [Architecture](docs/architecture.md) — System design and component relationships
- [Patterns](docs/patterns.md) — Plugin conventions and invariants
- [Development](docs/development.md) — Contributing and release workflow
