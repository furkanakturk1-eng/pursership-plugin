---
description: Show today's Pursership ship agency operations briefing
---

Generate a concise **Daily Ship Agency Operations Briefing** using `pursership` MCP tools:

1. Call `get_dashboard_summary`, `list_tasks` (`status: "ALL"`, `limit: 30`), `list_notifications` (`unread_only: true`), and `list_recent_activity` (`limit: 10`).
2. Present:
   - **Today's Snapshot**: Active voyages, today's arrivals, open & high-priority tasks, pending reminders.
   - **Upcoming Vessels (by ETA)**: Vessel, voyage code, port, ETA, cargo.
   - **Action Items Today**: High-priority & due-today tasks.
   - **Recent Team Activity**: Key updates from the audit log.
