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