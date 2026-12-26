#### Sometimes it’s hard to understand a few Git commands. What do they actually do and how do they differ when certain flags are used with the commands?

***********

How Does Git Commit Work?
When we modify a file in a working directory, the changes are initially unstaged (not added to index).
We have to add it to the index (staging area) by using git add filename in order to commit the changes.
When we commit using git commit -m “message” all the changes that are added to the index will be committed (saved to the local Git repository).
Finally, the current branch and HEAD will be pointing to the last commit (i.e. the most recent commit).
Before we jump in, take a look at the pictorial representation for the different flags. Refer to this diagram throughout the article whenever needed.

## See the git_reset.png image for this concept
## Git Reset Flow

![Git Reset Flow](images/git_reset.png)

--------------

https://github.com/Josephaziz786/git_related/upload/main/git_related_images

to paste an image from gallery use the above link,  this will upload the image in git_related_images folder. if you want to upload in another folder replace git_related_images folder with the one you want. 


----12/25/2026-------

## Deleting a File and Staging the Deletion (`git rm`)

```bash
# Delete the duplicate README.md inside git_notes/ and stage the deletion
git rm git_notes/README.md
```

* **High-Level Summary:** Deletes a tracked file from your folder **and** automatically stages that deletion for your next commit.
* **Word-by-Word Breakdown:**
  * `git rm`: Git's remove command (deletes the file + runs `git add` on the deletion).
  * `git_notes/README.md`: Path to the file to remove.

---

## Updating GitHub After Rewriting History (`git push --force-with-lease`)

```bash
# Safely update GitHub after squashing or amending already-pushed commits
git push --force-with-lease
```

* **High-Level Summary:** Uploads your rewritten commit history to GitHub while protecting against accidentally overwriting someone else's newer commits.
* **Word-by-Word Breakdown:**
  * `git push`: Uploads local commits to the remote repo (`origin/main`).
  * `--force-with-lease`: Safer alternative to `--force`—it only overwrites GitHub's history if no one else has pushed new commits since you last pulled. *(Use only on personal repos or your own feature branches.)*