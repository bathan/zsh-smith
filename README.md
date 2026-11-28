# zsh-smith

Agent Skills for writing, configuring and debugging zsh.

Each skill is a folder with a `SKILL.md` file in the open [Agent Skills](https://agentskills.io) format, so the same files work in Claude Code, Codex, Cursor and other agents that read that format. An agent loads a skill only when its description matches the task, so installing all of them costs little context.

## Skills

| Skill | Use it for |
|---|---|
| [`zsh-scripting`](skills/zsh-scripting/SKILL.md) | Idiomatic, defensive zsh scripts and functions: `emulate -L`, arrays and expansion flags, glob qualifiers, `zparseopts`, traps, modules, tracing a failing script |
| [`zsh-completions`](skills/zsh-completions/SKILL.md) | `compinit` and `fpath` setup, installing generated completions, writing `_arguments` completion functions, debugging completions that don't load |
| [`zsh-command-gotchas`](skills/zsh-command-gotchas/SKILL.md) | Bash habits that break when commands run in zsh: no word splitting, `$var:` modifiers, `no matches found`, `=` expansion, special variable names. For agents and people whose shell tool or ssh login shell is zsh |
| [`zsh-startup-performance`](skills/zsh-startup-performance/SKILL.md) | Measuring and fixing slow shell startup, `zprof`, timestamped traces, caching and lazy-loading, finding which startup file sets what |

The skills target zsh 5.8 or later on macOS and Linux.

## Install

Copy or symlink the skill folders into your agent's user skills directory:

| Agent | User skills directory |
|---|---|
| Codex, Cursor | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |
| Cursor (also) | `~/.cursor/skills/` |

```sh
git clone <this repository> zsh-smith
mkdir -p ~/.agents/skills
cp -R zsh-smith/skills/* ~/.agents/skills/
# Claude Code: link each skill so one copy serves every agent
for skill in zsh-smith/skills/*/; do
  name=$(basename "$skill")
  ln -s "../../.agents/skills/$name" ~/.claude/skills/"$name"
done
```

Or install with the [`skills`](https://github.com/vercel-labs/skills) CLI:

```sh
npx skills add <this repository> --global
```

## Validate

```sh
./scripts/validate
```

This checks that every skill has valid frontmatter (a `name` matching its folder and a `description` within the length limits) and that every `zsh` code block parses with `zsh -n`. CI runs the same script on every push and pull request.

## Contributing

- One skill per folder under `skills/`, named in lowercase with hyphens.
- Keep each `SKILL.md` focused and short. Prefer commands and examples that can be checked over general advice.
- Check behaviour against the [zsh manual](https://zsh.sourceforge.io/Doc/Release/) or a real `zsh -f` session before documenting it.
- Run `./scripts/validate` before opening a pull request.

## License

[MIT](LICENSE)
