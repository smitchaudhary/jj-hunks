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

Hunk IDs use the format `file:@-old,len+new,len` based on the diff's `@@` headers. IDs refer to the exact diff snapshot from `list` — re-run `list` after any change to the working copy to get fresh IDs. IDs are unique per file: the file part is required, since two files can share identical coordinates (e.g. two new files both start at `@-0,0+1,N`).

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

### `jj-hunks split --edit` / `jj-hunks split --apply <file>`

Hunk IDs cannot split *within* a hunk: two logical changes that landed in one contiguous insertion (e.g. an agent inserted two unrelated blocks of lines next to each other) form a single hunk. For those cases, split by editing the diff:

```sh
# Phase 1: dump the working copy diff to a temp file and print its path
jj-hunks split --edit

# Phase 2: edit the file — delete the lines you do NOT want in the child change.
# Stale @@ header counts after deletion are fine; git apply --recount fixes
# them on application. Keep removed (-) lines with their adjacent added (+)
# lines: a diff's context must be contiguous, so some lines cannot be
# separated without breaking the patch.
jj-hunks split --apply /tmp/jj-hunks-edit.12345 -m "description of the child"
```

`--apply` validates that the edited patch is a strict subset of the current working copy diff — every line must appear in the original, in order. Reordering or inventing lines is rejected. The parent keeps everything not in the edited patch; the child gets the edited patch.

Two mechanical rules make this safe:

- **Matched added lines** are removed from the parent's patch.
- **Removed lines are kept in the parent** whenever the hunk has other unmatched changes: dropping them would leave gaps in the hunk's context, making the remaining patch unapplyable.

Splits that cannot form valid patches (e.g. selecting an added line but not the removed line it replaced) fail loudly via `git apply --check`.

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
4. Apply remaining hunks to working change using `git apply --recount`
5. Create empty child change: `jj new`
6. Restore child to clean base: `jj restore --from @--`
7. Apply selected hunks to child using `git apply --recount`

This is equivalent to a non-interactive `jj split -i`.

## License

MIT
