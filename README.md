# Jungeunlee723

Starter templates for Claude Code workspaces.

## Quick Start

```bash
# Install Claude Code
npm install -g @anthropic-ai/claude-code

# Carve out a workspace
mkdir ~/Workshop && cd ~/Workshop

# Drop the templates in
cp /path/to/templates/CLAUDE.md .
cp /path/to/templates/PROJECT_TRACKER.md .

# Light it up
claude
```

## Templates

| File | Purpose |
|------|---------|
| `templates/CLAUDE.md` | Project guidance file for Claude Code — fill in tech stack, conventions, and gotchas |
| `templates/PROJECT_TRACKER.md` | Sprint and backlog tracker to keep Claude oriented on current priorities |

## Usage

1. Copy both templates into the root of any project.
2. Fill in the blanks in `CLAUDE.md` (tech stack, commands, conventions).
3. Keep `PROJECT_TRACKER.md` updated as you work — Claude reads it to stay aligned with your goals.
4. Run `claude` to start a session.
