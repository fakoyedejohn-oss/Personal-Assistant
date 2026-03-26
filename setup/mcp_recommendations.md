# MCP Server Recommendations

> Practical recommendations for connecting Claude to your calendar, tasks, and reminders.

---

## What is MCP?

MCP (Model Context Protocol) lets Claude connect to external tools and services. Instead of you telling Claude what's on your calendar, Claude can read it directly and take actions.

You configure MCP servers in your Claude Code settings. Once connected, Claude can use them automatically.

---

## Recommended MCP Servers

### 1. Google Calendar (Start Here)

**Why:** Biggest single improvement. Claude reads your schedule, spots conflicts, and helps you plan without manual input.

**Server:** `@anthropic/google-calendar-mcp` or community alternatives

**Setup:**
1. Install the MCP server package
2. Authenticate with your Google account
3. Add the server to your Claude Code MCP config
4. Claude can now read events, create events, and check availability

**Config example** (in `~/.claude/settings.json` or project `.mcp.json`):
```json
{
  "mcpServers": {
    "google-calendar": {
      "command": "npx",
      "args": ["@anthropic/google-calendar-mcp"],
      "env": {
        "GOOGLE_CLIENT_ID": "your-client-id",
        "GOOGLE_CLIENT_SECRET": "your-client-secret"
      }
    }
  }
}
```

**What Claude can do with this:**
- Read your upcoming events
- Check for conflicts before suggesting plans
- Create new calendar events
- Move or reschedule events
- Set event reminders

---

### 2. Todoist (Optional — Task Management)

**Why:** If you want Claude to manage a persistent task list that syncs across devices.

**Server:** Community Todoist MCP server

**What Claude can do:**
- Read your task list
- Add new tasks with due dates and priorities
- Mark tasks complete
- Organise tasks into projects

**Alternative:** Use markdown files in this repo as your task list. Simpler, no integration needed, and version-controlled.

---

### 3. Gmail (Optional — Email Triage)

**Why:** If inbox management is a significant time sink.

**Server:** Community Gmail MCP server

**What Claude can do:**
- Scan recent emails for action items
- Draft replies
- Flag follow-ups
- Summarise email threads

**Recommendation:** Only add this if email is genuinely a problem. For most people, dedicated admin blocks are more effective than email automation.

---

## Simple Alternative: No MCP Needed

If you don't want to set up MCP servers, you can still use this system effectively:

| Need | Simple Solution |
|------|----------------|
| Calendar awareness | Screenshot your calendar or list your events when starting a session |
| Task management | Use `templates/capture_template.md` and `templates/weekly_planner.md` |
| Reminders | Set phone alarms or calendar event reminders manually |
| Follow-ups | Track in `templates/weekly_planner.md` |

This works well. MCP makes it faster, not fundamentally different.

---

## Setup Priority

1. **Start with no integrations** — use the system for 1-2 weeks
2. **Add Google Calendar** — when you're tired of manually listing your events
3. **Add task management** — only if markdown files feel limiting
4. **Add email** — only if inbox is a real bottleneck

---

## Tips

- Don't set up everything at once. Each integration adds complexity.
- Test each MCP server in a throwaway session before relying on it.
- Keep your MCP config in version control so you can restore it easily.
- If an MCP server is unreliable, fall back to manual input — the prompts still work.
