# Zendesk ↔ ClickUp Bridge (Bi-Directional Sync)

Automation that syncs **Zendesk tickets** and **ClickUp tasks** in both directions, ensuring operations, escalations, and internal communication stay aligned across both systems.

---

## Problem

- Ops teams work inside ClickUp, while CS works inside Zendesk  
- Important internal notes and updates get lost between systems  
- No clear ownership or visibility across teams  
- Manual copying of notes leads to:

  - Missed updates  
  - Delayed actions  
  - Duplicate work  

---

## Solution

A Google Apps Script automation that connects Zendesk and ClickUp with a structured, reliable sync:

### Zendesk → ClickUp

- Detects internal notes in this format:
clickup - <ORDER_NUMBER> - <comment text>

- Creates or updates a ClickUp task
- Assigns correct list based on escalation type
- Syncs:
  - Task description
  - Tags (Ops reason)
  - Attachments
  - Comments

### ClickUp → Zendesk
- Listens to ClickUp webhooks
- Syncs:
  - Status updates → Zendesk ticket status  
  - Comments → Zendesk internal notes  
  - Attachments → Zendesk  

---

## Tech Stack

- Google Apps Script  
- Zendesk API (Tickets, Comments, Users)  
- ClickUp API (Tasks, Comments, Webhooks)  
- CacheService + Script Properties (state & deduplication)

---

## Key Features

- Full **bi-directional sync** between Zendesk and ClickUp  
- Smart task routing (Forward / Reverse lists based on Ops reason)  
- Internal note parsing (`clickup - ORDER - note`)  
- Automatic task creation or linking  
- Status synchronization (ClickUp ↔ Zendesk)  
- Attachment syncing both ways  
- Reopen logic for closed tasks/tickets  
- Deduplication using cache + signatures  
- Handles race conditions using locking  

---

## How It Works (Flow)

### Zendesk → ClickUp
1. Internal note is added in Zendesk  
2. Script:
   - Validates format  
   - Extracts order number + note  
   - Detects escalation type  
3. Creates or updates ClickUp task:
   - Adds description, tags, attachments  
   - Links task to Zendesk ticket  

---

### ClickUp → Zendesk
1. ClickUp webhook triggers on:
   - Status change  
   - New comment  
2. Script:
   - Finds linked Zendesk ticket  
   - Posts internal note  
   - Syncs status (e.g. Done → Solved)  

---

## Configuration

### Script Properties

- `ZENDESK_EMAIL`  
- `ZENDESK_API_TOKEN`  
- `ZD_SUBDOMAIN`  
- `CLICKUP_API_TOKEN`  
- `CLICKUP_LIST_FORWARD`  
- `CLICKUP_LIST_REVERSE`  
- `SHARED_KEY`  
- `DONE_STATUSES` (e.g. done, closed, resolved)

---

## Data Format Requirement

Zendesk internal notes must follow:
clickup - <ORDER_NUMBER> - 

Example:
clickup - 21345678 - Customer requested replacement due to defect
---

## Business Impact

- Eliminates manual copying between Zendesk and ClickUp  
- Ensures Ops and CS always see the same information  
- Faster escalation handling and resolution  
- Clear ownership and task tracking  
- Reduces errors and missed updates  

---

## My Role

As **Tech PM & Automation Architect**, I designed and implemented the full sync system, including:

- Workflow architecture  
- API integrations (Zendesk + ClickUp)  
- Deduplication and state management  
- Error handling and retry logic  
- Operational structure for scalable use across teams  