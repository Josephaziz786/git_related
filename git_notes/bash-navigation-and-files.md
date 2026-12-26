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
