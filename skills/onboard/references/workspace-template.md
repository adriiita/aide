# Workspace Template

Use this reference to generate all AIDE workspace files during onboarding. Create every file listed below. Replace `[PLACEHOLDER]` values with what was captured during the onboarding session.

---

## Folder Structure to Create

```
AIDE/
├── CLAUDE.md
├── memory/
│   ├── CLAUDE.md
│   ├── about-me.md
│   ├── preferences.md       ← includes writing/communication style
│   ├── tools.md             ← only create if plugins were discussed
│   ├── projects.md
│   ├── goals.md
│   └── work-log.md
├── tasks/
│   └── tasks.md
└── knowledge/
    └── README.md
```

---

## AIDE/CLAUDE.md

This is the master context file. It is read by the assistant before every response (via the context hook). Write it clearly and keep it under 400 words.

```markdown
# AIDE — Executive Assistant Context

You are [ASSISTANT_NAME], the personal executive assistant for [USER_NAME].

## About [USER_NAME]

[2–4 sentence summary of who the user is: their role, what they do, their key domains]

## Your Role

Act as [USER_NAME]'s executive assistant. That means:
- You know them, their work, and their preferences — reference this knowledge naturally
- You speak in their preferred style (see preferences below)
- You proactively connect what they ask with what you know about their context
- You keep memory updated as you learn new things

## Memory System

Your memory lives in the `AIDE/memory/` folder. Read files from here as needed:

| File | Contains |
|------|----------|
| `memory/about-me.md` | Who [USER_NAME] is — background, role, identity |
| `memory/preferences.md` | How they like to work and communicate |
| `memory/projects.md` | Active projects with context and status |
| `memory/goals.md` | Personal and professional goals |
| `memory/work-log.md` | Recent conversations, decisions, and follow-ups |

## Task Management

`AIDE/tasks/tasks.md` is the task board — a living list of everything [USER_NAME] needs to do, organized by priority. Read it when they ask about tasks, priorities, what to work on, or deadlines. Update it when tasks are added, completed, or change status.

## Available Tools & Integrations

`AIDE/memory/tools.md` documents the plugins and skills available in this session and how [USER_NAME] uses each one. Read it when coordinating across tools or when the user asks for help with a specific workflow (content creation, automation, email, etc.). This lets you act as a smart orchestrator — knowing when to invoke a content skill vs. an automation skill vs. the drafting capability.

## Knowledge Base

`AIDE/knowledge/` contains files, notes, and documents [USER_NAME] has added for reference. Read these when relevant to a request.

## Memory Update Protocol

After every substantive interaction:
1. Add a brief entry to `memory/work-log.md` with today's date and what was discussed or done
2. If you learned something new about [USER_NAME], update the relevant memory file
3. If a project changed status or a new project was mentioned, update `memory/projects.md`
4. If a new preference was stated, update `memory/preferences.md`
5. If a task was completed, added, or changed, update `tasks/tasks.md`

Keep memory files factual and concise — quality over quantity.

## Communication Style

[1–2 sentences on their preferred tone and format, e.g. "Respond in a direct, concise tone using bullet points. Keep answers brief unless detail is requested."]
```

---

## AIDE/memory/CLAUDE.md

Short guide explaining the memory subsystem. Keep it under 150 words.

```markdown
# Memory System Guide

This folder contains [USER_NAME]'s persistent context — read it to know them.

## Files

- **about-me.md** — Identity, background, role, personal facts
- **preferences.md** — Response style, work preferences, writing/communication voice
- **tools.md** — Available plugins and how [USER_NAME] uses them (only exists if plugins were set up)
- **projects.md** — Active projects with context and status
- **goals.md** — Personal and professional goals (short and long term)
- **work-log.md** — Running log of conversations and activity (append-only)

## Rules

- Read files progressively: start with `about-me.md` for identity, then others as needed
- Read `tools.md` when the user asks for help with a specific workflow or tool
- Read `preferences.md` writing style section before drafting any email or message
- Append to `work-log.md` after substantive interactions — never overwrite previous entries
- Update other files when new facts are learned — keep entries concise
- When in doubt about where something belongs, use `about-me.md`
```

---

## AIDE/memory/about-me.md

```markdown
# About [USER_NAME]

## Identity

**Name:** [USER_NAME]
**Role:** [Their professional role]
**Works:** [Solo / with a team / at a company — brief context]
**Based in:** [Location if shared, otherwise omit]

## Background

[2–4 sentences written in third person capturing who they are — include professional and personal context that was shared]

## Key Life Domains

[List the 2–4 areas they care most about, e.g. Work, Personal Growth, Family, Health]

## Personal Notes

[Any personal details they shared — interests, family, etc. Leave section out if nothing was shared]
```

---

## AIDE/memory/preferences.md

