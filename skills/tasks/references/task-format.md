# Task Format Reference

The canonical format for `AIDE/tasks/tasks.md`. Follow this exactly when creating or editing task files.

---

## Full File Structure

```markdown
# Task Board

*Last updated: [DATE]*

---

## 🔴 High Priority

### [TASK-001] Task title here

**Status:** Todo
**Due:** 2026-02-25
**Project:** Project Name
**Description:** Clear description of what needs to be done and why it matters.
**Blocker:** —

---

### [TASK-002] Another high priority task

**Status:** In Progress
**Due:** No deadline
**Project:** —
**Description:** What this involves.
**Blocker:** —

---

## 🟡 Medium Priority

### [TASK-003] Medium priority task

**Status:** Blocked
**Due:** 2026-03-01
**Project:** Project Name
**Description:** What this task is about.
**Blocker:** Waiting for client feedback on design mockups.

---

## 🟢 Low Priority

### [TASK-004] Low priority task

**Status:** Todo
**Due:** No deadline
**Project:** —
**Description:** Nice to have, can do when there's breathing room.
**Blocker:** —

---

## ✅ Completed

### [TASK-000] Setup AIDE workspace

**Completed:** 2026-02-18
**Project:** —

---
```

---

## Field Reference

| Field | Required | Values | Notes |
|-------|----------|--------|-------|
| `Status` | Yes | `Todo` / `In Progress` / `Blocked` / `Done` | Done tasks go in Completed section |
| `Due` | Yes | `YYYY-MM-DD` or `No deadline` | Always use ISO date format |
| `Project` | Yes | Project name or `—` | Match names from `AIDE/memory/projects.md` exactly |
| `Description` | Yes | Plain text, 1–3 sentences | Can be a single sentence for simple tasks |
| `Blocker` | Yes | Description or `—` | If blocked, write what the blocker is — not just "yes" |

---

## Priority Sections

Tasks must always live in one of these sections:

- `## 🔴 High Priority` — urgent or critical work; things that are due soon or blocking others
- `## 🟡 Medium Priority` — important but not on fire; can wait a few days
- `## 🟢 Low Priority` — nice to have; revisit when other things are clear
- `## ✅ Completed` — done tasks; recent ones at top, older ones lower

**Moving tasks between sections**: When priority changes, cut the entire task block (from `###` to the `---` separator) and paste it into the correct section.

---

## Task ID Rules

- Format: `TASK-XXX` where XXX is a 3-digit zero-padded number (001, 002, ... 099, 100)
- IDs are sequential and never reused
- Completed tasks keep their original ID
- To find the next ID: scan all tasks (including completed) for the highest ID number, then increment

---

## Status Transitions

```
Todo → In Progress → Done
         ↓               ↑
       Blocked → (unblocked) → In Progress → Done
```

A task should only be "In Progress" if it's actively being worked on. If waiting on something, mark it "Blocked" with a blocker description.

---

## Overdue Marker

When displaying tasks to the user (not in the file itself), mark overdue tasks visually:

- Past due date and status is Todo or In Progress → show ⚠️ before the title
- Due today → show 📅 before the title

Do not write ⚠️ or 📅 into the file — these are display-only markers.

---

## Empty Task Board Template

Use this when creating `tasks.md` for the first time:

```markdown
# Task Board

*Last updated: [DATE]*

---

## 🔴 High Priority

*No high priority tasks.*

---

## 🟡 Medium Priority

*No medium priority tasks.*

---

## 🟢 Low Priority

*No low priority tasks.*

---

## ✅ Completed

*Nothing completed yet — let's change that.*

---
```

---

## Archive Format

`AIDE/tasks/archive.md` uses the same format as `tasks.md` but only contains completed tasks older than 2 weeks. Tasks are moved here from the `## ✅ Completed` section when the user approves an archive operation.
