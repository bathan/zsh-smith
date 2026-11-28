# Contributing

*Welcome to the forge. Every blade here must hold true when tested, so the rule is "proven in a real zsh", never "sounds right".*

## Reporting a flaw in the blade

Open an issue with the **🐉 A flaw in the blade** form. Bring:

- the skill and the section,
- your zsh version (`zsh --version`) and OS,
- a minimal command that shows the problem, run in a clean shell (`zsh -f`), with its actual output.

Advice that could cause harm can also be reported privately: see [SECURITY.md](SECURITY.md).

## Proposing a new skill

Open an issue with the **📜 A new skill for the forge** form first, so the shape of the work is agreed before anyone lights the furnace. A good skill covers one area that agents get wrong, has a description that says plainly when to use it, and stays short.

## What a pull request must carry

1. One matter per pull request.
2. Every new or changed command checked in a clean shell (`zsh -f`), with the zsh version you used.
3. A link to the [zsh manual](https://zsh.sourceforge.io/Doc/Release/) section behind any behaviour you describe, added to the skill's **Lore** list if it is not there already.
4. A passing `./scripts/validate`. It checks each skill's frontmatter, and that every `zsh` example parses.
5. No personal or company details in examples: use neutral names and paths.

## The shape of a skill

- One folder per skill under `skills/`, named in lowercase with hyphens. The folder name must match `name:` in the frontmatter.
- `description` says what the skill covers and when to use it, in at most 1024 characters. Agents choose skills by this text alone.
- The body is read by agents, so it stays plain and exact: short sections, commands and examples over long explanation. The theme lives in the headings, not in the instructions.

See the [Agent Skills specification](https://agentskills.io/specification) for the full format.

## The fellowship's terms

Everyone who takes part follows the [Code of Conduct](CODE_OF_CONDUCT.md). By contributing, you agree that your work is licensed under the [MIT License](LICENSE).
