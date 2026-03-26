# MCP Server Recommendations

> Practical recommendations for connecting Claude to your calendar, tasks, and reminders.

---

## What is MCP?

MCP (Model Context Protocol) lets Claude connect to external tools and services. Instead of you telling Claude what's on your calendar, Claude can read it directly and take actions.

You configure MCP servers in your Claude Code settings. Once connected, Claude can use them automatically.

---

## Google Calendar MCP — Step-by-Step Setup

### What this gives you
Once connected, Claude can read your calendar, create events, set reminders, and spot conflicts — without you having to type out your schedule.

### Step 1: Get Google API Credentials

1. Go to [console.cloud.google.com](https://console.cloud.google.com/)
2. Click **Select a project** (top bar) → **New Project**
3. Name it "Personal Assistant" → **Create**
4. Make sure your new project is selected in the top bar
5. In the search bar, type **Google Calendar API** → click it → click **Enable**
6. Go to **APIs & Services** → **Credentials** (left sidebar)
7. Click **+ Create Credentials** → **OAuth 2.0 Client ID**
8. If prompted for consent screen: choose **External**, fill in app name ("Personal Assistant"), your email, and save
9. Back on Create Credentials: Application type → **Desktop app** → name it anything → **Create**
10. Copy your **Client ID** and **Client Secret** — you need these next

### Step 2: Add Credentials to Your Config

The file `.mcp.json` already exists in your repo root. Open it and replace the placeholder values:

**File:** `/home/user/Personal-Assistant/.mcp.json`
```json
{
  "mcpServers": {
    "google-calendar": {
      "command": "npx",
      "args": ["-y", "@anthropic/google-calendar-mcp"],
      "env": {
        "GOOGLE_CLIENT_ID": "PASTE_YOUR_CLIENT_ID_HERE",
        "GOOGLE_CLIENT_SECRET": "PASTE_YOUR_CLIENT_SECRET_HERE"
      }
    }
  }
}
```

Replace `PASTE_YOUR_CLIENT_ID_HERE` and `PASTE_YOUR_CLIENT_SECRET_HERE` with the values from Step 1.

**Security note:** Do NOT commit this file with real credentials. Add `.mcp.json` to your `.gitignore`, or use environment variables instead:
```json
{
  "env": {
    "GOOGLE_CLIENT_ID": "${GOOGLE_CLIENT_ID}",
    "GOOGLE_CLIENT_SECRET": "${GOOGLE_CLIENT_SECRET}"
  }
}
```
Then set those variables in your shell profile (`~/.bashrc` or `~/.zshrc`).

### Step 3: Authenticate

1. Restart Claude Code (close and reopen your session)
2. The MCP server will prompt you to authenticate via your browser
3. Sign in with your Google account and approve calendar access
4. You're connected

### Step 4: Verify

In your Claude Code session, type:
```
/mcp
```
You should see `google-calendar` listed as connected.

Then test it by asking: *"What's on my calendar this week?"*

### Alternative: Add via CLI command

If you prefer the command line instead of editing the file:
```bash
claude mcp add --transport stdio google-calendar \
  --scope user \
  --env GOOGLE_CLIENT_ID=your-client-id \
  --env GOOGLE_CLIENT_SECRET=your-client-secret \
  -- npx -y @anthropic/google-calendar-mcp
```

Using `--scope user` stores the config in `~/.claude.json` (available across all projects, not committed to git).

### What Claude can do once connected
- Read your upcoming events directly
- Check for conflicts before suggesting plans
- Create new calendar events with reminders
- Move or reschedule events
- Spot double-bookings and overloaded days automatically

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
