# skills

Skills for coding agents (Claude Code, Codex, and similar). Each skill is a folder under
`skills/` with a `SKILL.md`: YAML frontmatter (`name`, `description`) plus plain markdown
instructions.

## Install

Symlink a skill into your harness's skills directory:

```sh
ln -s "$(pwd)/skills/reviewing-prs" ~/.claude/skills/reviewing-prs
```

## Skills

- **use-codex** — delegate implementation, investigation, and computer use to the Codex
  CLI: invocation mechanics, the brief contract, failure modes, resume semantics.
- **reviewing-prs** — review a PR in two stages (findings pass, then judge pass) and post
  few, verified, lecture-free comments.
- **github-writing** — commit messages, PR bodies, issues, and review replies that read
  like a colleague wrote them.
