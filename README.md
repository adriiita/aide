# AIDE — Personal Executive Assistant Plugin

A Claude Cowork plugin that turns Claude into your personal executive assistant. AIDE remembers who you are, what you're working on, how you like to work, and uses that context in every conversation. It also manages your tasks, tracks deadlines, tells you what to focus on, and drafts communications in your voice.

**No external services. No API keys. No command line. Everything lives in a folder on your computer.**

---

## Installation

### Option A: Install from ZIP (Cowork) ← Easiest

1. Download `aide.zip` from this repository (Releases tab or direct download)
2. Open **Claude Cowork** on your desktop
3. Go to **Plugins** → **Install from file**
4. Select the downloaded `aide.zip`
5. Done — the plugin installs automatically

### Option B: Install from folder (Cowork)

1. Clone or download this repository
2. Open **Claude Cowork** on your desktop
3. Go to **Plugins** → **Install from folder**
4. Select this `aide-plugin` folder (the one containing `.claude-plugin/plugin.json`)
5. Done

### Option C: Manual install (Claude Code CLI)

1. Clone this repository
2. Copy the contents to your Claude plugins directory:
   - macOS/Linux: `~/.claude/plugins/aide/`
   - Windows: `%APPDATA%\Claude\plugins\aide\`
3. Restart Claude Code

---

## Quick Start

After installing, run setup once:

```
/onboard
```

This starts a 5-minute conversation where AIDE learns who you are, what you're working on, your goals, and how you like to communicate. It creates your personal memory workspace in your selected folder. After that, every conversation is personalized.

---

## Commands

### Memory & Identity

| Command | What it does |
|---|---|
| `/onboard` | First-time setup. Detects installed plugins and asks how you use them. |
| `/briefing` | Personalized executive briefing: projects, goals, recent activity, suggested focus. |
| `/update-memory [what to remember]` | Store something new — a preference, project update, or personal fact. |
| `/recall [query]` | Ask what your assistant knows about your projects, goals, or preferences. |

### Task Management

| Command | What it does |
|---|---|
| `/tasks` | View your task board. Filters: `today`, `high`, `blocked`, `all`, or a project name. |
| `/add-task [description]` | Add a task. Include priority and due date for instant capture. |
| `/prioritize` | Smart recommendation on what to focus on now, based on tasks + goals + recent activity. |

### Communication

| Command | What it does |
|---|---|
| `/draft [context]` | Draft an email or message in your voice. Paste an email to reply to, or describe what you need. Never sends without your explicit confirmation. |

---

## How It Works

AIDE creates a folder called `AIDE/` inside your selected workspace. Everything lives there as plain text files — no database, no cloud account, no sync service needed.

```
AIDE/
├── CLAUDE.md              ← Master context (loaded before every message)
├── memory/
│   ├── about-me.md        ← Who you are
│   ├── preferences.md     ← How you work + your writing style
│   ├── tools.md           ← Your installed plugins and workflows (if set up)
│   ├── projects.md        ← Active projects
│   ├── goals.md           ← Your goals
│   └── work-log.md        ← Running log of conversations
├── tasks/
│   └── tasks.md           ← Your task board (priority, due dates, blockers)
└── knowledge/             ← Drop any reference files here
```

A context hook loads `AIDE/CLAUDE.md` automatically before every message — so the assistant always knows who it's talking to without you re-explaining anything.

You can edit any of these files directly in any text editor. Changes take effect immediately.

---

## Skills

AIDE includes 6 skills that power the commands and activate naturally in conversation:

| Skill | What it does |
|---|---|
| `onboard` | Interactive setup with plugin discovery across installed tools |
| `tasks` | Full task management: add, update, complete, archive, prioritize |
| `draft` | Email and message drafting in your voice, with style memory |
| `briefing` | Personalized status overview using all memory files |
| `update-memory` | Stores new information in the right memory file |
| `recall` | Searches memory and surfaces relevant context |

---

## Plugin Discovery

During `/onboard`, AIDE silently scans what other plugins you have installed and asks contextual questions about how you use each one. If you have YouTube content tools, n8n automation, or product tools installed, AIDE learns your workflows and stores them in `AIDE/memory/tools.md` — letting it act as a context-aware orchestrator across your full toolkit.

---

## Known Limitations

- **No scheduled triggers**: Claude Cowork doesn't support cron jobs yet. AIDE is on-demand — you start the conversation. For fully automated scheduled tasks, pair with n8n.
- **Single conversation interface**: Not designed for managing parallel channels simultaneously.
- **Grows with use**: Memory improves over time. The more you use it, the more personalized it gets.

---

## Repository Structure

```
aide-plugin/
├── .claude-plugin/
│   └── plugin.json               ← Plugin manifest (name, version, hooks path)
├── commands/
│   ├── onboard.md
│   ├── briefing.md
│   ├── update-memory.md
│   ├── recall.md
│   ├── tasks.md
│   ├── add-task.md
│   ├── prioritize.md
│   └── draft.md
├── skills/
│   ├── onboard/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── onboarding-questions.md    ← Full question guide per domain
│   │       └── workspace-template.md     ← All memory file templates
│   ├── tasks/
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── task-format.md            ← Task board format spec
│   ├── draft/SKILL.md
│   ├── briefing/SKILL.md
│   ├── update-memory/SKILL.md
│   └── recall/SKILL.md
├── hooks/
│   └── hooks.json                ← UserPromptSubmit hook (context loader)
└── README.md
```

---

## Contributing

PRs welcome. To add a new skill:
1. Create `skills/your-skill/SKILL.md` with proper YAML frontmatter (`name`, `description`, `version`)
2. Add detailed reference material to `skills/your-skill/references/` (keep SKILL.md under 3000 words)
3. Add a command in `commands/your-skill.md` as a short delegator (under 10 lines)
4. Update `README.md` with the new command

Keep memory files in the user's workspace (`AIDE/`) — not in the plugin directory.

---

## License

MIT — use it, fork it, build on it.
