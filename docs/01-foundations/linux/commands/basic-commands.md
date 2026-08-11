# Basic Linux commands

**Status:** `migrated-draft`  
**Source period:** 2023  
**Technical review:** pending

A compact migration of the legacy terminal and file-navigation command notes.

## Terminal help and history

| Command | Legacy note purpose |
|---|---|
| `clear` | Clear terminal output |
| `history` | Show previously entered commands |
| `whatis <command>` | Show a short description of an installed command |
| `man <command>` | Open the command manual |

## Navigation and files

| Command | Purpose |
|---|---|
| `ls` | List directory contents |
| `cd <path>` | Change directory |
| `pwd` | Print the current working directory |
| `file <path>` | Inspect a file/object type |
| `cat <file>` | Print file contents |
| `find ...` | Search filesystem objects |
| `mount ...` | Mount a filesystem/device/image |

## Examples preserved from the legacy notes

```bash
history 17
whatis wget
man wget
cd /user/test/dir/111
find -type d -name Timeweb
```

## Review backlog

- Validate examples and wording.
- Split destructive/privileged commands from safe inspection commands.
- Add a visual "where am I in the filesystem?" mental model.
- Move operational commands into the Linux cheat sheet where duplication is useful.
