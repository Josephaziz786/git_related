## Creating Multiple Empty Files at Once (`touch`)

```bash
# Create multiple empty Markdown files in one command
touch git_notes/git-diff-and-undo.md \
      git_notes/git-merge-rebase-stash.md \
      git_notes/git-remote-and-config.md
```

* **High-Level Summary:** Creates one or more empty files without overwriting anything that already exists.
* **Word-by-Word Breakdown:**
  * `touch`: Creates empty files (or updates the timestamp if a file already exists).
  * `\`: Backslash at the end of a line tells Bash the command continues on the next line.
  * `git_notes/...`: Relative path to where each new file should be created.

---

## Listing Files with Details (`ls -la`)

```bash
# List all files inside git_notes/, including hidden files and details
ls -la git_notes/
```

* **High-Level Summary:** Shows every file and folder inside a directory along with permissions, size, and last-modified date.
* **Word-by-Word Breakdown:**
  * `ls`: List directory contents.
  * `-l`: Long format (shows details like permissions, owner, size, and date).
  * `-a`: All files (includes hidden files starting with a dot `.`).
  * `git_notes/`: Target folder to inspect.

-----------------

## Creating a Folder and File Inside It (`mkdir` + `touch`)

```bash
# Create a new folder on the Desktop (-p skips errors if it already exists)
mkdir -p ~/Desktop/my_folder

# Create an empty file inside that new folder
touch ~/Desktop/my_folder/notes.txt

# One-line shortcut: run the second command only if the first succeeds
mkdir -p ~/Desktop/my_folder && touch ~/Desktop/my_folder/notes.txt
```

- **High-Level Summary:** Safely creates a folder and then creates an empty file inside it—either step-by-step or in a single line.
- **Word-by-Word Breakdown:**
  - `mkdir` : Short for **m**ake **d**irectory—creates a new folder.
  - `-p` : Creates any missing parent folders and skips errors if the folder already exists.
  - `~` : Shortcut for your home folder (do not wrap `~` in double quotes, or Bash won't expand it).
  - `touch` : Creates a new empty file (or updates the timestamp if it already exists).
  - `&&` : "And then"—runs the next command only if the previous one succeeds.

-------------------

### Permanently delete specific files (use quotes for spaces or parentheses)
rm -f image_f0a8bb.png "image_f0a8bb (1).png"

### Safe preview: list all files matching a wildcard pattern BEFORE deleting
ls /tmp/commit_view*.md

### Delete all files matching that wildcard pattern at once
rm -f /tmp/commit_view*.md


12-29-2026-----More on Deleting -----

### Safely Deleting Files (`rm`)

In Git Bash / Linux, `rm` **permanently deletes** files—it does not send them to the Windows Recycle Bin. Always preview first (`ls` before `rm`), quote filenames that contain spaces or parentheses, and avoid `-f` unless you intentionally want silent deletion.

- **`rm -f` is risky by default:** It bypasses confirmation prompts and silences errors. If you make a typo in a path or wildcard, it deletes silently with no way to undo it.
- **Safer alternatives:** Use **`-i`** (interactive) so Bash asks before deleting each file, and **`-v`** (verbose) so you see every file that gets removed.

---

### 1. Delete a single file safely
```bash
# Ask for y/n confirmation before deleting a single file
rm -i image_f0a8bb.png

# Quote filenames that contain spaces or parentheses
rm -i "image_f0a8bb (1).png"
```

### 2. Delete multiple specific files at once
```bash
# Prompt before each file and print the name of each file removed
rm -iv image_f0a8bb.png "image_f0a8bb (1).png" notes.txt
```

### 3. Preview wildcard matches before deleting
```bash
# List every file matching the pattern so you can verify nothing extra is caught
ls /tmp/commit_view*.md
```

### 4. Delete wildcard matches safely (confirm + show each deleted file)
```bash
# Prompt before each match and print each removed filename
rm -iv /tmp/commit_view*.md
```

### 5. Delete an empty folder (`rmdir`)
```bash
# Safely remove a folder (only works if the folder is completely empty)
rmdir old_empty_folder
```

### 6. Delete a folder and everything inside it (`rm -r`)
```bash
# Preview the folder contents first
ls -la old_project/

# Recursively delete the folder and its contents, asking before each item
rm -ir old_project/
```

### 7. Only use `-f` when you intentionally want zero prompts
```bash
# Force delete silently (use sparingly—skips confirmations and hides missing-file errors)
rm -f /tmp/commit_view*.md
```

---

### Flag Quick Reference

| Flag | Meaning | Safety |
| :--- | :--- | :--- |
| `-i` | **Interactive** — asks `y/n` before each file | Safest |
| `-v` | **Verbose** — prints each deleted filename | Helpful |
| `-r` | **Recursive** — deletes a folder and everything inside it | Caution |
| `-f` | **Force** — no prompts, ignores missing files | Risky |

---

### High-Level Summary
Replaces the silent `-f` (force) flag with `-i` (interactive) and `-v` (verbose) so you get a final `y/n` safety check and visible confirmation for every file deleted, while keeping your `ls` preview step and proper quoting.

### Word-by-Word Breakdown
- **`rm`**: Stands for "remove"—permanently deletes files.
- **`rmdir`**: Removes a directory, but refuses to run if anything is still inside it.
- **`-i`**: Interactive mode; prompts you (`remove regular file '...'?`) before deleting each file. Type `y` and Enter to delete, or `n` to skip.
- **`-v`**: Verbose mode; prints out each filename as it is removed so you know what actually happened.
- **`-r`**: Recursive mode; required when deleting a non-empty folder and its nested files/subfolders.
- **`-f`**: Force mode; skips all prompts and ignores errors if a file doesn't exist.
- **`"image_f0a8bb (1).png"`**: Quotes tell Bash to treat the space and parentheses as part of one filename instead of separate arguments or special syntax.
- **`/tmp/commit_view*.md`**: A wildcard (`*`) matching any file in `/tmp/` that starts with `commit_view` and ends with `.md`.

