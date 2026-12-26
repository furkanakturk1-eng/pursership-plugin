---
description: Run a full closing & compliance readiness check on a Pursership voyage
argument-hint: [vessel name or voyage code]
---

Run a thorough **Voyage Closing Audit** for the voyage the user named (vessel name or voyage code), using the `pursership` MCP tools:

1. Find the voyage via `get_voyage_details` (or `list_voyages`).
2. Call `get_voyage_closing_checklist`, `get_pre_arrival_status`, `list_bl_items`, and `list_pda_items`.
3. Present a clear pass/fail checklist covering:
   - Port Log / SOF completeness
   - B/L Cargo reconciliation (`BL Figure` vs `Discharged` vs `ROB`)
   - Pending Crew Changes, Visitors, and Parcels
   - Missing or expired Pre-Arrival documents
   - PDA line items and USD total
   - Unfinished Tasks and unacknowledged Reminders
4. If everything is clear, offer to mark the voyage `COMPLETED` via `update_voyage`. If blockers remain, list exact next actions.
