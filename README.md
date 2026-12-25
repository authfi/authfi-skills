# AuthFi skills

Skills that help an AI coding agent work with [AuthFi](https://authfi.io), the identity platform for people and AI agents. They are free, and reading them needs no account.

| Skill | What it does |
| --- | --- |
| [`authfi-docs`](skills/authfi-docs/SKILL.md) | Finds the right page in AuthFi's documentation and answers from it |

## Install

Claude Code:

```bash
npx skills add authfi/authfi-skills -a claude-code
```

For another agent, replace `claude-code` with `cursor`, `codex`, `github-copilot` or `windsurf`.

By hand, for Claude Code:

```bash
git clone https://github.com/authfi/authfi-skills.git
mkdir -p ~/.claude/skills
cp -r authfi-skills/skills/* ~/.claude/skills/
```

## Use it

Ask in plain words:

- "What does AuthFi offer?"
- "Add sign-in with AuthFi to this app."
- "How do I give my agent its own identity with AuthFi?"

## License

See [LICENSE](LICENSE).
