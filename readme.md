
# PARA Vault Template

A simple, minimal knowledge management system inspired by the PARA method.

## What is this?

This vault template provides a clean structure for organizing your notes using the PARA system:

- **00-inbox** – Quick capture area for unprocessed notes
    - `processing/` – Working notes, scratchpads
    - `quick-capture/` – Inbox for fast capture before sorting
- **01-projects** – Notes related to active projects with deadlines
- **02-areas** – Ongoing responsibilities without end dates
- **03-resources** – Reference material and knowledge you may need again
- **04-archive** – Completed or inactive items

```sh
├── 00-inbox
│   ├── processing
│   ├── quick-capture
│   └── README.md
├── 01-projects
│   ├── homelab
│   ├── learning
│   ├── README.md
│   └── work
├── 02-areas
│   ├── daily-notes
│   ├── documentation
│   ├── meetings
│   └── README.md
├── 03-resources
│   ├── configurations
│   ├── README.md
│   ├── systems
│   └── tools
├── 04-archive
│   └── README.md
├── assets
│   ├── README.md
│   └── templates
│       ├── command-reference-template.md
│       ├── coursework-note-template.md
│       ├── daily-note-template.md
│       ├── general-note-template.md
│       ├── meeting-note-template.md
│       ├── procedure-doc-template.md
│       ├── project-template.md
│       ├── resource-template.md
│       ├── runbook-template.md
│       ├── service-config-template.md
│       ├── srv-config-template.md
│       ├── troubleshooting-template.md
│       └── work-issue-template.md
├── getting-started-guide.md
├── meta
│   └── README.md
├── readme.md
└── tagging-guide.md

```

---

## Quick Setup

1. Copy this template into your vault manager (e.g., Obsidian).
2. In your vault settings:
    - **New notes default location** → `00-inbox/quick-capture/`
    - **Attachments default location** → `assets/attachments/`
3. Read the [Getting Started Guide](https://chatgpt.com/c/getting-started-guide.md).
4. Start capturing and organizing notes!

---

## Decision Tree

**Where does this note go?**

- Has a **deadline or end goal**? → `01-projects/`
- Is it an **ongoing responsibility**? → `02-areas/`
- Is it **reference material**? → `03-resources/`
- Is it **completed or inactive**? → `04-archive/`
- Not sure? → `00-inbox/` (process weekly)

---

## Daily Workflow

1. **Capture** → Drop notes in `00-inbox/quick-capture/`.
2. **Process** → Move notes into the correct folder (weekly).
3. **Work** → Actively update notes in Projects and Areas.
4. **Reference** → Look up information in Resources.

---

## Simple Rules

- **Inbox Rule**: Process weekly. Nothing should stay longer than 30 days.
- **Naming**: Use `YYYY-MM-DD-descriptive-name.md`.
- **Tagging**: Limit to 3–5 tags (context + type + tech).
- **Folders**: Keep it shallow — no more than 2–3 levels deep.

---

_Less friction = more usage. Keep it simple._
