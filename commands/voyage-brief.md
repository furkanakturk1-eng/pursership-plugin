---
description: Generate a complete Captain & Operator Voyage Brief for a Pursership voyage
argument-hint: [vessel name or voyage code]
---

Prepare a clear, structured maritime **Voyage Brief** for the voyage the user named (vessel name or voyage code), using the `pursership` MCP tools:

1. Locate the voyage using `get_voyage_details` (or `list_voyages` if none was named: pick the nearest active voyage).
2. Also fetch `get_bunker_draft`, `get_pre_arrival_status`, and `list_pda_items` for that voyage.
3. Present a concise, executive-ready brief with:
   - **Vessel & Voyage**: Ship name, IMO, flag, voyage code, port/terminal, ETA/ETD, cargo & quantity.
   - **Latest Port Log / SOF**: Most recent 5 events with timestamps.
   - **Crew / Visitors / Parcels**: Counts and any pending (incomplete) items.
   - **Pre-Arrival Compliance**: Missing or expired documents (if any).
   - **PDA Summary**: Item count and USD total.
   - **Open Tasks & Upcoming Reminders**: Highlight urgent/overdue items.
4. Offer to email this brief to the voyage's linked mail groups (do not send until confirmed).