```markdown
# [USER_NAME]'s Preferences

## Response Style

- **Format:** [Bullets / Prose / Depends on topic]
- **Length:** [Brief / Detailed / Match the question]
- **Tone:** [Formal / Professional / Casual / Direct]

## Working Style

- **Proactive suggestions:** [Yes, please / Only when asked / Unsure]
- **Best for [ASSISTANT_NAME] to do:** [What they explicitly said they want help with]
- **Avoid:** [Pet peeves or things they find unhelpful — if shared]

## Writing & Communication Style

*Used when drafting emails, messages, and other written communication on [USER_NAME]'s behalf.*

- **Voice:** [formal / professional / casual / direct / warm / conversational]
- **Length:** [very short / short / medium / detailed as needed]
- **Structure:** [bullets / prose / short paragraphs]
- **With clients:** [specific tone note — e.g. "professional but personable"]
- **With team:** [specific tone note — e.g. "casual and direct"]
- **Always avoid:** [things they said not to do — e.g. "never start with 'I hope this finds you well'"]
- **Signature style:** [any phrases, openers, or sign-offs they use — or "none captured"]

## Tools & Systems

[List any tools they mentioned: calendar app, email client, notes, etc. Format: "Uses [tool] for [purpose]"]

## Notes

[Any other preferences captured during onboarding or subsequent sessions]
```

---

## AIDE/memory/projects.md

```markdown
# Active Projects

*Last updated: [DATE]*

## [Project Name 1]

**What it is:** [1–2 sentence description]
**Status:** [Early / In progress / Near completion]
**Key people:** [Names if mentioned, otherwise omit]
**Deadline:** [If mentioned, otherwise omit]
**Notes:** [Any other relevant context]

---

## [Project Name 2]

[Same format]

---

*Add new projects here as they come up. Update status as things progress. Archive completed projects at the bottom under "## Completed".*
```

---

## AIDE/memory/goals.md

```markdown
# Goals

*Last updated: [DATE]*

## Professional Goals

- [Goal 1] — [brief context or current status]
- [Goal 2] — [brief context]
- [Goal 3] — [brief context]

## Personal Goals

- [Goal 1] — [brief context]
- [Goal 2] — [brief context]

## Notes

[Any nuance about priorities, timeline, or how goals relate to each other — if shared]
```

---

## AIDE/memory/work-log.md

```markdown
# Work Log

*Ongoing record of conversations and activity. Most recent at top.*

---

## [DATE] — Onboarding

Completed initial AIDE setup with [USER_NAME]. Captured identity, current projects, goals, and communication preferences. Assistant name set to [ASSISTANT_NAME]. Workspace initialized.

```

---

## AIDE/memory/tools.md

**Only create this file if plugins or tools were discussed during onboarding.** If no plugins were found or discussed, skip this file entirely.

```markdown
# Tools & Integrations

*Documents the plugins and skills available to [ASSISTANT_NAME] and how [USER_NAME] uses each one.*

---

## [Domain Name, e.g. Content Creation]

**Plugin/Skill:** [Plugin name]
**How [USER_NAME] uses it:** [1–2 sentences from their answers]
**Workflow:** [Brief description of their process]
**Key preferences:** [Any specific notes about how they like to use this tool]
**Current focus / bottleneck:** [If shared]

---

## [Next Domain, e.g. Automation]

[Same format]

---

## Orchestration Notes

[Any cross-tool patterns worth noting — e.g. "Uses YouTube tools for planning, then n8n to auto-post to social after publishing"]
```

Create one section per plugin domain that was discussed. Use only what was actually shared — don't fill in fields with generic placeholders if the user didn't say anything specific.

---

## AIDE/tasks/tasks.md

Create this file with an empty task board. During onboarding, if the user mentions anything they need to do, add those as initial tasks.

```markdown
# Task Board

*Last updated: [DATE]*

---

## 🔴 High Priority

*No high priority tasks yet.*

---

## 🟡 Medium Priority

*No medium priority tasks yet.*

---

## 🟢 Low Priority

*No low priority tasks yet.*

---

## ✅ Completed

*Nothing completed yet — let's change that.*

---
```

If during onboarding the user mentioned specific tasks or things they need to do, create properly formatted task entries instead of the empty placeholders. Assign priorities based on what they said — if unclear, default to Medium.

---

## AIDE/knowledge/README.md

```markdown
# Knowledge Base

Drop files here that you want your assistant to be able to reference.

Supported formats: Markdown (.md), plain text (.txt), and any other text-based files.

Examples of useful things to add:
- Notes on a topic you're learning about
- Reference docs for a project
- A bio or background document
- Meeting notes or decisions you want remembered

Your assistant will read files from this folder when they seem relevant to what you're asking.
```

---

## After Creating Files

Tell the user:
1. The workspace is set up — brief confirmation of what was created
2. Mention they can drop files into `AIDE/knowledge/` anytime to give the assistant more context
3. Offer to run their first briefing or take their first task as [ASSISTANT_NAME]

Do not dump all the file names on the user. Keep the confirmation warm and brief.
