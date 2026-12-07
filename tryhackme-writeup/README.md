
# TryHackMe — Linux Fundamentals: Basic Commands

## Overview

This section covers basic Linux commands, navigating directories, reading files, searching text, and combining commands.

## 1. Basic Linux Commands

### `whoami` — Current user

```bash
whoami
```
Displays the username of the current user.

### `echo` — Print text

```bash
echo "TryHackMe"
```
Prints text to the terminal.

### `ls` — List files

```bash
ls
```
Lists files and directories in the current directory.

### `cd` — Change directory

```bash
cd folder1
```
Moves into the `folder1` directory.

### `cat` — Read files

```bash
cat passwords.txt
```
Displays the contents of a file.

```bash
cat thm
```
Displays the contents of the file named `thm`.

### `grep` — Search text

```bash
grep THM access.log
```
Searches `access.log` for lines containing `THM`.

## 2. Command Operators

Operators allow us to combine commands and control how they run.

| Operator | Description |
|---|---|
| `&` | Runs a command in the background. |
| `&&` | Runs the second command after the first finishes successfully. |

Example:

```bash
echo "Hello" && echo "World"
```

Both commands run in order.

## 3. Output Redirection

Redirection allows us to save command output into a file.

| Operator | Description |
|---|---|
| `>` | Saves output and overwrites existing content. |
| `>>` | Saves output by appending to existing content. |

### Example 1: Create or overwrite a file

```bash
echo "TryHackMe" > thm
```

Creates a file named `thm` containing `TryHackMe`.

### Example 2: Append to a file

```bash
echo "thm" >> thm
```

Adds `thm` to the end of the file without deleting previous content.

### Example 3: Check the file

```bash
cat thm
```

Output:

```text
TryHackMe
thm
```

## 4. Key Takeaways

- `whoami` — Shows the current user.
- `echo` — Prints text.
- `ls` — Lists files and directories.
- `cd` — Changes directories.
- `cat` — Displays file contents.
- `grep` — Searches for matching text.
- `&` — Runs a command in the background.
- `&&` — Runs the next command after successful completion of the first.
- `>` — Overwrites file content.
- `>>` — Appends to file content.

## 5. Screenshots

| Screenshot | Description |
|---|---|
| 01 | Checking the user and printing text |
| 02 | Listing files and reading file contents |
| 03 | Searching access logs using grep |
| 04 | Reading the `thm` file |

## Reflection

I learned how to use basic Linux commands to navigate directories, read files, search text, and save command output.

These commands are useful for working with the Linux terminal.

---

*Notes based on my own practice in the TryHackMe training environment.*
