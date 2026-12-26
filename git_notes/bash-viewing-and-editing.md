## Opening a File in Its Default Windows App (`start`)

```bash
# Open README.md in IntelliJ IDEA (or its default Windows app)
start README.md
```

* **High-Level Summary:** Launches a file from Git Bash using whatever Windows program is set as its default viewer/editor.
* **Word-by-Word Breakdown:**
  * `start`: Windows/Git Bash command that hands a file over to Windows to open.
  * `README.md`: The file to open from the current folder.

---

## Writing Multi-Line Text into a File (`cat << 'EOF' > file`)

```bash
# Overwrite README.md with everything between the EOF markers
cat << 'EOF' > README.md
# Title
Some text here.
EOF
```

* **High-Level Summary:** Replaces a file's contents with a full block of multi-line text directly from the terminal—no editor needed.
* **Word-by-Word Breakdown:**
  * `cat`: Reads and outputs text.
  * `<< 'EOF'`: "Here-document" marker—tells Bash to keep reading lines until it sees `EOF` on its own line. Single quotes around `'EOF'` stop Bash from expanding special symbols like `$` or backticks.
  * `> README.md`: Redirects the text into `README.md` (overwriting what was there before).