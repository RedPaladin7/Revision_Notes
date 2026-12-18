# Makefile Cheat Sheet

A **Makefile** tells `make` how to build a project: which files depend on which, and what commands produce them. `make` compares timestamps and rebuilds only what is out of date.

## Rule syntax

```make
target: prerequisites
	recipe
```

- **target**: the file to produce (or an action name like `clean`)
- **prerequisites**: files it depends on; if any is newer than the target, rebuild
- **recipe**: shell commands. Each line **must start with a tab**, not spaces

`make` with no arguments builds the **first** target. `make name` builds a specific one.

## Variables

```make
CC = gcc
CFLAGS = -Wall -Wextra -g

prog: main.o util.o
	$(CC) -o $@ $^
```

| Flavor | Meaning |
|---|---|
| `=` | lazily evaluated |
| `:=` | evaluated immediately (safer default) |
| `?=` | set only if not already set |

## Automatic variables

| Variable | Meaning |
|---|---|
| `$@` | the target |
| `$<` | the first prerequisite |
| `$^` | all prerequisites |

## Pattern and implicit rules

```make
%.o: %.c
	$(CC) $(CFLAGS) -c -o $@ $<
```

GNU Make has this built in, so you can declare extra dependencies with **no recipe**:

```make
main.o util.o: util.h
```

## Phony targets

```make
.PHONY: clean
clean:
	rm -f prog *.o
```

## Complete beginner example

```make
CC = gcc
CFLAGS = -Wall -Wextra -g

prog: main.o util.o
	$(CC) -o $@ $^

main.o util.o: util.h

.PHONY: clean
clean:
	rm -f prog *.o
```

## Header dependencies

Make does **not** read `#include`. If a header isn't listed as a prerequisite, editing it won't trigger a rebuild, leaving stale object files.

- Small project: list headers by hand (`a.o b.o: songs.h`)
- Larger project: let the compiler generate them:

```make
CFLAGS += -MMD -MP
-include main.d util.d
```

## Caveats

1. **Tabs, not spaces** in recipes (`*** missing separator` means this).
2. **Missing header dependencies** cause stale builds.
3. **Timestamps drive everything**; if in doubt, `make clean && make`.
4. **Each recipe line runs in its own shell**: use `cd dir && cmd` on one line.
5. **`$` is special**: write `$$HOME` for shell variables.
6. **Only the first target is the default**; conventionally name it `all`.
7. **A failing command stops the build** (prefix with `-` to ignore errors).
8. **Commands are echoed**; prefix with `@` to hide.
9. **Portability**: `%` rules and `$(wildcard ...)` are GNU extensions.

## Quick test

```
make          # builds prog
make          # "up to date"
touch util.h  # simulate editing the header
make          # rebuilds dependents and relinks
make clean    # removes build outputs
```
