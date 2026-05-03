# jj-hunks

Non-interactive selective hunk splitting for jj. Designed for use by AI agents and scripts.

~~Inspired by~~ Copied from [git-hunks](https://github.com/rockorager/git-hunks).

## Problem

jj's `jj split -i` is interactive — it opens a diff editor and requires manual input. For AI agents and automated scripts, there's no way to programmatically select specific hunks and split them into separate changes.

`jj-hunks` fills this gap by exposing stable, deterministic hunk IDs that can be referenced by scripts and agents.

## Commands

### `jj-hunks list`

List all hunks in the working change with stable IDs:

```sh
$ jj-hunks list
hello.py:@-1,7+1,12
@@ -1,7 +1,12 @@
 #!/usr/bin/env python3

-def greet(name, excited=False):
+def greet(name, excited=False, loud=False):
+    """Greet someone by name."""
     msg = f"Hello, {name}!"
 ...
---
hello.py:@-20,8+26,8
@@ -20,8 +26,8 @@
 # ======================================================================


-def multiply(a, b):
-    return a * b
+def multiply(a, b, c=1):
+    return a * b * c
 ...
---
```

Hunk IDs use the format `file:@-old,len+new,len` based on the diff's `@@` headers, so they remain stable even as other hunks are processed.

### `jj-hunks split [options] <hunk-id> [<hunk-id> ...]`

Extract selected hunks into a new child change:

```sh
$ jj-hunks split -m 'multiply: add optional c param' 'hello.py:@-20,8+26,8'
Split complete:
  Parent (@-): kept remaining hunks
  Child (@):   extracted selected hunks
  Message:     multiply: add optional c param
```

The current working change (`@`) keeps the remaining (unselected) hunks. A new child change is created containing only the selected hunks. If `-m` is provided, the child gets that description; otherwise no description is set.

Options:
- `-m <msg>` — Set the description for the new child change

### Workflow

```sh
# Make some changes
# ... edit files ...

# See what hunks are available
jj-hunks list

# Split a specific hunk into a separate change
jj-hunks split -m "description of the hunk" 'path/to/file:@-10,6+10,7'

# The parent has the remaining changes, the child has the selected hunk
# Continue working on each independently
```

## Installation

```sh
make install
```

Or to install to a different prefix:

```sh
make PREFIX=~/.local install
```

## How it works

`jj-hunks` uses a 7-step process:

1. Capture the full diff: `jj diff --git`
2. Parse into hunks and split into selected/remaining patches
3. Restore working change to clean base: `jj restore --from @-`
4. Apply remaining hunks to working change using `patch`
5. Create empty child change: `jj new`
6. Restore child to clean base: `jj restore --from @--`
7. Apply selected hunks to child using `patch`

This is equivalent to a non-interactive `jj split -i`.

## License

MIT
