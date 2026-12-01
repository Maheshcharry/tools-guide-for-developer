# Git and GitHub

Everyday Git commands, what they do, and when to use them.

> **Tested with:** Git 2.40+ on Linux, macOS and Windows (Git Bash / WSL).
> Official docs: [git-scm.com/docs](https://git-scm.com/docs) · [docs.github.com](https://docs.github.com/)

## Quick reference

| Task | Command |
|---|---|
| Set your name and email (once per machine) | `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"` |
| Start a new repo | `git init` |
| Copy a repo from GitHub | `git clone https://github.com/OWNER/REPO.git` |
| See what changed | `git status` |
| Stage files | `git add FILE` or `git add .` |
| Save a snapshot | `git commit -m "message"` |
| Send commits to GitHub | `git push` |
| Get latest changes | `git pull` |
| Create and switch to a branch | `git switch -c BRANCH` |
| List branches | `git branch -a` |
| View history | `git log --oneline --graph -20` |

---

## `git status`

- **Purpose:** Shows which files are changed, staged, or untracked.
- **When to use it:** Before every `add`, `commit` and `push`, so you know exactly what you're saving.
- **Example:**
  ```bash
  git status
  git status -s      # short, one line per file
  ```
- **Expected result:** Red files = changed but not staged. Green files = staged and ready to commit.

## `git add`

- **Purpose:** Moves changes into the staging area (the "ready to commit" list).
- **Example:**
  ```bash
  git add README.md        # one file
  git add linux/           # a whole folder
  git add -p               # pick changes piece by piece (interactive)
  ```
- **Warning:** `git add .` stages *everything*, including files you may not want (like `.env` with passwords). Add a `.gitignore` first.

## `git commit`

- **Purpose:** Saves the staged changes as a snapshot with a message.
- **Example:**
  ```bash
  git commit -m "docs: add Linux file permission commands"
  git commit --amend       # fix the last commit message (only before pushing)
  ```
- **Tip:** Write messages that say *what* and *why*. A common style is [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`.

## `git switch` / `git branch`

- **Purpose:** Work on a change without touching `main`.
- **Example:**
  ```bash
  git switch -c add-docker-guide    # create + switch
  git switch main                   # go back to main
  git branch -d add-docker-guide    # delete a merged branch
  ```
- **When to use it:** Always make a branch for a new feature or fix, then open a pull request.

## `git push` and `git pull`

- **Purpose:** `push` uploads your commits; `pull` downloads and merges others' commits.
- **Example:**
  ```bash
  git push -u origin add-docker-guide   # first push of a new branch
  git push                              # later pushes
  git pull --rebase                     # update without an extra merge commit
  ```
- **Warning:** Never use `git push --force` on a shared branch like `main` — it can erase other people's work. If you must, prefer `git push --force-with-lease`.

## Undoing things

| Situation | Command | Safe? |
|---|---|---|
| Unstage a file (keep changes) | `git restore --staged FILE` | ✅ |
| Throw away changes in a file | `git restore FILE` | ⚠️ changes are lost |
| Undo a pushed commit safely | `git revert COMMIT_ID` | ✅ creates a new "undo" commit |
| Move back to an older commit, discarding everything after | `git reset --hard COMMIT_ID` | ❌ destructive |

---

## GitHub workflow: contributing to someone else's project

This is the standard flow for open-source contributions:

1. **Fork** the repo on GitHub (button at the top right).
2. **Clone** your fork:
   ```bash
   git clone https://github.com/YOUR-USERNAME/REPO.git
   cd REPO
   git remote add upstream https://github.com/ORIGINAL-OWNER/REPO.git
   ```
3. **Branch:** `git switch -c fix-typo-in-docs`
4. **Change, commit, push:**
   ```bash
   git add .
   git commit -m "docs: fix typo in install guide"
   git push -u origin fix-typo-in-docs
   ```
5. **Open a pull request** on GitHub from your branch to the original repo.
6. **Keep your fork updated:**
   ```bash
   git fetch upstream
   git switch main
   git merge upstream/main
   ```

## GitHub CLI (`gh`)

[GitHub CLI](https://cli.github.com/) lets you do GitHub tasks from the terminal.

```bash
gh auth login                       # sign in once
gh repo clone OWNER/REPO
gh pr create --fill                 # open a PR from the current branch
gh pr list
gh issue list --label "good first issue"
```

## Useful links

- [Pro Git book (free)](https://git-scm.com/book/en/v2) — the complete Git guide
- [GitHub Skills](https://skills.github.com/) — free interactive courses
- [Oh Shit, Git!?!](https://ohshitgit.com/) — plain-English fixes for common mistakes
- [Learn Git Branching](https://learngitbranching.js.org/) — visual, in-browser practice
