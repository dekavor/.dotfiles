# IA / AI Tools

Configuration for AI-assisted development.

```
IA/
├── .claude/                  # Claude Code: CLAUDE.md, agents, commands, hooks, skills
├── everything-claude-code/   # Third-party Claude Code collection (git submodule)
└── opencode/skill/           # Reusable agent skills, listed in the root AGENTS.md
```

## Claude Code

```bash
bash ~/.dotfiles/development/IA/.claude/setup.sh
```

The script links the shared files into `~/.claude` and backs up anything it replaces.

## Submodule

```bash
git submodule update --init development/IA/everything-claude-code
```
