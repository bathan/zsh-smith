---
name: zsh-scripting
description: Idiomatic, defensive zsh scripts and functions - emulate -L, local options, arrays and parameter-expansion flags, glob qualifiers, zparseopts, traps and always-blocks, zsh modules, and tracing a failing script. Use when writing, reviewing or debugging a .zsh script, an autoloaded function or a non-trivial function in a zsh config. Not for bash or POSIX sh scripts.
---

# Zsh scripting

Zsh is not bash. Code that "works in bash" often behaves differently here (word splitting, array indexing, traps). Write zsh as zsh, or write bash and run it with bash.

## When to choose zsh at all

- Zsh is at `/bin/zsh` on every Mac. Many Linux machines don't install it. A script that must run on any Linux box should be bash (or POSIX sh).
- Choose zsh for interactive tooling, config functions and Mac-first scripts, where its arrays, globbing and modules save real code.

## Script and function header

```zsh
#!/usr/bin/env zsh
emulate -L zsh                          # known option state, restored on return
setopt err_return no_unset pipe_fail    # fail fast; err_exit at top level if preferred
setopt extended_glob warn_create_global
```

- `emulate -L zsh` resets options to zsh defaults and sets `local_options`, `local_traps` and `local_patterns`. Put it first in every non-trivial function, so the caller's `setopt` (for example `ksh_arrays` or `sh_word_split`) can't change its behaviour, and its options don't leak out.
- One-line form: `emulate -L zsh -o err_return -o no_unset`.
- Scripts read only `.zshenv`, never `.zshrc`. For a script that must not depend on the user's environment, use `#!/bin/zsh -f` (no user startup files).
- Declare variables in functions with `local` or `typeset`. `warn_create_global` reports accidental globals.

## Words, arrays and quoting

- Unquoted `$var` does **not** word-split in zsh (unless `sh_word_split`). To split on purpose, use `${=var}` or the `s` flag.
- Arrays are **1-indexed**: `$arr[1]` is the first element and `$arr[-1]` the last. `${#arr}` is the length.
- Unquoted `$arr` **drops empty elements**. Use `"${arr[@]}"` (or `"${(@)arr}"`) to keep them.
- Associative arrays: `typeset -A m; m[key]=val`. Keys: `${(k)m}`. Pairs: `${(kv)m}`. Exists: `(( ${+m[key]} ))`.
- `typeset -U path` de-duplicates `$path` (tied to `$PATH`). Edit `path=(...)` as an array instead of splicing strings.

Parameter-expansion flags replace most `sed`/`awk`/`cut` pipelines:

| Need | Expression |
|---|---|
| Split on `,` (keep empty fields) | `"${(@s:,:)var}"` |
| Join an array with `,` | `${(j:,:)arr}` |
| Lines of command output into an array | `lines=("${(@f)$(cmd)}")` |
| Upper / lower case | `${(U)var}` / `${(L)var}` |
| Quote a value safely for `eval` or display | `${(q)var}` (`${(qq)var}` for single quotes) |
| Unique elements, sorted | `${(uo)arr}` |
| Default value / error if unset | `${var:-default}` / `${var:?message}` |
| Basename, dirname, strip extension, extension | `${p:t}`, `${p:h}`, `${p:r}`, `${p:e}` |
| Absolute path / resolve symlinks | `${p:a}` / `${p:A}` (no `realpath` or `readlink -f` needed, same on macOS and Linux) |
| Directory of the running script | `${0:A:h}` (in a sourced file: `${${(%):-%x}:A:h}`) |

## Globbing

- `setopt extended_glob` enables `^`, `~` and `#`.
- Glob qualifiers go in trailing parentheses:
  - `(N)`: empty result instead of an error when nothing matches.
  - `(.)` plain files, `(/)` directories, `(@)` symlinks, `(*)` executables.
  - `(om)` newest first, `([1])` first match only, `(L+100k)` larger than 100 KB, `(mh-1)` modified in the last hour.
- Recursive: `**/*.zsh(.N)`. Prefer this over `find` for simple cases.
- Always add `N` when "no matches" is a valid outcome. Without it the script dies with "no matches found".

## Options and arguments

```zsh
zmodload zsh/zutil
local -a help verbose output
zparseopts -D -E -F -- h=help -help=help v+=verbose o:=output || return 2
(( $#help )) && { print -r -- "usage: ${0:t} [-v] [-o file] args..."; return 0 }
local out=${output[-1]:-}     # o:= stores "-o" "file"; the value is the last element
```

