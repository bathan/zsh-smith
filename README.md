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

## About zsh

| | |
|---|---|
| Official site | https://www.zsh.org/ |
| Manual | https://zsh.sourceforge.io/Doc/Release/index.html |
| FAQ | https://zsh.sourceforge.io/FAQ/ |
| A User's Guide to the Z-Shell | https://zsh.sourceforge.io/Guide/ |
| Source code (official) | https://sourceforge.net/p/zsh/code/ci/master/tree/ |
| Source code (GitHub mirror) | https://github.com/zsh-users/zsh |
| Mailing lists | https://www.zsh.org/mla/ |
| zsh-users (community projects: completions, autosuggestions, syntax highlighting) | https://github.com/zsh-users |

Each skill ends with links to the manual sections it is based on.

## About Agent Skills

- Format: [Agent Skills overview](https://agentskills.io/) and [specification](https://agentskills.io/specification)
- Agent docs: [Claude Code](https://code.claude.com/docs/en/skills), [Codex](https://developers.openai.com/codex/skills), [Cursor](https://cursor.com/docs/skills)

## Validate

```sh
./scripts/validate
```

This checks that every skill has valid frontmatter (a `name` matching its folder and a `description` within the length limits) and that every `zsh` code block parses with `zsh -n`. CI runs the same script on every push and pull request.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report a problem, propose a skill and what a pull request needs.

## License

[MIT](LICENSE)
