# SHELL

A functional Unix shell reimplementing the core behavior of **tcsh**, built as part of the 42sh project.

## Overview

42sh is a command-line interpreter written in C that replicates the essential features of a modern Unix shell. It parses, expands, and executes commands while managing processes, jobs, and the shell environment, closely following the behavior of `tcsh`.

## Features

- **Command execution** - runs binaries from `PATH`, absolute paths, and relative paths
- **Built-in commands** - `cd`, `setenv`, `unsetenv`, `exit`, `echo`, and more
- **Pipes** - chain commands with `|`
- **Redirections** - input/output redirection with `<`, `>`, `>>`, `<<` (heredoc)
- **Logical operators** - `&&`, `||`, and `;` for command sequencing
- **Parentheses** - group commands for subshell execution
- **Globbing** - wildcard expansion with `*`, `?`, `[...]`
- **Environment management** - read, set, and unset environment variables
- **Local variables** - shell variable assignment and expansion
- **Aliases** - define and expand command aliases
- **History** - recall and reuse previous commands
- **Signal handling** - clean handling of `SIGINT`, `SIGQUIT`, and others
- **Job control** - background execution and process management
- **Inhibitors** - proper handling of quotes (`'`, `"`) and backslash escaping

## Build

```sh
make
```

This produces the `shell` executable. Other available targets:

```sh
make clean      # remove object files
make fclean     # remove object files and the binary
make re         # rebuild from scratch
```

## Usage

Launch the shell interactively:

```sh
./shell
```

Or pipe commands directly:

```sh
echo "ls -l | grep .c" | ./shell
```

### Examples

```sh
> ls -la | grep ".c" > sources.txt
> setenv NAME value
> echo $NAME
> cd /tmp && pwd
> (echo a; echo b) | wc -l
```

## Built With

- **C** — core implementation
- **Make** — build system
