---
name: pursership
description: Operate Pursership Ship Agency OS via MCP — manage voyages, Port Log/SOF, Bunker & Draft, Cargo/BL, Crew Change, Visitors, Parcels, Petitions, Pre-Arrival documents, PDA, Master's Declaration, Fleet, IACS Registry, OFAC/EU/UN Sanctions Screening, Companies, People, Mail Groups, Mail Center, Tasks, Reminders, and Team Chat.
---

# Pursership — Ship Agency OS Skill

Use the `pursership` MCP server whenever the user asks about maritime ship agency operations, vessels, voyages, port calls, crew changes, PDA disbursements, pre-arrival compliance, sanctions screening, agency emails, or team operations.

## Core Operating Principles

1. **Resolve entities first**: Before updating a voyage, vessel, company, or task, call the corresponding read tool (`list_voyages`, `get_voyage_details`, `list_ships`, `list_companies`, `list_tasks`) to confirm exact IDs and current values.
2. **Confirm high-impact external actions**:
   - Before calling `send_email` (sends a real email to external parties) or `delete_voyage`, briefly show the recipient/target summary and ask the user for confirmation unless they explicitly instructed you to send/delete immediately.
3. **Audit trail awareness**: Every write operation in Pursership is recorded automatically in `activity_log` under the authenticated user's account.
4. **Turkish & English maritime terminology**: Understand both Turkish and English agency terms seamlessly (`sefer` = voyage, `armatör` = owner, `kiracı` = charterer, `konşimento` = B/L, `dilekçe` = petition, `ön varış` = pre-arrival, `kumanya/yedek parça` = provisions/spares, `yaptırım kontrolü` = sanctions screening).

## Available ERP Modules & Key Workflows

### 1. Daily Operations Overview
- Call `get_dashboard_summary`, `list_tasks` (`status: "TODO"` / `"IN_PROGRESS"`), and `list_notifications` (`unread_only: true`).
- Summarize active voyages sorted by ETA, today's arrivals, urgent tasks, and open reminders concisely.

### 2. Voyage Lifecycle & Port Call Management
- **Open new voyage**: Find ship via `list_ships` (or `search_iacs_registry` + `create_ship`), then call `create_voyage`.
- **Track Port Log / SOF**: Use `list_port_logs`, `add_port_log`, `update_port_log`, `delete_port_log` with standard maritime codes (`EOSP`, `NOR_TENDERED`, `PILOT_ON_BOARD`, `ALL_FAST_BERTHED`, `GANGWAY_DOWN`, `DISCHARGING_COMMENCED`, `COMPLETED_OPS`, `COSP`).
- **Bunker, Draft & PSC**: Read/update arrival & departure drafts, freeboard, trim, air draft, FO/DO/LO, sulphur %, and Paris/Med MoU PSC via `get_bunker_draft` and `update_bunker_draft`.
- **Cargo / BL Reconciliation**: Use `list_bl_items`, `create_bl_item`, `update_bl_item`, `delete_bl_item` to track A (BL Figure), B (Discharged), and C (ROB).
- **Master's Declaration**: Call `get_master_declaration` to assemble all vessel particulars, certificates, voyage ports, cargo, drafts, and PSC data.

### 3. Crew, Visitors, Parcels & Petitions
- **Crew Change**: `list_crew_changes`, `create_crew_change` (`direction: "ON"` or `"OFF"`), `update_crew_change` (mark `completed: true` once signed on/off), `delete_crew_change`.
- **Visitors**: `list_visitors`, `create_visitor_firm` (firm + plate + equipment), `create_visitor`, `update_visitor`, `delete_visitor`.
- **Parcels / Spares**: `list_parcels`, `create_parcel`, `update_parcel` (`approved: true`), `delete_parcel`.
- **Official Petitions**: `list_petitions`, `create_petition`, `update_petition_status` (`PENDING` → `SENT` → `APPROVED`).

### 4. Pre-Arrival Compliance & Closing Audit
- Call `get_pre_arrival_status` to check missing/expired ship and crew documents, `list_ai_extractions` for AI-parsed mail attachments, and `mark_pre_arrival_doc_received` for manually received documents.
- Call `get_voyage_closing_checklist` before marking a voyage `COMPLETED` via `update_voyage`.

### 5. Proforma Disbursement Account (PDA)
- Manage line items and calculate USD totals with `list_pda_items`, `add_pda_item`, `update_pda_item`, `delete_pda_item`.

### 6. Fleet, IACS Registry & Sanctions Compliance
- Screen vessels, owners, and managers against OFAC, EU, and UN sanctions lists using `run_sanctions_check`.
- Look up vessel classification details in the 61,000+ IACS registry using `search_iacs_registry`.

### 7. Mail Center, Mail Groups & Team Coordination
- Inspect mail groups (`list_mail_groups`, `create_mail_group`, `link_mail_group_to_voyage`), read inbox/sent emails (`list_emails`, `read_email`), check templates (`list_mail_templates`), and send emails (`send_email`).
- Coordinate with team members via `list_team_users`, `list_tasks` / `create_task` / `update_task` / `update_task_status`, `add_voyage_note`, `create_reminder` / `acknowledge_reminder`, `list_chat_conversations`, and `send_team_message`.
