---
name: zsh-command-gotchas
description: Bash habits that silently break when commands run in zsh - no word splitting of $var, history modifiers after $var: (git rev:path, refspecs, scp, ffmpeg filter strings), "no matches found" from unquoted globs, = expansion, read-only and tied variable names (status, path), echo escapes, read -a, /dev/tcp. Use whenever a shell tool, terminal or ssh login shell runs zsh (the macOS default) and a one-liner or script snippet written bash-style is about to run, or when a command fails with "no matches found", "= not found", "read-only variable", "bad option: -a", "parse error near", or every later command says "command not found".
---

# Zsh command gotchas

Many agent shell tools run commands through the user's login shell, which is zsh on macOS and on many Linux setups. Code written from bash habits often fails silently there: the command runs, but with different arguments. Check this list before running a non-trivial one-liner.

To know which shell runs your commands: `ps -p $$ -o comm=`, or `echo $ZSH_VERSION` (non-empty in zsh).

## 1. Unquoted `$var` is not split into words

```zsh
opts="--quick --single-transaction"
mysqldump $opts db      # zsh passes ONE argument: "--quick --single-transaction"
```

Bash would pass two arguments. In zsh the tool gets one bogus argument, may fail, and a pipeline after it can still report success, for example an empty dump piped into a loader followed by `&& echo OK`.

Fix: use an array, `${=var}`, or write the flags inline.

```zsh
opts=(--quick --single-transaction); mysqldump "${opts[@]}" db
mysqldump ${=opts_string} db      # explicit split, if you must keep a string
```

The same applies to commands stored in variables (`$CMD args`), header strings (`curl $H`) and lists of IDs or paths. A wrapper that treats any non-zero exit as a meaningful result (a test or mutation runner, a health check) can then report fake results, because the command never actually ran. Run the exact command once on its own first.

## 2. `$var:` followed by a letter applies a modifier, even inside double quotes

zsh reads `$var:a`, `:h`, `:t`, `:r`, `:e`, `:l`, `:u`, `:q` and others as path or history modifiers.

```zsh
rev=origin/main
git show "$rev:apps/x.ts"           # becomes ${rev:a} + "pps/x.ts", an absolute path under $PWD
git push origin "$sha:refs/heads/x" # becomes ${sha:r} + "efs/heads/x"
scp file "$host:docs/"              # becomes ${host:h}...
ffmpeg -i in.mov -vf "scale=$w:$h:flags=lanczos" out.mp4   # h=1920 gives "1920ags=lanczos"
```

These fail with "not found" or "does not match any", which can look like a believable answer (for example "the file is absent at every ref"). The error may also come from the tool and not the shell: ffmpeg only says `Option not found`.

Some letters take more text with them. `:f` repeats the modifier that follows it, so `$h:flags` loses `:fl` and leaves `ags`. `:s` starts a substitution, so `"$v:sws_flags=x"` stops with `bad substitution`. Option lists joined by colons (ffmpeg filters, `PATH`-style strings, `host:port`) are all exposed.

Fix: always brace a variable that sits right before a colon: `"${rev}:apps/x.ts"`, `"${sha}:refs/heads/x"`, `"${host}:docs/"`. A literal before the colon is safe, and so is a colon followed by `$` (`"main:$file"`). For git file checks, `git ls-tree -r --name-only "$rev" -- "$file"` avoids the colon entirely.

## 3. Unmatched globs abort the whole command

```zsh
grep -rn foo . --include=*.ts     # zsh: no matches found: --include=*.ts
curl http://host/api?id=1         # ? is a glob character
echo [READY] x[1]                 # [] are glob characters
```

In bash an unmatched pattern stays literal. In zsh (`nomatch` option, on by default) the command doesn't run at all.

Fix: quote anything containing `*`, `?` or `[...]` that is meant literally: `--include='*.ts'`, `'http://host/api?id=1'`, `'[READY]'`. Quote URLs always.

## 4. A word starting with `=` is replaced by a command path

`echo == done` fails with `= not found`, and `echo =ls` prints `/bin/ls` (the `equals` option). Quote it: `echo '==' done`. Separators like `=====` in echo or printf output are the usual trigger.

