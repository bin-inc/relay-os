# Relay OS — Ubuntu Parity, Milestone 6 Design (hardening)

- **Date:** 2026-11-29
- **Status:** Approved 2026-11-29
- **Builds on:** the programmable shell gate (version 0.6.0,
  `docs/superpowers/specs/2026-10-02-programmable-shell-gate-design.md`,
  cited below as "PSG §n"), the user-space gate (`2026-09-29-user-space-gate-design.md`,
  "UG §n") and milestone 1 (`2026-09-26-milestone-1-boot-shell-fs-design.md`,
  "M1 §n"). This spec is cited as "UP §n".
- **Branch:** `main`, one pull request at a time, as in the earlier gates

## 1. Intent

After 0.6.0 the owner had every command of Relay OS compared with its Ubuntu
counterpart: the 31 programs of `/bin`, the shell's 8 built-ins and the shell
language. Each difference was reproduced on both sides. The review found 165
differences. They fall into five kinds:

1. **Silent differences.** The same input gives a different result with no
   error at all. Examples: `for x in $A` loops once over `"a b"`;
   `mkdir -p d/{x,y}` makes a directory named `{x,y}`; `echo -e 'a\tb'`
   prints `-e a\tb`; a script runs on after a syntax error.
2. **Small bugs and message mismatches.** For example, `cp: target 'c' is
   not a directory` where GNU says `cp: target 'c': Not a directory`, and a
   missing `Try 'cp --help'` line.
3. **Refused syntax and options.** For example, `$(…)`, `case`, `read` and
   `grep -E`. Relay refuses them with a message, so it never gives a wrong
   answer.
4. **Differences that need kernel work.** For example, signals other than
   KILL, file modes and symlinks.
5. **Differences worth keeping.** For example, `uname` says `Relay`.

The owner's rule from now on: **Relay behaves exactly like Ubuntu unless a
difference is absolutely necessary.** Ubuntu parity is a gate of several
milestones. Milestone 6, this spec, removes kinds 1 and 2 and ends at
version 0.7.0. Kind 3 is the work of the gate's later milestones, each with
its own spec. Kind 4 waits for the kernel work it needs. Kind 5 is listed in
§10.

### 1.1 What the owner specified

- Behave exactly like Ubuntu unless a difference is absolutely necessary.
  This replaces the earlier gates' practice of deciding a difference and
  listing it.
- Order of work: the silent differences first, as one plan; then the small
  bugs and messages, as one batch; the refused features later.
- `sh FILE` behaves like Ubuntu's. The NUC checks' line trace and transcript
  move to a Relay-only command, `check FILE` (decision D4 of the review).
- The shell's own messages start with `sh:`, not `relay-sh:` (D3).
- `test` and `[` become shell built-ins with bash's behaviour. `/bin/test`
  and `/bin/[` stay GNU's programs (D6).
- After a syntax error at the prompt, the rest of a command typed across
  lines is still dropped (D2; §10).
- `mkdir -m` and `cp -p` stay refused until there is a chmod (D5). They are
  not part of this milestone.

### 1.2 Decisions made during brainstorming

| Topic | Decision |
|---|---|
| A silent difference whose full behaviour needs a later feature | **Correct or refuse:** each one becomes Ubuntu's exact behaviour where that is self-contained, or a refusal (`unsupported syntax`, status 2) where it needs a later feature. None stays silent. |
| Pathname expansion (globbing) | Brought into this milestone. Without it word splitting cannot be exact: `A='*'; echo $A` would print `*` silently, and refusing glob characters would break `curl $URL?x`, which works today. bash keeps a pattern that matches nothing as typed. |
| Brace expansion | Implemented, not refused: it is self-contained. |
| The NUC transcripts | `check FILE` keeps today's `sh FILE` behaviour: the `+ <line>` trace, the synced `FILE.log`, and refusing a redirected stdout or stderr. The recorded transcripts keep their format. |
| `ps`'s terminal name | `tty1`, the name Linux gives the first virtual console, which is what the NUC's screen is; init shows `?` and is left out of `ps`'s default list, as procps leaves out a process on no terminal |
| `pwd` | A built-in with bash's `-L`/`-P` and messages, as `test` and `[` become (D6's reasoning: what a person types at the prompt is bash's built-in). `/bin/pwd` stays GNU's program. |
| Milestone shape | Three plans: plan 1 the silent differences, plan 2 the small bugs and messages, plan 3 the release and the NUC checks. |
| `AGENTS.md` | Each rule or fact it states changes in the pull request that changes the code behind it, not at the release, so agents never work to a rule the code no longer keeps (§4). Plan 3 only says the milestone is done. |

### 1.3 Assumptions (carried over unless stated)

- Only x86_64, one CPU core; drivers poll (UG §1.3).
- Single user, `root`; permission bits are not enforced.
- The system-call ABI holds no architecture detail and keeps the same
  values on every architecture (UG §3.1). This milestone needs no ABI
  change (§8.4 explains `env`).
