# Tools Guide for Developers

A practical, searchable quick-reference library for developers, engineers, students, and anyone working with technology.

## Available guides

| Guide | What's inside |
|---|---|
| [Git and GitHub](git-github/README.md) | Everyday commands, undoing mistakes, fork-and-PR workflow, GitHub CLI |
| [Linux and Shell](linux/README.md) | Files, search, permissions, processes, disk, networking, package managers |
| [AI and Development Tools](ai-tools/README.md) | AI assistants, APIs, local models, automation, content tools |
| [Jira for Beginners](project-management/jira/README.md) | Key terms, Scrum vs Kanban, first project step by step, JQL, GitHub integration |

More categories are on the way — see [Contributing](CONTRIBUTING.md) to add one.

## Why this repository exists

This repository is a reminder of an idea: build one place where you can quickly find useful developer tools, commands, and workflows instead of searching through scattered notes and tutorials every time.

The goal is to document **what a command does, when to use it, how to use it, and how to adapt it for your own needs**. It should be useful both as a quick reference and as a learning resource.

## What you'll find here

The guide will grow to cover tools and technologies across different platforms and tech stacks, including:

- **Git and GitHub** — repositories, branches, commits, pull requests, troubleshooting, and collaboration.
- **Linux and shell** — everyday terminal commands, files and directories, permissions, processes, services, logs, networking, and package management.
- **WSL (Windows Subsystem for Linux)** — setup, distributions, files, networking, and Windows/Linux workflows.
- **Kubernetes** — kubectl commands, pods, deployments, services, namespaces, logs, debugging, and cluster operations.
- **Cloud platforms** — AWS (Amazon Web Services), Google Cloud Platform (GCP), and other cloud services, including CLI commands and common workflows.
- **Containers and DevOps** — Docker, CI/CD, automation, infrastructure, and deployment.
- **Programming and development** — language-specific commands, package managers, build tools, frameworks, and runtime environments.
- **Editors and developer utilities** — VS Code extensions, debugging tools, API clients, database tools, testing utilities, and productivity tools.
- **Networking and troubleshooting** — useful commands for inspecting connectivity, DNS, ports, routes, and system behavior.
- **AI and development tools** — tools that support coding, research, testing, and workflow automation.

This list is a starting point, not a limit. New categories can be added as technologies and needs evolve.

## How each command or tool should be documented

Where possible, each entry should include:

1. **Name or command** — the exact command or tool.
2. **Purpose** — what it does in plain language.
3. **When to use it** — the problem or situation it helps with.
4. **Syntax and examples** — a basic example that can be adapted.
5. **Options and customization** — flags, placeholders, and ways to change the command for a particular task.
6. **Expected result** — what output or behavior to look for.
7. **Warnings and prerequisites** — permissions, destructive effects, costs, or environment-specific requirements.
8. **Official documentation** — a link to the authoritative source when available.

Commands may behave differently depending on the operating system, tool version, permissions, and environment. Check the context before running them.

## Guiding principles

- **Quick to scan:** find the command or tool without reading a long tutorial.
- **Easy to understand:** explain what a command does, not just what to type.
- **Practical:** use real examples and common troubleshooting scenarios.
- **Customizable:** make it clear which values, paths, names, regions, namespaces, or other arguments users can change.
- **Safe:** clearly flag commands that delete data, change infrastructure, expose secrets, or may incur cloud charges.
- **Reliable:** prefer official documentation and note version-specific behavior where relevant.
- **Stack-independent:** organize knowledge across languages, operating systems, cloud providers, and development workflows.

## Suggested structure

```text
tools-guide-for-developer/
├── README.md
├── git-github/
├── linux/
├── wsl/
├── kubernetes/
├── cloud/
│   ├── aws/
│   └── gcp/
├── docker-devops/
├── programming/
├── databases/
├── networking/
├── vscode-editors/
├── debugging-testing/
├── ai-tools/
├── project-management/
│   └── jira/
└── deployment-hosting/
```

This is a proposed structure. Folders can be added or reorganized as the guide grows.

## How to use this guide

1. Open the category that matches the task you're trying to complete.
2. Find the command or tool that fits your situation.
3. Read its purpose, example, options, and warnings.
4. Replace example values with your own paths, names, environments, or configuration.
5. Verify the command against the official documentation and your environment before running it—especially for production systems or destructive operations.

## Contributing and improving

Add useful commands and tools as you discover them. Keep entries clear, tested where practical, and easy for another person to understand. If an entry depends on a particular version or operating system, say so.

Read the [contributing guide](CONTRIBUTING.md) for the entry format and pull request steps. This project is licensed under the [MIT License](LICENSE).

## Official documentation starting points

- [GitHub Docs](https://docs.github.com/)
- [Linux man-pages project](https://www.kernel.org/doc/man-pages/)
- [Microsoft WSL documentation](https://learn.microsoft.com/windows/wsl/)
- [Kubernetes documentation](https://kubernetes.io/docs/)
- [AWS documentation](https://docs.aws.amazon.com/)
- [Google Cloud documentation](https://cloud.google.com/docs)
- [Docker documentation](https://docs.docker.com/)
- [Visual Studio Code documentation](https://code.visualstudio.com/docs)

---

**Vision:** One practical place to understand developer tools, look up commands quickly, learn what they do, and adapt them confidently to real work.