## 5. Special variable names

| Name | What happens if you assign it |
|---|---|
| `path`, `fpath`, `cdpath`, `manpath`, `module_path` | Tied to `PATH`, `FPATH` and so on. `for path in ...` or `read -r id path` replaces the command search path, and every later command says "command not found" |
| `status`, `pipestatus` | Read-only (`$status` is `$?`). `status=$(...)` fails with "read-only variable" |
| `options`, `commands`, `functions`, `aliases`, `parameters`, `argv` | Special associative arrays or arrays. Assigning changes shell state |

Fix: use neutral names: `file`, `rel`, `target`, `st`, `state`, `result`.

## 6. Builtins that differ from bash

- `read -a arr` → zsh says `bad option: -a`. Use `read -A arr`.
- `echo 'a\tb'` interprets backslash escapes in zsh by default. Use `printf '%s\n' "$x"` or `print -r -- "$x"` for data.
- Arrays are 1-indexed: `${arr[1]}` is the first element, not `${arr[0]}`.
- `/dev/tcp/host/port` is a bash feature. zsh treats it as a normal path ("no such file or directory"). Use `nc -z host port`, or zsh's `ztcp` (`zmodload zsh/net/tcp`).
- `$BASH_SOURCE` and `$BASH_VERSION` are empty in zsh. Use `${(%):-%x}` and `$ZSH_VERSION`.

## 7. Long one-liners

Tool wrappers often pass the command through `eval`. A one-liner that combines complex quoting (jq filters, regexes with parentheses, inline JavaScript) with further pipes or `{ }` groups can fail with `(eval):N: parse error near ...`.

- Run one logical operation per command.
- Don't pipe a heavily quoted command into `head` or `tail` in the same line. Limit output inside the tool instead (`jq '.[0:20]'`, `--max-count`).
- For anything longer, write a script file with a `#!/usr/bin/env bash` (or zsh) shebang and run it. The script then runs under the shell its shebang names, not the login shell.
- When you see `parse error near`, don't fight the quoting. Split the command or move it to a file.

## 8. ssh runs the remote login shell

`ssh host 'cmd'` is parsed by the remote user's login shell. If that is zsh, everything above applies on the remote side too, after local quoting has been removed. Single-quote the remote command, and for anything non-trivial run `ssh host bash -s < script.sh`.

## Making an agent shell behave more like bash

If you control the zsh startup files, you can relax the two most common traps only for agent sessions, keyed on an environment variable your agent sets (Claude Code sets `CLAUDECODE=1`, for example), in `~/.zshenv`:

```zsh
if [[ -n ${CLAUDECODE:-} ]]; then
  setopt sh_word_split no_nomatch   # split unquoted $var like bash, leave unmatched globs literal
fi
```

This leaves interactive shells unchanged. It does not cover colon modifiers, `=` expansion, special variable names or the builtin differences, so the habits above still matter. Other agents that don't set the marker still get plain zsh behaviour.

## Lore

- [Zsh FAQ 3.1: why `$var` with spaces doesn't split](https://zsh.sourceforge.io/FAQ/zshfaq03.html)
- [Zsh FAQ 2.5: similarities with (and differences from) bash](https://zsh.sourceforge.io/FAQ/zshfaq02.html)
- [`SH_WORD_SPLIT` option](https://zsh.sourceforge.io/Doc/Release/Options.html#index-SH_005fWORD_005fSPLIT)
- [`NOMATCH` option](https://zsh.sourceforge.io/Doc/Release/Options.html#index-NOMATCH)
- [`EQUALS` option](https://zsh.sourceforge.io/Doc/Release/Options.html#index-EQUALS)
- [Modifiers after `$var:`](https://zsh.sourceforge.io/Doc/Release/Expansion.html#Modifiers)
- [Parameters set by the shell (`status`, `path`, ...)](https://zsh.sourceforge.io/Doc/Release/Parameters.html#Parameters-Set-By-The-Shell)
- [The zsh/net/tcp module (`ztcp`)](https://zsh.sourceforge.io/Doc/Release/Zsh-Modules.html#The-zsh_002fnet_002ftcp-Module)
