# Integrations Plan

> What this system can do today with prompts alone, and what becomes possible with integrations.

---

## What Works Right Now (No Integrations)

Using Claude with the prompts and templates in this repo, you can already:

| Capability | How |
|-----------|-----|
| Weekly planning | Paste the weekly review prompt, answer questions, get a structured plan |
| Monthly planning | Paste the monthly planning prompt, walk through the review |
| Calendar review | Tell Claude your commitments, get conflict/overload analysis |
| Task prioritisation | Dump your task list, get it sorted by urgency and importance |
| Meeting prep | Share meeting context, get talking points and follow-up actions |
| Decision support | Describe a scheduling conflict, get a recommendation |
| Life admin tracking | Use the capture template and process during admin blocks |
| Accountability | Run the weekly review honestly, track patterns over time |

**This covers 70-80% of what a good EA does.** The main gap is that you have to manually tell Claude what's on your calendar rather than it reading it directly.

---

## What Integrations Would Add

### Google Calendar (High Value)
**What it enables:**
- Claude reads your calendar directly — no manual input
- Automatic conflict detection
- Suggests optimal scheduling based on existing commitments
- Creates and moves events on your behalf

**How to connect:**
- Use the Google Calendar MCP server (see `mcp_recommendations.md`)
- Or use Zapier/Make to sync calendar to a format Claude can read

### Task Management (Medium Value)
**What it enables:**
- Claude reads and writes to your task list
- Automatic follow-up tracking
- Task completion tracking over time

**Options:**
- Todoist MCP server
- Linear MCP server (if you use Linear for work)
- Simple markdown files in this repo (free, works now)

### Reminders and Notifications (Medium Value)
**What it enables:**
- Automated reminders at the right time
- Recurring nudges for standing tasks
- Push notifications for deadlines

**Options:**
- Google Calendar event reminders (via Calendar integration)
- Todoist reminders
- Apple Reminders (via Shortcuts)
- Simple phone alarms (free, works now)

### Email (Lower Priority)
**What it enables:**
- Claude scans your inbox for action items
- Draft replies
- Flag follow-ups

**Options:**
- Gmail MCP server
- Process email manually during admin blocks (works now, often better for focus)

---

## Recommended Integration Path

Start simple. Add integrations only when the manual version becomes a bottleneck.

### Phase 1: Now (No integrations)
- Use the prompts and templates as-is
- Manually share your calendar context with Claude
- Use phone alarms or calendar events for reminders
- Build the weekly review habit first

### Phase 2: When the habit is solid (2-4 weeks)
- Add Google Calendar MCP server
- Claude can read your calendar and suggest plans directly
- Biggest single quality-of-life improvement

### Phase 3: When you want more automation
- Add a task management integration (Todoist or simple files)
- Add reminder automation
- Consider email scanning if inbox management is a pain point

### Phase 4: Optional advanced
- Zapier/Make automations for recurring workflows
- Notion or Obsidian integration for notes and reference
- Slack integration for work communication

---

## Key Principle

**The system works without any integrations.** They make it faster and more automatic, but the value comes from the prompts, the cadence, and the thinking — not the tools.

Don't let setup complexity delay you from starting. Use the system manually this week. Integrate later.
