## Discarding Unwanted Local Changes (`git restore`)

```bash
# Revert a file back to its last committed state
git restore git_related_images/IMG-20260823-WA0001.jpg
```

* **High-Level Summary:** Undoes unstaged local edits to a single file so it matches your last commit again.
* **Word-by-Word Breakdown:**
  * `git restore`: Restores working-tree files from Git history.
  * `git_related_images/...`: The exact file whose local changes you want to throw away.

---

## Squashing Recent Commits Without Losing Files (`git reset --soft`)

```bash
# Undo the top 3 commits while keeping all files staged and untouched
git reset --soft HEAD~3 && \

# Save the combined changes as one single clean commit
git commit -m "Set up 12-topic Markdown structure and root README Table of Contents"
```

* **High-Level Summary:** Moves your branch back 3 commits while keeping all your actual files untouched and already staged, so you can combine messy commits into one clean commit.
* **Word-by-Word Breakdown:**
  * `git reset`: Moves your branch pointer to an earlier commit.
  * `--soft`: Keeps all your files and staged changes intact (nothing is deleted).
  * `HEAD~3`: **Tilde (`~`)**, not a backtick (`` ` ``)—means "3 commits before the current commit (`HEAD`)."
  * `&& \`: Runs the next command only if the first one succeeded.
  * `git commit -m "..."`: Saves the combined snapshot as one fresh commit.