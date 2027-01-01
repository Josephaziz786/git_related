# IntelliJ IDEA Shortcuts & Learnings

Quick reference for IntelliJ IDEA shortcuts, layout controls, and terminal settings on Windows.

---

## Featured Shortcut: `Ctrl + Shift + F12` (Hide All Tool Windows)

In IntelliJ IDEA, **`Ctrl + Shift + F12`** toggles **Hide All Tool Windows** on and off—think of it like a light switch for your workspace.

- **First press:** Collapses all surrounding tool panels—such as the **Project** tree on the left and the **Terminal** at the bottom—so your code editor expands to use almost the entire window.
- **Second press:** Restores all of those panels back to their exact previous sizes and positions.
- **Does not close anything:** None of your open files or running Terminal sessions are closed; they are only hidden from view while you focus on reading or recording code.
- **ThinkPad / laptop tip:** If pressing `Ctrl + Shift + F12` adjusts volume/brightness or does nothing, hold the **`Fn`** key too: **`Ctrl + Shift + Fn + F12`**.

---

## Window & Layout Shortcuts

| Action | Shortcut | Notes |
| :--- | :--- | :--- |
| **Hide All Tool Windows** | `Ctrl + Shift + F12` | Toggle switch: hides/restores Project tree & Terminal so code gets maximum space. *(On ThinkPad, you may need `Ctrl + Shift + Fn + F12`.)* |
| **Zoom Text In / Out** | `Ctrl` + Mouse Wheel | Quickly resize font inside the current editor tab without changing your layout. |
| **Unsplit / Single Full-Width Tab** | Right-click tab → `Unsplit All` | Expands the active file across the full editor width while keeping other files open as tabs. |
| **Distraction Free Mode** | `View → Appearance → Enter Distraction Free Mode` | Full-screen focused view (great for reading or recording). |

---

## Terminal Setup (Git Bash)

To use Bash commands directly inside IntelliJ's built-in Terminal (instead of PowerShell):

1. Open **Settings** (`Ctrl + Alt + S`).
2. Go to **Tools → Terminal**.
3. Set **Shell path** to:
   ```text
   "C:\Program Files\Git\bin\bash.exe" --login -i
   ```
4. Click **Apply** and **OK**, then open a new Terminal tab (`+`).

---

## Tips & Learnings

- **Git commands** (`git status`, `git add`, `git commit`, `git push`) work identically in any terminal.
- **Bash commands** (`ls`, `grep`, `find`, `mv`, `rm`) require Git Bash to be set as IntelliJ's shell path.
- **Quotes for filenames:** Always wrap filenames with spaces or parentheses in double quotes (e.g., `"image_f0a8bb (1).png"`).


------1-1-2027-------------------

## Browse a Past Commit (Read-Only Snapshot in IntelliJ)

Use this when you want to view files from an older commit in normal syntax-highlighted tabs (without the green diff bars).

1. Open the **Git** log at the bottom (**`Alt + 9`**).
2. Right-click directly on the **commit line** (the commit message itself, not a file on the right).
3. Select **Browse Repository at Revision**.
4. In the **Repositories** panel on the left, expand `src` and double-click any file to view it in read-only mode.
   - *How to verify:* The tab title shows `at <commit-hash>` (matching the hash in the bottom-right commit box), and file icons appear **orange/brown** instead of normal blue.
5. **To go back to your live project:** Click the **`×`** on the `Repositories` preview tab, then press **`Alt + 1`** (or click the **Project** folder icon).

### see the image hamid jan.

[Browse Repository at Revision in IntelliJ](../git_related_images/browse-repo-at-revision.png)

----------------











































