# Contributing

Thanks for helping. These skills are only useful if every command in them is correct, so the bar is "verified in a real zsh", not "sounds right".

## Reporting a problem

Open an issue with the **Incorrect or outdated advice** form. Include:

- the skill and the section,
- your zsh version (`zsh --version`) and OS,
- a minimal command that shows the problem, run in a clean shell (`zsh -f`), with its actual output.

## Proposing a skill

Open an issue with the **New skill** form first, so the scope can be agreed before anyone writes it. A good skill covers one area that agents get wrong, has a description that says clearly when to use it, and stays short.

## Pull requests

1. One topic per pull request.
2. Check every new or changed command in a clean shell (`zsh -f`), and say which zsh version you used.
3. Link the relevant [zsh manual](https://zsh.sourceforge.io/Doc/Release/) section for behaviour you describe, and add it to the skill's "Further reading" list if it isn't there.
4. Run `./scripts/validate`. It checks frontmatter and that every `zsh` code block parses.
5. Keep personal or company details out of examples: use neutral names and paths.

## Skill format

- One folder per skill under `skills/`, named in lowercase with hyphens. The folder name must match `name:` in the frontmatter.
- `description` says what the skill covers and when to use it, in at most 1024 characters. Agents choose skills by this text.
- Prefer short sections with commands and examples over long explanations.

See the [Agent Skills specification](https://agentskills.io/specification) for the full format.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
