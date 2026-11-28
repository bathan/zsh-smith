---
name: zsh-startup-performance
description: Measure, profile and fix slow zsh startup and laggy prompts - benchmarking zsh -i, zprof, timestamped xtrace, compinit caching, lazy-loading version managers, caching eval "$(tool init)" output, and finding which startup file sets what. Use when a new shell or prompt feels slow, when adding something to .zshrc that runs on every start, or when tracing where an option, alias or variable comes from.
---

# Zsh startup performance and config debugging

Measure before changing anything, and measure again after each change.

## Measure

```zsh
for i in {1..10}; do /usr/bin/time -p zsh -i -c exit; done 2>&1 | grep real
hyperfine --warmup 3 'zsh -i -c exit'          # if hyperfine is installed
```

- Below about 100 ms feels instant. Above about 300 ms is worth fixing.
- Compare against a clean shell: `zsh -f -i -c exit`. The difference is what the config costs.
- `zsh -i -c exit` doesn't draw a prompt. Test prompt lag separately by pressing Enter in a busy git repo.

## Find the cost: zprof

```zsh
# first line of .zshrc (or .zshenv to include everything)
zmodload zsh/zprof
# last line of .zshrc
zprof
```

Open a new shell and read the top rows: `self` is the time spent in each function itself, `total` includes what it called. Remove both lines when done.

zprof only sees functions. Slow plain commands at top level (`eval "$(...)"`, `source`) show up in a timestamped trace instead:

```zsh
PS4='+%D{%s.%.} %N:%i> ' zsh -xi -c exit 2> /tmp/zsh-trace.log
```

Then look for big jumps between consecutive timestamps in the log. `%N:%i` shows the file and line of each step.

## Usual culprits and fixes

| Culprit | Fix |
|---|---|
| `compinit` checking every file on each start | Rebuild the cache at most once a day, otherwise `compinit -C` (snippet below) |
| `compinit` called twice (framework plus your own) | Keep one. `grep -rn compinit` across the config |
| Version managers (`nvm`, `pyenv`, `rbenv`, `conda`) initialised eagerly | Lazy-load: define a stub function that initialises on first use (below), or use a faster manager (`fnm`, `mise`) |
| `eval "$(tool init zsh)"` or `eval "$(brew shellenv)"` running on each start | Cache the output in a file and regenerate it when the tool changes (below) |
| Framework update checks, or dozens of plugins | Disable the auto-update, remove unused plugins, measure each one |
| Prompt running `git status` in big repos | Use an async prompt, or a prompt with a gitstatus daemon. Limit untracked-file scanning |
| `$(command)` substitutions or network calls in startup files | Move them out, cache them, or make them lazy |

Daily compinit rebuild:

```zsh
setopt extended_glob
autoload -Uz compinit
typeset dump=${XDG_CACHE_HOME:-$HOME/.cache}/zsh/zcompdump-$ZSH_VERSION
mkdir -p ${dump:h}
if [[ -n $dump(#qN.mh+24) || ! -e $dump ]]; then compinit -d $dump; else compinit -C -d $dump; fi
```

(`(#qN.mh+24)` is a glob qualifier: "exists and was modified more than 24 hours ago". It needs `extended_glob`.)

Cached tool init:

```zsh
_cache_init() {   # _cache_init <name> <command...>
  emulate -L zsh
  local cache=${XDG_CACHE_HOME:-$HOME/.cache}/zsh/init-$1.zsh bin=${commands[$2]}
  [[ -n $bin ]] || return 0
  if [[ ! -s $cache || $bin -nt $cache ]]; then
    mkdir -p ${cache:h} && "${@:2}" >| $cache
  fi
  source $cache
}
_cache_init brew brew shellenv
```

Lazy-loading stub:

```zsh
nvm() { unfunction nvm; source "$NVM_DIR/nvm.sh"; nvm "$@" }
```

A stub only runs when the command is called. Commands the tool provides (`node`, `npm`) still need their `PATH` entries set up front, without the stub.

## Which file sets what

- Startup order for a login, interactive shell: `.zshenv`, `.zprofile`, `.zshrc`, `.zlogin`. Each one is read from `$ZDOTDIR` (default `$HOME`), after its system copy in `/etc` (`/etc/zshenv`, `/etc/zprofile` and so on).
- On macOS, `/etc/zprofile` runs `path_helper`, which reorders `PATH`. Set `PATH` in `.zprofile`, not `.zshenv`, or your entries end up behind the system ones.
- `.zshenv` runs for every zsh, including scripts and `zsh -c`. Keep it small, fast and silent.
- Where is a name defined? `whence -v name` for commands, functions and aliases. For a variable or option, trace startup and search the trace:

```zsh
zsh -xi -c exit 2>&1 | grep -n 'PATH='       # who touches PATH
zsh -xi -c exit 2>&1 | grep -n 'setopt'
```

- `setopt` alone lists the options that differ from the defaults. `print -l $path` shows `PATH` one entry per line.

## Byte-compiling

`zcompile ~/.zshrc` creates `~/.zshrc.zwc`, which zsh loads when it is newer than the source. The gain is usually small, and a stale `.zwc` can hide edits. Compile big, rarely edited files (for example the completion dump) rather than files you edit often.

## Further reading

- [Startup and shutdown files](https://zsh.sourceforge.io/Doc/Release/Files.html#Startup_002fShutdown-Files)
- [The zsh/zprof module](https://zsh.sourceforge.io/Doc/Release/Zsh-Modules.html#The-zsh_002fzprof-Module)
- [Prompt escapes for dates and times (`%D{...}` in `PS4`)](https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html#Date-and-time)
- [`zcompile`](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html#index-zcompile)
- [Completion system initialization (`compinit -C`, `-d`)](https://zsh.sourceforge.io/Doc/Release/Completion-System.html#Initialization)
- [zsh-bench: benchmarking interactive zsh](https://github.com/romkatv/zsh-bench)
