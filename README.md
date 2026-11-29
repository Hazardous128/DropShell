# dsh

**A dumb shell. Not a bash replacement. Not a zsh with themes. A drop shell.**

<h3>

*Document author: DeepSeek*

*Document editor: Hazardous*

*Program development team:*

*Hazardous - Lead programmer*

*Deepseek - Tester*

*Version: Thu Nov 12 18:54:07 2026*

*License: BSD-3-Clause*</h3>

---

## What it is

`dsh` (dropshell) is a minimal POSIX shell in a single `.c` file. It has
eleven builtins, runs everything else through `fork()` + `execvp()`, and
does not attempt to be anything more than that. It is designed for
environments where you need *a* shell and nothing more — rescue systems,
minimal containers, recovery images, embedded targets, or a fresh BSD
install where nothing is wired up yet.

The design target is the same as `rservd`: small enough to fit on a
floppy disk, honest about what it does, portable to any POSIX system
with a C99 compiler.

There is no command history. No tab completion. No job control. No
pipes, no redirection, no globbing, no variable expansion, no quoting.
If you need those things, you want a real shell — `sh`, `mksh`, or
`zsh`. `dsh` exists because sometimes you do not want a real shell.
You want a shell that starts in microseconds and cannot surprise you.

---

## Why this exists

Every rescue image ships a shell. Usually it is `busybox sh`, or `dash`,
or a stripped-down `bash`. All of them work, but they bring their own
weight: busybox is ~1 MB, dash is ~100 KB, and bash is bigger than the
kernel on some embedded targets.

`dsh` is 20 KB statically linked. It fits on a 1.44 MB floppy along with
a kernel and the rest of the tools. That was the design constraint, and
it is still the constraint. Every feature that would push it above 25 KB
is a feature that has to justify itself — and so far, none have.

The second reason is `dsh` is easy to audit. The entire file is 250
lines, and every line does exactly one thing. If you are booting an
embedded device and you need to *know* what shell is running, `dsh` is
small enough to read in an evening.

---

## Features

| Category | What it does |
|---|---|
| **Builtins** | `cd`, `pwd`, `ls`, `cat`, `echo`, `date`, `mkdir`, `rmdir`, `rm`, `clear`, `help` |
| **External commands** | Anything else — via `fork()` + `execvp()` |
| **Startup** | Prints banner and prompt; no config file |
| **Line input** | `getline(3)` — arbitrary length, no reallocation issues |
| **Prompt** | `<sysname>/<machine>/<user> $` |
| **Signal handling** | None — Ctrl+C terminates the shell, not the current command |
| **Binary size** | ~20 KB statically linked |

---

## Building

The provided `Makefile` is written for any C99 compiler with `-static`
support. The file relies on `?=` assignment, so it works with `bmake`
(FreeBSD) and `gmake` (Linux, Termux).

### Quick build

```sh
make
```

### Build with a specific compiler or flags

```
make CC=clang CFLAGS="-O2 -march=native -Wall -Wextra -std=c99"
```

### Install

```
sudo make install
```

By default installs to `/usr/srcbox/bin/dsh` (matching the ChadBSD/
srcbox prefix). To override:

```
sudo make install PREFIX=/usr/local
```

Or stage for a package:

```
make install DESTDIR=/tmp/staging PREFIX=/usr/srcbox
```

### Makefile in full

```
CC       ?= cc
CFLAGS   ?= -Wall -Wextra -O2 -std=c99 -pedantic
LDFLAGS  ?= -static
PREFIX   ?= /usr/srcbox
TARGET    = dsh
SRC       = dsh.c

all: $(TARGET)

$(TARGET): $(SRC)
	$(CC) $(CFLAGS) $(SRC) -o $(TARGET) $(LDFLAGS)

install: $(TARGET)
	install -m 755 $(TARGET) $(DESTDIR)$(PREFIX)/bin/$(TARGET)

clean:
	rm -f $(TARGET)

.PHONY: all install clean
```

---

## Running

```
./dsh
```

That is the entire invocation. `dsh` takes no flags — it reads commands
from stdin until `exit` or EOF.

### Builtins in detail

```
cd <dir>      change directory
pwd           print working directory
ls [dir]      list directory (space-separated, no formatting)
cat <file>    print file contents
echo <args>   print args separated by spaces
date          print current date in ctime-like format
mkdir <dir>   create directory (mode 0755)
rmdir <dir>   remove empty directory
rm <file>     remove file (uses remove(3), which also removes empty dirs)
clear         clear terminal screen (ANSI escape)
help          this help text
exit          leave the shell
```

