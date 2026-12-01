# Jira for Beginners

A simple, step-by-step guide to Jira: what it is, the words you'll hear, and how to use it on your first day.

> **Applies to:** Jira Cloud (the web version at `yourname.atlassian.net`). Menus can move as Atlassian updates the product; if a button isn't where this guide says, use the search bar at the top.
> Official docs: [support.atlassian.com/jira-software-cloud](https://support.atlassian.com/jira-software-cloud/)
> Last reviewed: December 2026.

---

## 1. What is Jira? (in one minute)

Jira is a **to-do list for teams**. Every piece of work becomes a card (called an **issue**). Each card says:

- **what** needs to be done,
- **who** is doing it,
- **what state** it's in (To Do → In Progress → Done),
- **when** it's due.

Instead of asking "Did anyone fix the login bug?" on WhatsApp, everyone looks at the Jira board.

### Who uses it?

| Role | How they use Jira |
|---|---|
| Developers | Pick up tasks, track bugs, link code commits |
| Testers / QA | Report bugs with steps to reproduce |
| Project managers | Plan sprints, see progress, spot delays |
| Support / operations teams | Track tickets and incidents |
| Students and solo learners | Organise projects, learning goals, side hustles |

### Why it's useful for beginners

- Most software and IT companies use Jira — knowing it is a resume skill.
- It teaches you to **break big work into small steps**.
- It's **free for up to 10 users**, so you can practise on your own projects.

---

## 2. The words you need to know

| Word | Simple meaning | Example |
|---|---|---|
| **Project** | A container for all work on one product or goal | "Website Launch" |
| **Issue** | One card = one piece of work | "Add contact form" |
| **Issue key** | The card's unique ID: project code + number | `WEB-12` |
| **Epic** | A big goal made of many issues | "User accounts" |
| **Story** | A feature, written from the user's view | "As a visitor, I can sign up with email" |
| **Task** | A normal job to be done | "Set up hosting" |
| **Bug** | Something broken that needs fixing | "Login button does nothing on mobile" |
| **Subtask** | A small step inside an issue | "Write the HTML", "Add validation" |
| **Assignee** | The person doing the work | You |
| **Reporter** | The person who created the issue | Your manager |
| **Status** | Where the issue is right now | To Do / In Progress / Done |
| **Workflow** | The path of statuses an issue moves through | To Do → In Progress → In Review → Done |
| **Board** | The screen showing cards in columns by status | |
| **Backlog** | The list of all work not started yet | |
| **Sprint** | A fixed time box (usually 1–2 weeks) to finish chosen issues | "Sprint 3: 1–14 Dec" |
| **Priority** | How urgent it is | Highest, High, Medium, Low |
| **Story points** | A rough size estimate (not hours) | 1, 2, 3, 5, 8 |

**How they fit together:**

```text
Project  (Website Launch)
└── Epic  (User accounts)
    ├── Story  (Sign up with email)   WEB-12
    │   ├── Subtask  (Build form)
    │   └── Subtask  (Send welcome email)
    ├── Task   (Set up database)      WEB-13
    └── Bug    (Password reset fails) WEB-14
```

---

## 3. Scrum or Kanban? Pick your board type

When you create a project, Jira asks which template you want. The two common ones:

| | **Kanban** | **Scrum** |
|---|---|---|
| Idea | Continuous flow — pull the next card when you're free | Work in fixed sprints (e.g. 2 weeks) |
| Best for | Support, operations, solo projects, beginners | Product teams shipping features on a schedule |
| Planning | No sprints, just a prioritised list | Sprint planning, sprint review, retrospective |
| **Start with** | ✅ **This one if you're new** | Once you're comfortable |

---

## 4. Step-by-step: your first Jira project

### Step 1 — Create a free account

1. Go to [atlassian.com/software/jira/free](https://www.atlassian.com/software/jira/free).
2. Sign up with your email or Google account.
3. Choose a site name — this becomes `yoursite.atlassian.net`.

### Step 2 — Create a project

1. Click **Projects → Create project**.
2. Choose **Kanban** (recommended for your first project).
3. Choose **Team-managed** (simpler settings, you control everything).
4. Name it, e.g. `Learning Tracker`. Jira creates a key like `LT`.

### Step 3 — Create your first issue

1. Click **+ Create** at the top.
2. Fill in:
   - **Issue type:** Task
   - **Summary:** a short, clear title — `Learn basic Git commands`
   - **Description:** details, links, what "done" means
   - **Assignee:** yourself
   - **Priority:** Medium
3. Click **Create**. Your card appears as `LT-1`.

> **Good summary:** "Fix login button not responding on Android Chrome"
> **Bad summary:** "Login issue"

### Step 4 — Move it across the board

1. Open **Board**.
2. **Drag** your card from **To Do** to **In Progress** when you start.
3. Drag it to **Done** when finished.

That's the core of Jira. Everything else builds on this.

### Step 5 — Break big work into subtasks

1. Open an issue.
2. Click **Add subtask** (or **Create subtask**).
3. Add small steps: `Install Git`, `Practise commit`, `Push to GitHub`.

### Step 6 — Add a comment

Comments keep the conversation on the card instead of in chat apps.

- Type in the **Comment** box at the bottom of an issue.
- Mention a teammate with `@name` — they get notified.

### Step 7 — Group work with an epic

1. Create an issue with type **Epic**, e.g. `Become job-ready in Linux`.
2. Open other issues and set their **Parent** to that epic.
3. Now you can see overall progress of the big goal.

---

## 5. A day using Jira at work

1. **Morning:** open your board, filter to **Only my issues**.
2. **Pick** the highest-priority card in To Do, move it to **In Progress**.
3. **Work**, adding comments with progress or blockers.
4. **Blocked?** Comment who/what you're waiting for, flag the issue (⋯ → **Add flag**).
5. **Finished?** Move to **Done** (or **In Review** if someone checks your work).
6. **Daily stand-up:** use the board to say what you did, what's next, what's blocking you.

---

## 6. Searching with JQL (Jira Query Language)

JQL lets you find issues with simple "rules". Open **Filters → View all issues**, switch to **JQL**, and type:

| Find… | JQL |
|---|---|
| My open work | `assignee = currentUser() AND statusCategory != Done` |
| All bugs in a project | `project = LT AND issuetype = Bug` |
| High-priority items | `priority in (Highest, High)` |
| Created in the last 7 days | `created >= -7d` |
| Overdue items | `duedate < now() AND statusCategory != Done` |
| Text search | `text ~ "login"` |
| Sort newest first | `project = LT ORDER BY created DESC` |

**Pattern:** `field operator value`, joined with `AND` / `OR`.
Save a search with **Save filter** to reuse it.

Docs: [JQL reference](https://support.atlassian.com/jira-software-cloud/docs/use-advanced-search-with-jira-query-language-jql/)

---

## 7. Handy keyboard shortcuts

| Key | Action |
|---|---|
| `c` | Create a new issue |
| `/` | Jump to search |
| `g` then `d` | Go to dashboard |
| `a` | Assign the open issue |
| `i` | Assign the open issue to yourself |
| `?` | Show all shortcuts |

---

## 8. Connect Jira with GitHub

When you link them, Jira shows the commits, branches and pull requests for each issue.

1. In Jira, go to **Apps → Explore more apps**, search **GitHub for Jira**, and install it.
2. Connect your GitHub account and choose the repositories.
3. **Put the issue key in your branch names and commit messages:**

```bash
git switch -c LT-5-add-docker-guide
git commit -m "LT-5 add Docker basics guide"
```

Jira automatically links that branch and commit to issue `LT-5`.

Docs: [Integrate Jira with GitHub](https://support.atlassian.com/jira-cloud-administration/docs/integrate-with-github/)

---

## 9. Beginner mistakes to avoid

- ❌ **Vague titles** like "Fix bug" → ✅ say what, where and when it breaks.
- ❌ **Huge issues** that take weeks → ✅ split into pieces of 1–2 days.
- ❌ **Forgetting to move cards** → the board stops being trusted. Update status as you go.
- ❌ **Discussing in chat only** → ✅ put decisions in issue comments so they're findable later.
- ❌ **Too many custom fields and statuses** at the start → ✅ keep the default workflow until it hurts.

### How to write a good bug report

```text
Summary:   Login button does nothing on Android Chrome

Steps to reproduce:
1. Open the site on Android, Chrome 120
2. Enter a valid email and password
3. Tap "Log in"

Expected:  User is logged in and sees the dashboard
Actual:    Nothing happens; no error shown
Extra:     Works on desktop Chrome. Screenshot attached.
```

---

## 10. Practice exercise (30 minutes)

Do this once and you'll understand Jira better than reading any tutorial:

1. Create a free Jira site and a **Kanban** project called `My Learning`.
2. Create an **epic**: `Learn developer tools`.
3. Create 5 **tasks** under it — one for each guide in this repo (Git, Linux, AI tools, Jira, plus one of your choice).
4. Add 2 **subtasks** to the Git task.
5. Move one task to **In Progress** and one to **Done**.
6. Write a JQL search that shows only your unfinished tasks, and save it as a filter.
7. Bonus: connect GitHub and make a commit with an issue key in the message.

---

## 11. Free plan at a glance

The Jira Free plan includes up to **10 users** and **2 GB** of storage with community support, with no time limit. Check the current details on the [official pricing page](https://www.atlassian.com/software/jira/pricing).

## Useful links

- [Jira Cloud documentation](https://support.atlassian.com/jira-software-cloud/)
- [Atlassian University — free Jira courses](https://university.atlassian.com/)
- [Atlassian Agile Coach — Scrum, Kanban and sprints explained](https://www.atlassian.com/agile)
- [Atlassian Community — ask questions](https://community.atlassian.com/)
