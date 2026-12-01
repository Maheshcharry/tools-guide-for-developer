# Contributing

Thanks for helping make this guide better! Beginners are welcome — fixing a typo or adding one useful command is a real contribution.

## Ways to help

- Add a command or tool you use often
- Add a missing category (Docker, Kubernetes, AWS, databases…)
- Fix a mistake, broken link or unclear explanation
- Test a command on another OS (macOS, WSL, Cygwin) and note differences

Look for issues labelled **`good first issue`** to get started.

## How to contribute

1. Fork this repository.
2. Create a branch: `git switch -c add-docker-commands`
3. Make your changes (see the format below).
4. Commit: `git commit -m "docs: add common Docker commands"`
5. Push and open a pull request.

New to Git? See [git-github/README.md](git-github/README.md#github-workflow-contributing-to-someone-elses-project).

## Entry format

Each command or tool should have, where possible:

```markdown
## `command-name`

- **Purpose:** What it does, in plain language.
- **When to use it:** The problem it solves.
- **Example:**
  ```bash
  command-name --flag value
  ```
- **Expected result:** What you should see.
- **Warning:** Anything destructive, costly or OS-specific.
- **Docs:** Link to official documentation.
```

## Rules

- **Test before you add.** Only add commands you have run, and say which OS/version.
- **Prefer official docs** for links.
- **Flag danger clearly** with ⚠️ for anything that deletes data, changes infrastructure or costs money.
- **No secrets** — never include real IPs, passwords, tokens or company data in examples.
- One topic per pull request keeps reviews quick.
