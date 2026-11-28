---
name: zsh-completions
description: Zsh tab completion - setting up compinit and fpath correctly, installing generated completions for CLIs, writing _arguments/_describe completion functions with subcommands, zstyle tuning, and debugging completions that do not load. Use when a command has no or broken completion, when adding a completion for your own script or tool, or when editing compinit/fpath/zstyle setup.
---

# Zsh completions

## How completion loads

1. `fpath` is a list of directories. Each file there named `_name`, whose first line is `#compdef name ...`, is a completion function.
2. `autoload -Uz compinit && compinit` scans `fpath`, writes a cache (`~/.zcompdump` by default) and binds every `#compdef` function to its commands.
3. So: **add directories to `fpath` before `compinit` runs.** A directory added afterwards is ignored until the cache is rebuilt.

```zsh
# .zshrc, before compinit (with oh-my-zsh: before `source $ZSH/oh-my-zsh.sh`)
fpath=(~/.zsh/completions $fpath)
autoload -Uz compinit
compinit -d "${XDG_CACHE_HOME:-$HOME/.cache}/zsh/zcompdump-$ZSH_VERSION"
```

- Run `compinit` once only. Plugin managers and frameworks often run it already. Check with `grep -rn compinit` over the config before adding another.
- `compinit -C` skips the security check and the cache rebuild, which is faster but won't notice new completion files. Use it only together with a periodic rebuild, for example a full `compinit` when the dump file is more than a day old.
- "insecure directories" warning: `compaudit` lists them. Fix the permissions (`chmod g-w,o-w dir`) rather than hiding it with `compinit -i` or `-u`.

## Installing completions for existing CLIs

Most modern CLIs generate their own: `tool completion zsh`, `tool completions zsh`, `tool --completion zsh`, or `gh completion -s zsh`.

```zsh
mkdir -p ~/.zsh/completions
gh completion -s zsh > ~/.zsh/completions/_gh
```

- Write the file into a directory on `fpath` and name it `_tool`.
- Regenerate after upgrading the tool. A stale file completes old flags.
- Avoid `source <(tool completion zsh)` in `.zshrc`. It runs the tool on every shell start, which is slow.
- Homebrew installs completions into `$(brew --prefix)/share/zsh/site-functions`, which is usually on `fpath` already.
- For a tool with only bash completion: `autoload -U +X bashcompinit && bashcompinit`, then `source` its bash completion file.
- For a tool with a GNU-style `--help` output: `compdef _gnu_generic tool` is often enough.

## Writing a completion function

File `~/.zsh/completions/_mytool`:

```zsh
#compdef mytool

local curcontext="$curcontext" state line ret=1
typeset -A opt_args

_arguments -C \
  '(- *)'{-h,--help}'[show help]' \
  '(-v --verbose)'{-v,--verbose}'[more output]' \
  '(-o --output)'{-o+,--output=}'[write to file]:output file:_files' \
  '1: :->command' \
  '*:: :->args' && ret=0

case $state in
  command)
    local -a commands=(
      'start:start the service'
      'stop:stop the service'
      'logs:show logs'
    )
    _describe -t commands 'mytool command' commands && ret=0
    ;;
  args)
    case $line[1] in
      logs) _arguments '(-f --follow)'{-f,--follow}'[follow output]' '*:unit:(api worker)' && ret=0 ;;
      *) _files && ret=0 ;;
    esac
    ;;
esac
return ret
```

`_arguments` spec cheatsheet:

| Spec | Meaning |
|---|---|
| `'-f[desc]'` | flag with no argument |
| `'-o+[desc]:label:_files'` | option whose argument may be joined (`-ofile`) or separate |
| `'--out=[desc]:label:_files'` | long option written `--out=value` |
| `'(-a -b)-a[desc]'` | `-a` excludes `-a` and `-b` once used |
| `'(- *)'{-h,--help}'[desc]'` | after `--help`, complete nothing else |
| `'1:label:(a b c)'` | first positional argument from a fixed list |
| `'*:label:_files'` | any further arguments are files |
| `'*:: :->state'` | rest of the line handled in `case $state`, words shifted so `$line[1]` is the subcommand |

Useful completers: `_files` (`-/` for directories only, `-g '*.json'` for a pattern), `_directories`, `_hosts`, `_users`, `_command_names`, `_values`, `_describe`, `_wanted`.

For a function or alias that should complete like another command: `compdef _git g`, or `compdef mywrapper=ssh`.

## Testing and debugging

- Reload one completion without restarting the shell: `unfunction _mytool 2>/dev/null; autoload -Uz _mytool`.
- After adding a new file or directory, rebuild the cache: `rm -f ~/.zcompdump*` (or the `-d` path you use), then `exec zsh`.
- Is it bound? `print -r -- ${_comps[mytool]}` should print `_mytool`.
- Is the function where you think? `print -l $fpath` and `whence -v _mytool`.
- See which context and tags the completion system uses at the cursor: press `Ctrl-X h` (`_complete_help`).
- Trace a completion: press `Ctrl-X ?` (`_complete_debug`), which writes a full trace to a temp file and prints its path.
- Check syntax: `zsh -n ~/.zsh/completions/_mytool`.

## Useful zstyles

```zsh
zstyle ':completion:*' menu select                          # arrow-key menu
zstyle ':completion:*' matcher-list 'm:{a-z}={A-Za-z}'      # case-insensitive
zstyle ':completion:*' group-name ''                        # group by tag
zstyle ':completion:*:descriptions' format '%F{yellow}%d%f'
zstyle ':completion:*' use-cache on
zstyle ':completion:*' cache-path "${XDG_CACHE_HOME:-$HOME/.cache}/zsh/compcache"
```

Set zstyles after `compinit`. Frameworks set many of their own, so check for existing ones before adding a duplicate (`zstyle -L ':completion:*'`).

## Further reading

- [Completion system: initialization (`compinit`)](https://zsh.sourceforge.io/Doc/Release/Completion-System.html#Initialization)
- [Completion directories and `fpath`](https://zsh.sourceforge.io/Doc/Release/Completion-System.html#Completion-Directories)
- [Completion functions (`_arguments`, `_describe`, ...)](https://zsh.sourceforge.io/Doc/Release/Completion-System.html#Completion-Functions)
- [Completion system configuration (zstyle)](https://zsh.sourceforge.io/Doc/Release/Completion-System.html#Completion-System-Configuration)
- [Bindable commands (`_complete_help`, `_complete_debug`)](https://zsh.sourceforge.io/Doc/Release/Completion-System.html#Bindable-Commands)
- [Autoloading functions](https://zsh.sourceforge.io/Doc/Release/Functions.html#Autoloading-Functions)
- [zsh-completions: how to write completion functions](https://github.com/zsh-users/zsh-completions/blob/master/zsh-completions-howto.org)
