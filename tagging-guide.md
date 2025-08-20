---
title: tagging-guide
created: 2025-06-10
type: reference
tags:
  - reference
  - guide
  - organization
  - meta
---

# Simple Tagging

Keep tagging simple and useful.

## The Rule: 2-3 Tags Max

**Every note gets:**
1. **Context** (where/why) - work, personal, homelab, learning
2. **Type** (what kind) - project, area, reference, meeting

**Optional 3rd tag:**
3. **Technology** (if relevant) - linux, docker, kubernetes, etc.

## Examples

**Good tagging:**
```yaml
tags: [work, project, kubernetes]
tags: [personal, reference, docker]  
tags: [work, meeting]
tags: [homelab, area, networking]
```

**Bad tagging:**
```yaml
# Too many tags
tags: [work, project, active, kubernetes, docker, networking, important, team]

# Too generic  
tags: [general, stuff, notes]

# Too specific (single use)
tags: [tuesday-server-maintenance-room-3]
```

## Context Tags

- `work` - Professional stuff
- `personal` - Personal projects 
- `homelab` - Technical infrastructure
- `learning` - Courses, studying

## Type Tags

- `project` - Has deadline/goal
- `area` - Ongoing responsibility
- `reference` - Look-up info
- `meeting` - Meeting notes
- `runbook` - Step-by-step procedures
- `troubleshooting` - Fix problems

## Technology Tags (Optional)

Only add if it helps you find the note:
- `linux`, `docker`, `kubernetes` 
- `networking`, `storage`, `monitoring`
- `ansible`, `git`, `bash`

## Keep It Simple

**DO:**
- Use same tags consistently (`docker` not sometimes `containers`)
- Use lowercase (`kubernetes` not `Kubernetes`)  
- Use hyphens for multi-words (`daily-notes`)

**DON'T:**
- Create new tags for every note
- Use generic tags like `misc` or `general`
- Add tags that don't help you search

## Quick Test

**Before adding a tag, ask:**
> "Will this tag help me find this note later?"

If no, don't add it.

---

*Good tags = fast searching. Bad tags = cluttered mess.*