- **References:** interactive bash 5.2 (5.2.21) for the shell and its
  built-ins; GNU coreutils 9.4 and GNU grep 3.11 for the programs; procps-ng
  4.0.4 for `ps` and `free`; util-linux 2.39 for `dmesg`; ncurses 6.4 for
  `clear`; Linux for kernel messages.
- **Locale:** the C locale (`LC_ALL=C`) is the reference, as in every
  earlier gate. Relay has no locales, so sort orders and quoting follow C.

### 1.4 Success criteria (definition of done)

1. `cargo xtask ci` passes.
2. Every script of the bash corpus (§11.2), including the new ones for this
   milestone, prints the same output and ends with the same status under
   host bash 5.2 and under the shell's in-process runner.
3. Every difference the review classed as silent, or as a small bug or
   message, is either fixed (identical to the reference in a test that
   compares with the reference) or listed in §10 with its reason.
4. On the NUC, checks 3 to 7 pass when run with `check` and
   `cargo xtask verify-usb` reports their transcripts clean.

## 2. Milestone structure

| Plan | Delivers | Ends with |
|---|---|---|
| 1 · Silent differences | Word splitting, globbing, braces and tilde forms (§5); scripts that stop at a syntax error, `\`-newline, `sh FILE` as Ubuntu's and `check FILE` (§6); `test`, `[` and `pwd` as built-ins (§7); the command and kernel fixes of §8 | `cargo xtask ci` |
| 2 · Messages and small bugs | The `Try` line, `--help` and `--version`, `argv[0]` in messages, the `sh:` prefix with script locations, kernel log lines, killed-program messages, every small bug of §9 | `cargo xtask ci` |
| 3 · Release | Version 0.7.0, NUC checks 3–7 through `check`, transcripts recorded again, docs | NUC checks 3–7 |

The milestone's roadmap goes in `docs/superpowers/plans/`, written when the
milestone starts; §12 sketches its pull requests.

## 3. Components

```
relay-os/
├─ crates/
│  ├─ shell/       CHANGED  expansion (split, glob, brace, tilde), the reader
│  │                        (`\`-newline, `(` after a word), scripts and
│  │                        `check`, built-ins `:`, `test`, `[`, `pwd`; echo,
│  │                        wc, grep, ps, free, clear, env; messages (plan 2)
│  ├─ vfs/         CHANGED  `touch` sets atime; read-only write-opens
│  └─ ext2/        CHANGED  `touch` sets atime
├─ kernel/         CHANGED  the log without colour escapes; EROFS at open;
│                           no log line for Ctrl-C, kill or a non-ELF file,
│                           and fault lines in Linux's words (plan 2); dmesg
│                           timestamps (plan 2)
├─ userland/
│  ├─ sh/          CHANGED  argv0 `sh` (plan 2)
│  └─ utils/       CHANGED  `--help` and `--version` (plan 2)
├─ rootfs/root/checks/  UNCHANGED scripts, run by `check`
├─ docs/hardware-test.md CHANGED  `check checks/…` instead of `sh checks/…`
├─ AGENTS.md       CHANGED  its rules and facts, with the code they describe
│                           (§4, §12)
└─ xtask/          CHANGED  the `checks` scenario runs `check`; scenarios and
                            fixtures follow the new output
```

The crate policy (AGENTS.md) is unchanged: no new external crates, and every
command function is written once in `crates/shell/src/commands/`.

## 4. Principles

- **The reference decides.** Every behaviour this milestone touches is
  tested against the reference program on the host, word for word and
  status for status. That means bash in a pty for interactive behaviour and
  `bash FILE` for scripts. A test that cannot run the reference fails; it
  never skips (AGENTS.md).
- **Correct or refuse.** Where Ubuntu's behaviour needs a feature that a
  later milestone brings, Relay refuses with `unsupported syntax: <what>`,
  status 2, as it does today. It never passes the text on unchanged.
- **Limits are not differences.** The 64 KiB bounds on a line's expansion, a
  construct and a script, and 32 levels of nesting, stay (PSG §4.5). A
  limit's message says it is a limit (plan 2 rewords the nesting one).
- **Messages in this spec** are shown as they are after plan 2: the shell's
  `sh:` prefix, for example `sh: test: x: integer expression expected`.
  Until then they start `relay-sh:`.
- **Relay's own commands.** `check` has no Ubuntu counterpart, so it cannot
  differ from one. The same goes for init's lines and `/etc/motd` at start.
- **`AGENTS.md` follows the code.** A pull request that changes what a rule
  or fact of `AGENTS.md` states changes `AGENTS.md` too, in the same pull
  request. Agents follow it word for word, so it always describes the code
  it ships with. §12 lists which plan moves which rule.

## 5. Plan 1: expansion

Expansion follows bash's order for each word of a simple command, a `for`
list and a redirection target:

1. brace expansion;
2. tilde, parameter and (later) command and arithmetic expansion;
3. word splitting;
4. pathname expansion;
5. quote removal.

Assignments (`A=…`, also after `export`) get only steps 2 and 5, as in bash:
no braces, no splitting, no globbing. The expansion module's comment, and
the AGENTS.md rule "Expansion never splits words", change to match, in the
pull request that brings word splitting (§4).

### 5.1 Word splitting

- The unquoted result of a parameter expansion (`$A`, `${A}`, `$1`, `$@`,
  `$#`, `$?`) is split into fields on `IFS`, by bash's rules:
  - `IFS` unset means space, tab and newline. An empty `IFS` means no
    splitting.
  - IFS whitespace at the start and end is dropped, and a run of it
    separates.
  - Each non-whitespace IFS character ends a field, so `IFS=:` with `a:b::c`
    gives `a`, `b`, the empty field and `c`.
- A field from an unquoted expansion that is empty disappears. A quoted
  empty string stays a word (today's rule).
- Text joined to an expansion joins the first and last fields: `x$A` with
  `A='a b'` gives `xa` and `b`.
- `"$@"` is unchanged. An unquoted `$@` splits each argument.
- A redirection target that splits into more than one field is
  `ambiguous redirect`, status 1, as in bash.
- `IFS` is a shell variable that is not exported. At start it is space, tab
  and newline whatever the environment holds, as bash ignores an imported
  `IFS`.

### 5.2 Pathname expansion

- A field holding an unquoted `*`, `?` or `[` is a pattern. Characters that
  came from quotes or a backslash are literal in it.
- **Matching** (bash 5.2's defaults):
  - `*` matches any string and `?` any one character.
  - `[…]` matches one character of a set: ranges in byte order,
    `[!…]` and `[^…]` negation, and the classes `[:alpha:]` `[:digit:]`
    `[:alnum:]` `[:upper:]` `[:lower:]` `[:space:]` `[:blank:]` `[:punct:]`
    `[:print:]` `[:graph:]` `[:cntrl:]` `[:xdigit:]` (ASCII, C locale).
  - A `[` with no closing `]` is literal.
  - `/` is matched only literally. The pattern is split at `/` and each
    component is matched against one directory's entries.
  - A leading `.` must be matched explicitly, and `.` and `..` are never
    matched (bash 5.2's `globskipdots`).
- **Results** replace the field, sorted in byte order. A pattern that
  matches nothing stays as typed (no `nullglob` or `failglob`).
  - A directory that cannot be read gives no matches, with no message.
  - The results count against `EXPANSION_MAX` (64 KiB). Past it, the line
    fails with the existing `the line would expand to more than 64 KiB`
    message, before more directory entries are read.
- **Redirection target:** one match is the target; several give
  `ambiguous redirect`, status 1; none leaves the pattern as typed. This is
  bash's interactive rule.
- The refusals `unsupported syntax: *` and `unsupported syntax: ?` go away.
  `[` keeps its meaning as a command name (`[ -f x ]`), because a lone `[`
  has no closing `]`.
- Not part of this milestone: `**` (globstar), extglob, `GLOBIGNORE`,
  `nocaseglob`. bash does not enable them by default.

### 5.3 Brace expansion

- **Forms:**
  - `pre{a,b,…}post` gives one word per element, nested to any depth within
    the limits.
  - `{x..y[..incr]}` with whole numbers gives a sequence, decreasing too.
    The step's sign is ignored, as in bash. A leading zero pads every number
    to the widest width (`{01..3}` gives `01 02 03`).
  - `{a..e}` works over single letters.
- **Literal cases** (no expansion), as in bash:
  - a brace with no unquoted `,` and no valid `..` range (`{a}`, `{}`);
  - a quoted brace;
  - `${`;
  - an assignment's value (`A={x,y}` stays `{x,y}`).
- An argument word that looks like an assignment is expanded:
  `echo A={x,y}` gives `A=x A=y`.
- **Bound:** the words count against `EXPANSION_MAX` while they are made,
  so `{1..1000000000}` fails with the 64 KiB message without allocating
  more than the limit.

### 5.4 Tilde

- `~root` and `~root/…` give `/root`, the only user's home. `~name` for any
  other name stays as typed, as bash leaves an unknown user.
- `~+` gives `$PWD`.
- `~-` gives `$OLDPWD` when it is set, and stays `~-` otherwise.
- In an argument that looks like an assignment (`name=~/x`), a `~` after the
  `=` or after a `:` is expanded, as bash does outside POSIX mode
  (`echo a=~/x`). Other words are unchanged: `--opt=~/x` keeps its `~`.

## 6. Plan 1: scripts and the reader

### 6.1 A script stops at a syntax error

- In `sh FILE`, `check FILE` and a script read from a pipe (`X | sh`), a
  syntax error or a refused line (`unsupported syntax`) ends the script.
  Its status is 2, as in bash. The commands after it do not run.
- At the prompt nothing changes: the error is shown, the rest of a command
  typed across lines is dropped (§10), and the shell reads the next command.
- Plan 2 adds bash's location to the message (§9.1).

### 6.2 `\`-newline and `(` after a word

- **`\`-newline:** a backslash just before a newline, outside single quotes,
  removes both and joins the lines, inside double quotes too.
  - At the prompt the reader shows `> ` and goes on.
  - The refusal `syntax error: nothing after \` goes away.
  - A `\` at the end of a comment is part of the comment and joins nothing.
- **`(` after a word:** a `(` that is not where bash's grammar allows one is
  a syntax error with bash's token, status 2. bash says
  `` syntax error near unexpected token `(' ``, or `` `newline' `` for
  `echo (`. The reader no longer opens a construct that swallows the lines
  up to a `)`.

### 6.3 `:` and assignments alone in a pipeline

- `:` is a built-in: it ignores its arguments, applies its redirections and
  ends with 0. So `while :; do …; done` loops, and `: > f` empties `f`.
- An assignment alone as a pipeline stage or with `&` (`A=1 | cat`, `A=1 &`)
  is a no-op with status 0, as bash's subshell is: the shell's variable does
  not change.

### 6.4 Lookup before the environment's size

A command that does not exist is `command not found`, status 127, even when
the environment it would get is over 64 KiB. The environment check comes
after the lookup, so only a command that exists can be refused with
`Argument list too long`, status 126.

### 6.5 `sh FILE` as Ubuntu's

`sh FILE [ARG]...` runs the file's commands with `$0` and `$1`… as today,
but:

- **Output:** it prints no trace and writes no transcript, and its stdout
  and stderr may be redirected or piped (`sh f > out`, `sh f | cat`).
- **Statuses** (bash's messages; `sh`'s own messages already start
  `sh:`):

  | Case | Message | Status |
  |---|---|---|
  | missing file | `sh: FILE: No such file or directory` | 127 |
  | directory | `FILE: FILE: Is a directory` (bash's own form) | 126 |
  | file that is not text | `FILE: FILE: cannot execute binary file` | 126 |

- **Device:** `/dev/null` and any other character device run as an empty or
  readable script. `sh /dev/null` ends with 0.
- **Nesting:** a script may run another with `sh`, as under `/bin/sh`
  today.
- **Limit:** `SCRIPT_MAX` (64 KiB) stays.

### 6.6 `check FILE`

`check FILE [ARG]...` is a new command of the shell, Relay's own. It is what
`sh FILE` was at 0.6.0:

- each line traced as `+ <line>` when read;
- everything the script shows copied to `FILE.log`, written and synced line
  by line (`.sh` becomes `.log`);
- a redirected stdout or stderr refused (`check: a script's output cannot be
  redirected`, status 1);
- the statuses of a script.

It also stops at a syntax error (§6.1). It is listed by `help`, runs in
`host-shell`, and is not a program in `/bin`: it lives in the shell, as
`sh FILE`'s script running does.

The NUC instructions (`README.md`, `docs/hardware-test.md`) and the
`checks` scenario type `check checks/check3-a.sh` and so on. A check script
that runs a nested script with `sh` now sees it run quietly, so its
recorded transcript loses those trace lines.

## 7. Plan 1: `test`, `[` and `pwd` as built-ins

### 7.1 `test` and `[`

- **The built-ins** follow bash 5.2's built-in `test`:
  - **Grammar:** the POSIX rules for 0 to 4 arguments, then bash's
    precedence of `!`, `-a`, `-o` and parentheses.
  - **Operators:** bash's whole set, including:
    - `<` and `>` (byte order);
    - `-v NAME`, true if the shell variable is set;
    - `-o OPT`;
    - `-R`, always false, since there are no namerefs;
    - a unary `-a`, the same as `-e`.
  - **`-o OPT`** is true for the `set -o` names that are on in bash's
    default shell, where the shell has that behaviour:
    - always: `braceexpand`, `hashall` and `interactive-comments`;
    - at the prompt only: `emacs`, `history` and `monitor`.
    Every other name is false, unknown names included. That covers
    `histexpand`, which bash has on at the prompt and Relay does not have
    yet (§10.4).
  - **Integers:** bash's rules (a signed 64-bit range, blanks around the
    number). Bad input gives bash's message, for example
    `sh: test: x: integer expression expected`, status 2.
  - **Messages:** bash's words, ``[: missing `]'`` and `too many arguments`
    among them.
- **File operators** still do not follow symbolic links (Defer, §10), and
  stay consistent with `open`.
- `/bin/test` and `/bin/[` keep GNU's behaviour and messages (PSG §6),
  reached through `env test` or a full path, as on Ubuntu.
- The two share one evaluator with a mode for the dialect, so file tests
  are written once.

### 7.2 `pwd`

- `pwd` is a built-in.
  - `-L`, the default, prints `$PWD` when it names the current directory,
    and the real path otherwise.
  - `-P` prints the real path.
  - Extra operands are ignored, as in bash.
  - An invalid option gives `sh: pwd: -x: invalid option` and
    `pwd: usage: pwd [-LP]`, status 2.
- `/bin/pwd` stays GNU's program, `-P` by default.

## 8. Plan 1: commands and kernel

### 8.1 `echo`

`echo` follows bash's built-in:

- **Options:** a first word made only of the letters `n`, `e` and `E` after
  a `-` is an option word, and so is each following one. A word with any
  other letter is printed. Later letters win (`-eE`).
- **Escapes** with `-e`: `\\ \a \b \c \e \E \f \n \r \t \v`, `\0nnn` (up to
  three octal digits) and `\xHH` (up to two hex digits). `\u` and `\U` act
  as bash's do in the C locale. `\c` ends the output, with no newline.
- **Other words:** `--`, `--help` and `--version` are printed, as bash's
  built-in prints them.

### 8.2 `wc`, `grep -v ''`

- **`wc`:**
  - Column widths follow GNU: the widest of the sizes of the regular-file
    inputs, standard input included when it is a regular file
    (`wc < f` gives `12 13 57`), and 7 when an input is not a regular file.
  - Output lines show names as given. Only messages quote them.
  - Words follow GNU 9.4 in the C locale: a printable non-space byte starts
    a word, a space ends one, and other bytes neither start nor end one.
- **`grep`:** with `-v` and an empty pattern, and without `-x` or `-w`,
  GNU 3.11 knows no line can be selected. It prints nothing, also with
  `-c`, opens no file (so a missing one is not reported) and ends with 1.
  Relay does the same.

### 8.3 `ps`, `free`, `clear`, `touch`

- **`ps`** with no option prints procps's default:
  - columns `PID TTY TIME CMD`, with procps's widths;
  - TIME as `hh:mm:ss`;
  - CMD as the program's name (the file name, at most 15 characters).
  - It lists the processes of the console's session: every process but
    init, which has no terminal (`?`), as procps leaves out processes on
    another terminal.
  - TTY is `tty1`, the name Linux gives the first virtual console.
  - Tests and scripts that read the old columns (PPID, STATE, MEM) move to
    what else gives them. Plan 1 lists each one.
- **`free`** prints procps's layout:
  - columns `total used free shared buff/cache available`;
  - a `Swap:` row of zeros;
  - procps's widths.
  - `shared` and `buff/cache` are 0 and `available` equals `free`, since the
    kernel reports nothing more and an ABI change is not worth it.
  - The `Heap:` row goes. The scenarios that read it read the heap from a
    test program instead.
- **`clear`** writes `\e[H\e[2J\e[3J`.
  - `-x` leaves out `\e[3J`.
  - `-T TERM` is accepted.
  - `-V` prints `clear (Relay OS) <version>`.
  - Operands or another option give ncurses's usage on stderr, status 1.
  - With `TERM` unset it still clears (§10).
- **`touch`** sets the access time as well as the modification and change
  times, on ext2 and in the in-memory filesystem.

### 8.4 `env` and a killed command

When `env`'s command is killed, `env` ends the same way, so the shell
reports it as on Ubuntu, where `env` has replaced itself:
- **killed by `kill`:** `env` kills itself, and the shell shows `Killed`,
  status 137;
- **killed by a fault:** `env` raises the same fault, so the shell shows
  bash's word for it (plan 2) and the same status.

No ABI change is needed. `exec` comes later (§10).

### 8.5 Kernel

- **The log has no colour escapes.** Text goes into the kernel log with its
  CSI sequences removed; the screen and serial keep the colours. So
  `dmesg | grep '\[ ok \]'` finds the startup lines.
- **EROFS at open.** Opening a file for writing on a read-only filesystem
  fails with `EROFS` at the open, for `>>` too, not only for create or
  truncate. `/dev/null` is not read-only and stays writable.

## 9. Plan 2: messages and small bugs

### 9.1 Shared machinery

- **Usage errors:** a usage-error helper prints GNU's message and then
  `Try 'CMD --help' for more information.`, status as today. `grep` keeps
  its `Usage:` line. The AGENTS.md rule on refused options changes to match,
  in the same pull request.
- **`--help` and `--version`:**
  - Every program of `/bin` takes both. `--help` prints a `Usage:` text that
    lists only the options the program has. `--version` prints
    `NAME (Relay OS) 0.7.0`.
  - `true`, `false` and `echo` keep bash's built-in behaviour (§10).
  - Built-ins answer `--help` as bash's do only once `help NAME` exists
    (§10.4).
- **`argv[0]`:** a program names itself in messages by the `argv[0]` it was
  given (`/bin/test: …`), as GNU's do.
- **The shell's prefix:**
  - The shell's messages start `sh:`, where they said `relay-sh:`.
  - init starts `/bin/sh` with `argv[0]` `sh`, so the interactive `$0` is
    `sh`.
  - `host-shell` also uses `sh`.
  - This changes in one commit, with every test, scenario and recorded
    transcript that names `relay-sh:`.
- **Script locations**, as bash's:
  - A message while a script runs starts `FILE: line N: `, and
    `sh: line N: ` for a script read from a pipe.
  - A syntax error adds bash's second line, `` FILE: line N: `<text>' ``.
  - An open quote at the end of a script is
    ``unexpected EOF while looking for matching `"'``.

### 9.2 Kernel log lines and killed programs

- **Kernel log lines**, as Linux:
  - The kernel logs nothing when a process is ended by Ctrl-C or `kill`,
    or when `spawn` refuses a file that is not ELF.
  - A fault is logged in Linux's words: `NAME[PID]: segfault at ADDR ip IP
    sp SP error CODE` for a page fault, and `traps: NAME[PID] trap NAME
    ip:IP sp:SP error:CODE` for other traps.
  - About fifteen scenario lines that waited for `killed: Ctrl-C` change.
- **Killed programs:**
  - A foreground program ended by a signal prints bash's word, with no
    prefix: `Segmentation fault`, `Illegal instruction`,
    `Floating point exception`, `Killed`. There is no `(core dumped)`, since
    there are no core files.
  - Ctrl-C prints nothing more than the `^C` the shell shows now.
  - A stage of a pipeline other than the last prints nothing.
  - The details stay in the kernel log.
- **`dmesg` timestamps:** each kernel log line starts with
  `[    s.uuuuuu] `, the time since boot, as Linux's do. The panic and error
  screens, which show the log's tail, keep showing it.

### 9.3 Small bugs, one by one

Each fix is tested against the reference.

- **Files:**
  - `ls -l FILE DIR` widths take in the directory operands.
  - `ls -l`'s `total` adds blocks before rounding.
  - `ls` on a terminal quotes names as GNU's `shell-escape` does and pads
    columns with tabs.
  - `cp`/`mv`: `target 'X': <error>` messages; `cp a x/` when `x` is not a
    directory; `cp d1/x d1//` names `d1/x`.
  - `mv`: `cannot overwrite 'X': Directory not empty`; the cross-device
    message.
  - `rm .` without `-r` is `Is a directory`.
  - `rm -rf /` prints GNU's second line.
  - `rm -r` does not report a parent after a child failed.
  - `mkdir -p f/x` names `f`.
  - `touch X/` says `setting times of`.
  - `stat` prints a `Device:` field, and says `cannot statx`.
  - `df` lists `/bin`.
- **Text:**
  - `head` and `tail` parse counts as GNU does.
  - `tail DIR` says `Is a directory` (the kernel lets a directory's fd seek,
    as Linux does).
  - `wc` names standard input `'standard input'` in messages.
- **System:**
  - `uname -a` has eight fields in GNU's order. `-v` is `#1`, and `-p` and
    `-i` are the machine.
  - `sleep` takes `inf`, `infinity`, exponents, hex, `+` and blanks, as
    `strtod` does.
  - `poweroff` and `reboot` accept `--force`, `-p`, `--reboot`, `--halt`,
    `--no-wall` and `-d`. `-w` succeeds without acting, `reboot ARG` is
    accepted, and an extra operand gives `Too many arguments.`
  - The kernel's shutdown lines are `reboot: Power down` and
    `reboot: Restarting system`.
- **Built-ins:**
  - Invalid options print bash's usage lines.
  - `cd -e` is accepted.
  - `CDPATH` is used.
  - An interactive `exit` prints `exit`.
  - `export -n`, `export -f`, `unset -f` and `unset -n` behave as bash's
    (there are no functions or namerefs).
  - `export -p` lists no `OLDPWD` after a bad import.
  - `help` and `jobs` report a write error as bash's do.
  - `%string` job specs are understood.
  - `kill -n SIGNUM` works, and `kill -sigkill` is read as bash reads it.
  - `kill` takes negative pids.
- **Shell:**
  - Stray `}` and `esac` are syntax errors, not `unsupported syntax`.
  - The nesting message says it is a limit.
  - `<` and `>` work on any pipeline stage.
  - Job notices show before `> `.
  - EPIPE on standard error ends a program with 141, as SIGPIPE does.

## 10. Differences that remain after milestone 6

### 10.1 The programmable shell gate's §10, re-judged

| PSG §10 entry | After milestone 6 |
|---|---|
| Expansion never splits words | **Gone** (§5.1) |
| The script trace | **Gone** from `sh`; `check` keeps it (§6.5, §6.6) |
| Compound commands in a pipeline or with `&` refused | Remains: refused, until a later milestone has a subshell |
| `SHLVL`, `_`, `PATH`, `CDPATH`; `cd //tmp` gives `/tmp` | `CDPATH` **gone** (§9.3). `PATH`, `SHLVL` and `_` remain until the scripting milestone. `//` remains |
| `export -p` lists `OLDPWD` after a bad import | **Gone** (§9.3) |
| An environment entry without a valid name is dropped | Remains (a later milestone) |
| An environment over 64 KiB refused before lookup | The order is **gone** (§6.4); the limit remains |
| `env` waits for its command | The status is **gone** (§8.4); the extra process in `ps` remains until `exec` |
| `test` does not follow symbolic links | Remains, until the kernel follows links |
| `ls -l` and `stat` show a device's size | Remains, until `Stat` has `rdev` |
| `sh /dev/null` fails | **Gone** (§6.5) |
| `sh FILE` refuses redirected output | **Gone**; `check` keeps the refusal (§6.5, §6.6) |
| `:` is not a built-in | **Gone** (§6.3) |
| Redirection fds 0–2; bare `>&1`/`>&2` | Remains (a later milestone; fds 3–9 need the ABI) |
| `NAME+=value` refused | Remains: refused (a later milestone) |
| `\` at a line's end is an error | **Gone** (§6.2) |
| History keeps the lines of a command apart | Remains (a later milestone) |
| A command is dropped to its end after a syntax error | **Kept** at the prompt (D2: bash would run `rm -rf x` from `if check; then )` / `rm -rf x` / `fi`); scripts stop instead (§6.1) |
| Ctrl-C ends a lone compound command in its condition | **Kept:** a bash timing quirk, and Relay matches bash everywhere else |
| A pipeline is expanded whole | Remains, with the subshell work |
| Quotes do not continue across lines | Remains: an error, never silent (a later milestone) |
| `help` and `jobs` report a write error | **Gone** (§9.3) |
| A message over 8 KiB after `2>&1` in a pipeline goes to the screen | **Kept:** negligible, and the alternative risks a hang |

### 10.2 Kept: necessary or Relay's own

- `uname` says `Relay`, and the host name is `relay`: Relay is not Linux.
- `-nt`, `-ot` and `-N` work in whole seconds: ext2 keeps whole seconds.
  Linux on ext2 answers the same.
- `true --help` prints nothing, as bash's built-in. `clear` clears with
  `TERM` unset, since Relay has no terminfo and sets no `TERM`.
- `--version` names Relay OS, not GNU.
- init's lines, `/etc/motd`, and init starting the shell again after `exit`.
- `check FILE`, which has no counterpart.
- The limits of UP §4.

### 10.3 Waiting for kernel work

Each of these keeps refusing, or keeps today's behaviour, until the kernel
has what it needs:

| Kernel work | What waits for it |
|---|---|
| Signals other than KILL | `Terminated` and 143, `kill -TERM`, `trap` on signals |
| File modes and chmod | `cp` keeping `+x`, the execute bit, `mkdir -m`, `cp -p`'s modes (D5) |
| `utimes` | `touch -d`, `-t`, `-r`, `-a` and `-m` |
| Symbolic links | Following and creating them; `test -f link`, `cd link`, `ln -s` |
| `rdev` | `ls -l /dev/null` showing `1, 3` |
| More fds per process, fds 3–9 in `spawn` | `3>`, `2>&3`, deep nesting of redirected loops |
| `exec` | `exec`, and `env` leaving no process behind |
| Stopped processes | `fg`, `bg`, Ctrl-Z, and a background reader stopping |
| `.` resolving in a removed directory | `ls` in a removed cwd |
| Writing the RTC, log levels, a process's arguments and start time | `date -s`, `dmesg -l`, `ps -f`'s CMD and STIME |
| A second writable filesystem | `mv`'s copy-and-remove fallback |

### 10.4 Refused until a later milestone of this gate

These are loud: Relay says `unsupported syntax`, `command not found`, or the
option is refused. The gate's later milestones take them, scripting first:

- **The shell language:** `$(…)` and backquotes, arithmetic, `${…}`
  operators, `$* $$ $! $- $_`, `case`, functions, `local`, `{ }`, `( )`,
  `[[ ]]`, `break` and `continue`, `$'…'`, `+=`, `time`.
- **Built-ins:** `set`, `read`, `shift`, `.` and `source`, `eval`,
  `printf`, `trap`, `type`, `command`, `getopts`, `readonly`, `declare`,
  `history`; `help NAME` and `--help` on built-ins.
- **Running scripts:** `sh -c`, `./x.sh` and `#!`, and `PATH`.
- **Redirection and pipelines:** `&>`, `|&`, `>|`, `<>`, `>&-`, and
  built-ins in pipelines.
- **Command options:** `cp -r` and the other common options of `ls`, `cp`,
  `mv`, `rm`, `mkdir`, `rmdir`, `touch`, `stat`, `df`, `cat`, `head`,
  `tail`, `grep` (with full BRE and ERE), `wc`, `seq`, `uname`, `date`,
  `ps`, `free`, `dmesg`, `env`, `jobs`, `kill`, `wait` and `help`.
- **Missing programs:** `printf`, `yes`, `shutdown`, `halt`.
- **Interactive use:** Ctrl-D, the editor's keys, UTF-8 input, Tab
  completion, history expansion (`!!`), `PS1` and `PS2`.

## 11. Testing

### 11.1 Host unit tests

- **Expansion:** IFS splitting (default, `:`, empty, unset, whitespace and
  non-whitespace runs, joined text, `$@`); globbing over the in-memory
  `Vfs` (each operator, classes, `/`, dot files, `.` and `..`, no match, an
  unreadable directory, sorting, the 64 KiB bound on matches); braces
  (nesting, ranges, padding, letters, literal forms, the bound); tilde
  forms; redirection targets (`ambiguous redirect`).
- **Scripts:** each case of §6, the statuses of §6.5, `check`'s trace and
  transcript as today, and stopping at a syntax error in both.
- **`test`, `[` and `pwd`:**
  - The built-ins are compared with bash's built-ins, case for case,
    covering every operator, the argument-count rules, integers and every
    message.
  - The programs keep their comparison with GNU's (PSG §11.1).
  - The file operators run through `unshare -r`.
- **Commands:**
  - `echo` is compared with bash's built-in.
  - `wc`, `grep` and `clear` are compared with GNU's and ncurses's.
  - `free` is compared with procps run over the same figures: a fake
    `/proc/meminfo` bind-mounted in `unshare -rm`, as plan 2 of milestone 5
    did for other tests.
  - `ps`'s header and widths are compared with procps's own output in a
    pty.
- **Kernel library:** the log stripping CSI sequences; the `EROFS` rule;
  in plan 2, the fault lines and timestamps.
- **Mutation checks** for each guard: the expansion bounds, the stop at a
  syntax error, `check`'s refusal of redirection, `EROFS` at open.

### 11.2 The bash corpus

The corpus (`crates/shell/tests/corpus/`) gains scripts for word splitting,
globbing (each script makes its own files with `mkdir` and `touch`, so the
corpus stays self-contained), braces, tilde forms, `\`-newline, `:`, and a
script that stops at a syntax error. The corpus rule "no unquoted value
holding a blank" (PSG §11.2) goes away. Plan 2 adds the message forms of
§9.1 that a script can show.

### 11.3 QEMU scenarios

- **`checks`** runs every check script with `check`.
- **A new `parity` scenario** covers, on the real disk:
  - `ls /bin/t*` and `echo /bin/[a-c]*`;
  - `for x in $A`;
  - `mkdir -p d/{x,y}`;
  - a script stopping at a syntax error;
  - `sh f > out` and `sh f | cat`;
  - `sh /dev/null`;
  - `>> /bin/ls` refused at open;
  - `dmesg | grep '\[ ok \]'`;
  - `env` with a killed command.
- **Every scenario** that shows the trace of `sh FILE`, `ps`'s or `free`'s
  layout, `relay-sh:` (plan 2) or a kernel `killed:` line (plan 2) changes
  with it.

### 11.4 NUC checks

Plan 3 runs checks 3 to 7, typed as `check checks/check3-a.sh` and so on
(check 7 still starts with `cd checks`). The check scripts themselves do not
change, unless a line's output does. Every `*.nuc.log` is recorded again.

## 12. Build order

| Plan | Pull requests (sketch; the roadmap decides) |
|---|---|
| 1 | The plan and this spec's decision-log item; expansion (§5), with `AGENTS.md`'s "Expansion never splits words"; scripts, `check` and the reader (§6), with every scenario and check that runs a script, the NUC instructions (`README.md`, `docs/hardware-test.md`) and `AGENTS.md`'s note that the check scripts run through `check`; `test`, `[` and `pwd` (§7), with `AGENTS.md`'s list of built-ins and of the commands that are programs; commands and kernel (§8) |
| 2 | The plan; the usage helper, `--help`, `--version` and `argv[0]` (§9.1), with `AGENTS.md`'s rule on refused options; the `sh:` prefix and script locations, one commit, with `AGENTS.md`'s rules on the shell's messages and unsupported syntax; kernel log lines, killed programs and timestamps (§9.2), with `AGENTS.md`'s note on the `killed:` lines in scenarios; the small bugs (§9.3), by group |
| 3 | The plan; version 0.7.0 and the docs that say the milestone is done (`README.md`, `AGENTS.md`'s Status, the Status lines of this spec and the roadmap, `docs/hardware-test.md`'s version lines); the NUC run's transcripts and results-log row, as a draft until the run |

## 13. Risks and mitigations

| Risk | Mitigation |
|---|---|
| The ripple: `sh FILE`'s trace, `relay-sh:` and the kernel's `killed:` lines appear in most scenarios and many tests | Each change lands in one commit of its own, with every place it reaches found by grep; full `cargo xtask ci` after each |
| Word splitting changes what existing scripts do (check scripts, scenarios, tests written for no splitting) | Before the change, audit every unquoted expansion in `rootfs/`, `tests/e2e/` and the shell's tests; quote where the old meaning is wanted, and write it down in the plan |
| Globbing and braces grow memory from what a person types | Both count against `EXPANSION_MAX` while they produce words, before allocating; mutation checks on the bounds |
| Two `test` dialects drift apart | One evaluator with a dialect flag; both comparison suites run on every `cargo xtask unit` |
| `ps` and `free` lose columns tests read | Plan 1 lists every reader of PPID, STATE, MEM and `Heap:`, and moves it before the layout changes |
| The NUC transcripts change in many lines | Plan 1 and 2 edit the `*.nuc.log` files by hand where the NUC would print the same as QEMU (AGENTS.md); plan 3 records them afresh |

## 14. Out of scope for this milestone

Everything in §10.3 and §10.4, the aarch64 port, and new kernel features
beyond §8.5 and §9.2.

## 15. Revisions made during planning

None yet.
