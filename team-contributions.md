# 🤝 Team Collaboration Task

> A hands-on exercise to practice the core GitHub workflow: **Issue → Branch → Commit → Pull Request**.

---

## 👥 Contributors

| # | Name | GitHub Username | Profile |
|---|------|-----------------|---------|
| 1 | Mohamed Hamdy Abdelhamed Saleh | `mohamedhamdysaleh7` | [@mohamedhamdysaleh7](https://github.com/mohamedhamdysaleh7) |
| 2 | Abdulrahman Mohamed Fawzy Ayed | `abdulrahmanmohamed3a-creator` | [@abdulrahmanmohamed3a-creator](https://github.com/abdulrahmanmohamed3a-creator) |

---

## 🎯 Task Requirements

Each contributor must complete **all four** items:

| Task | Mohamed | Abdulrahman |
|------|:-------:|:-----------:|
| 🐛 Create **Issues** | 1 ⬜ | 2 ⬜ ⬜ |
| 🌿 Create **1 Branch** | ⬜ | ⬜ |
| 💾 Make **1 Commit** | ⬜ | ⬜ |
| 🔀 Open **1 Pull Request** | ⬜ | ⬜ |
---

## 🔄 Workflow

```mermaid
flowchart LR
    A[Create Issue] --> B[Create Branch]
    B --> C[Commit Changes]
    C --> D[Open Pull Request]
    D --> E[Review & Merge]
```

---

## 📋 Step-by-Step Guide

### 1️⃣ Create an Issue

1. Go to the repository → **Issues** tab.
2. Click **New issue**.
3. Fill in the title and description, then click **Submit new issue**.

**Example:**

```markdown
Title: Add contributor info file

## Description
Add a file with my name and GitHub username to the project.

## Acceptance Criteria
- [ ] File is created
- [ ] Contains name and username
```

> 📝 Note the issue number (e.g. `#1`). You will need it in step 4.

---

### 2️⃣ Create a Branch

```bash
# Get the latest code
git checkout main
git pull origin main

# Create and switch to your branch
git checkout -b feature/your-name-task
```

**Branch names:**

| Contributor | Branch name |
|-------------|-------------|
| Mohamed | `feature/mohamed-task` |
| Abdulrahman | `feature/abdulrahman-task` |

---

### 3️⃣ Make a Commit

```bash
# Create a file with your info
echo "# Mohamed Hamdy" > mohamed.md

# Stage and commit
git add .
git commit -m "docs: add contributor info file"
```

**Commit message convention:**

| Prefix | Use for |
|--------|---------|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `docs:` | Documentation |
| `chore:` | Maintenance |

```bash
# Push your branch
git push -u origin feature/your-name-task
```

---

### 4️⃣ Open a Pull Request

1. Go to the repository → click **Compare & pull request**.
2. Set: `base: main` ← `compare: your-branch`.
3. Write a title and description.
4. Link your issue using a closing keyword.
5. Click **Create pull request**.

**PR template:**

```markdown
## Summary
Added a contributor info file.

## Changes
- Added `mohamed.md`

## Related Issue
Closes #1

## Checklist
- [x] Branch created
- [x] Commit made
- [x] Issue linked
```

> ✅ Writing `Closes #1` closes the issue automatically when the PR is merged.

---

## ✅ Final Checklist

### Mohamed Hamdy (`mohamedhamdysaleh7`)
- [ ] Issue created
- [ ] Branch created
- [ ] Commit made
- [ ] Pull Request opened

### Abdulrahman Mohamed (`abdulrahmanmohamed3a-creator`)
- [ ] Issue #1 created
- [ ] Issue #2 created
- [ ] Branch created
- [ ] Commit made
- [ ] Pull Request opened (links both issues)

---

## 💡 Best Practices

- Write clear, specific titles.
- One issue = one problem.
- Keep commits small and meaningful.
- Always link the PR to its issue.
- Be respectful in reviews.

---

<p align="center">Made with ❤️ by the team</p>