- `-D` removes the parsed options from `$@`. `-E` stops at the first non-option. `-F` fails on unknown options (zsh 5.8+).
- `x+=arr` collects repeats (`${#verbose}` gives the count).

## Errors, traps and cleanup

- `err_return` makes a function return on the first failing command. `err_exit` does the same for the whole script. Commands in `if`, `while` and `&&`/`||` lists are exempt, as in bash.
- `trap '...' EXIT` set **inside a function** runs when that function returns, not when the script exits. For whole-script cleanup, set it at top level.
- Try/finally: `{ risky_step } always { cleanup }`. The `always` part runs even after an error or `return`.
- Messages: `print -r -- "$msg"` (no escape processing, safe with a leading `-`). Errors to stderr: `print -ru2 -- "error: $msg"`. Avoid `echo` for data.
- `(( $+commands[git] ))` tests whether a command exists without forking. Also `$+functions[name]` and `$+aliases[name]`.

## Useful modules

- `zsh/datetime`: `$EPOCHSECONDS`, `$EPOCHREALTIME` and `strftime`. Avoids the GNU/BSD `date` differences.
- `zsh/stat` (`zmodload -F zsh/stat b:zstat`): `zstat -H info file` gives size, mtime and mode the same way on macOS and Linux.
- `zsh/mapfile`: `${mapfile[path]}` reads a file without `cat`.
- `zsh/system`: `sysread`, `syswrite` and `zsystem flock`, which provides file locking without `flock(1)` (missing on macOS).

## Checking and debugging

- Syntax check without running: `zsh -n script.zsh`.
- ShellCheck does **not** support zsh. Don't run it on zsh files or add `# shellcheck shell=bash` to make it pass.
- Trace a run: `zsh -x script.zsh`, or `setopt xtrace` inside one function only (it is reset on return under `local_options`).
- Useful trace prefix: `PS4='+%N:%i> '` (function or script name, then line number).
- Trace one function each time it is called: `functions -t name`. Undo: `functions +t name`.
- Find where a name comes from: `whence -v name` (alias, function, builtin or file) and `whence -va name` (every match). `functions name` prints a function's current definition.

## Common mistakes

- Porting bash `arr[0]` indexing, or relying on unquoted `$var` splitting.
- A `for f in *.txt` loop with no `(N)`, which aborts when the folder is empty.
- `local x=$(cmd)`. As in bash, `local` hides the exit status. Declare first, then assign.
- Changing global options (`setopt ...`) in a function without `emulate -L zsh` or `setopt local_options`.
- Parsing `ls` output, when a glob with qualifiers does the job.

## Further reading

- [Parameter expansion](https://zsh.sourceforge.io/Doc/Release/Expansion.html#Parameter-Expansion)
- [Parameter expansion flags](https://zsh.sourceforge.io/Doc/Release/Expansion.html#Parameter-Expansion-Flags)
- [Modifiers (`:t`, `:h`, `:A`, ...)](https://zsh.sourceforge.io/Doc/Release/Expansion.html#Modifiers)
- [Glob qualifiers](https://zsh.sourceforge.io/Doc/Release/Expansion.html#Glob-Qualifiers)
- [`emulate`](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html#index-emulate)
- [Options (`err_return`, `local_options`, ...)](https://zsh.sourceforge.io/Doc/Release/Options.html#Description-of-Options)
- [`zparseopts` (zsh/zutil)](https://zsh.sourceforge.io/Doc/Release/Zsh-Modules.html#index-zparseopts)
- [`always` blocks and other complex commands](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html#Complex-Commands)
- [Modules: zsh/datetime](https://zsh.sourceforge.io/Doc/Release/Zsh-Modules.html#The-zsh_002fdatetime-Module)
- [Modules: zsh/stat](https://zsh.sourceforge.io/Doc/Release/Zsh-Modules.html#The-zsh_002fstat-Module)
- [Modules: zsh/system](https://zsh.sourceforge.io/Doc/Release/Zsh-Modules.html#The-zsh_002fsystem-Module)
- [Modules: zsh/mapfile](https://zsh.sourceforge.io/Doc/Release/Zsh-Modules.html#The-zsh_002fmapfile-Module)
- [A User's Guide to the Z-Shell](https://zsh.sourceforge.io/Guide/)