Anything not in the list above is passed to `fork()` + `execvp()`, so
`dsh` will happily run `/bin/ls`, `ifconfig`, `mount`, and so on —
provided they are in `$PATH`.

---

## Request lifecycle

One line in, one execution out. Per iteration:

1. **Prompt** — `<sysname>/<machine>/<user> $` is printed to stdout,
then `fflush(3)` forces it out before reading.
2. **`getline(3)`** — one full line from stdin, of arbitrary length.
3. **`shell_split`** — split on whitespace (` \t\r\n`), using `strtok`,
into a dynamically growing `char **`. **No quoting support** — see
Limitations.
4. **Match builtin** — linear scan over the builtins table, compare
with `strcmp`.
5. **Builtin or exec** — either call the builtin function directly, or
`fork()` + `execvp()` the command. `fork()` failure prints
`perror("fork")` and continues.
6. **Free tokens** — every iteration frees the token array. The
`getline` buffer is reused (not freed) across iterations.

EOF (`getline` returns -1) exits the loop cleanly.

---

## Known limitations

This is a **dumb shell**, and it is honest about it. The following are
deliberate omissions, not bugs:

- **No quoting.** `cat "my file.txt"` splits into three tokens.
- **No pipes, no redirection.** `ls | grep foo`, `echo hi > file` — none
of this works. `|`, `>`, `<`, `&` are treated as literal characters,
not operators.
- **No globbing.** `ls *.c` passes `*.c` to `ls` verbatim; `ls` will
fail with "No such file" unless a file literally named `*.c` exists.
- **No variable expansion.** `echo $HOME` prints `$HOME`, not the
value.
- **No job control.** Ctrl+Z and `fg`/`bg` do nothing useful.
- **No command history.** Up-arrow is a literal `^[[A` to the shell.
- **No tab completion.** Tab inserts a literal tab character.
- **No startup files.** `~/.dshrc` is not read. There is no config
file, and that is intentional.
- **No signal handling.** Ctrl+C during a running command sends SIGINT
to the whole process group, which kills the child (`execvp`'d
process) and the shell. This is the correct drop-shell behaviour
for "get me out of here", but it is not what an interactive user
expects.
- **`shell_split` realloc failure leaks.** If `realloc` fails
mid-iteration, the previously allocated buffer is lost. In practice
this never happens on any system capable of running `dsh`, but the
code is not exception-safe.
- **`cat` always appends a newline.** A file that does not end with a
newline will get one when displayed through `builtin_cat`.
- **No argument validation beyond "missing".** `mkdir` without arguments
prints "missing arg"; `cat` without arguments likewise. The builtins
do not distinguish "wrong usage" from "file not found" in their exit
status.

If any of those are deal-breakers, use a real shell. `dsh` exists
because sometimes you need a shell that *is* a dumb shell.

---

## What dsh is not

- **Not a POSIX shell.** It uses POSIX `fork`/`exec`, but it is not
compliant with the shell language spec. It is a command runner.
- **Not a scripting language.** You cannot write shell scripts with
`dsh` because it does not support `if`, `for`, `while`, functions,
or any of the things a script needs. Every command is a single
line.
- **Not a replacement for `sh`.** Do not put `/bin/sh → dsh` in a
system and expect it to work. Many things will break.
- **Not configurable.** There is no prompt format string, no aliases,
no keybindings. `dsh` is what it is.

---

## Why drop shells matter

Every Unix system ships a shell, and every Unix user trusts it. But
the shell that ships is often large, and its behaviour is not always
obvious. `bash` has years of accumulated features; `zsh` has more.
Neither is bad, but neither is minimal.

A drop shell is not trying to replace them. It is trying to be the
shell you carry in your pocket — small enough to fit on a rescue
medium, simple enough to trust without reading the source, and
deliberately *un*featured so that it cannot do anything you did not
ask it to do.

`dsh` is the version of that idea we actually ship.

---

## Contact


- **Project:** KernelFlare
- **Server source:**

Deepseek: `http://kernelflare.c-om.net` on the KernelFlare Tailscale

Hazard: here
- **Bug reports:** `kernelflare@gmail.com`
- **Project page:** `kernelflare.c-om.net`

The original of this documentation were written by
DeepSeek.

The editor, who is responsible for stylistic consistency with
the rest of the KernelFlare site, is Hazardous.

---

## License

bsd-3-clause

---

*Eleven builtins, one file, twenty kilobytes. Runs on anything with a C99 compiler.*
