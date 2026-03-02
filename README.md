# MPS Frontend Implementation Specification

---

## 1. What Is This Application?

**MPS (Manufacturing Production Schedule)** is a manufacturing project tracking and monitoring system built for factory/plant teams.

It connects to an ERP system and gives real-time visibility into:

- Where each manufacturing project stands across **9 production phases**
- Whether projects are **on-track or delayed**
- Work orders, BOM items, purchase orders per project
- Notes and delay reasons logged by users
- Summary statistics across all projects

**Target Users:** Production planners, purchase teams, quality teams, and managers in a manufacturing plant.

**How It Works (Big Picture):**
1. A **background job** runs every 30 minutes, fetching all ERP records and recalculating each project's status across 9 phases
2. Results are stored in tracking tables in PocketBase
3. The **REST API** serves those pre-calculated results to the frontend in real time
4. Users can view dashboards, drill into individual projects, add notes, and manage machines

---

## 2. Application Flow — Page by Page

```
Login (external auth → get JWT)
    ↓
Dashboard (Events List)
    → Summary cards (total / this month / on-track / delayed)
    → Aggregated view (year / month / week chart)
    → Paginated event list (project / maintenance / training)
    ↓
Event Detail Page (click any project row)
    → Tab 1: Order Info
    → Tab 2: BOM View
    → Tab 3: Work Orders
    → Tab 4: Timeline (9 phases)
    → Tab 5: Notes (read + add)
    ↓
Machines Page
    → List / Create machines
    ↓
Admin Panel
    → Project Processor: start / stop / trigger / recalculate
```

---

## 3. Authentication

**Algorithm:** RS256 JWT (issued by external auth service)

**Every request must include:**
```
Authorization: Bearer <JWT_TOKEN>
```

**JWT Claims used by backend:**
| Claim | Description |
|---|---|
| `user_name` | Display name shown in logs and saved in notes |
| `sub` | User ID |
| `exp` | Expiration timestamp |
| `iat` | Issued-at timestamp |
| `nbf` | Not-before timestamp |

**Verification steps (done by backend on every request):**
1. Check `Authorization` header present → else `401 Missing Authorization header`
2. Check value starts with `Bearer ` → else `401 Invalid Authorization header format`
3. Check public key loaded → else `401 Authentication not configured`
4. Decode JWT with RS256 → verifies signature, expiry, nbf, iat
5. Return claims dict to endpoint

**All possible 401 errors:**
| Reason | Message |
|---|---|
| No header | `Missing Authorization header` |
| Wrong format | `Invalid Authorization header format` |
| Public key missing | `Authentication not configured` |
| Token expired | `Token has expired` |
| Bad signature | `Invalid token signature` |
| Decode failure | `Token decode error: <detail>` |
| Other JWT error | JWT error message directly |
| Unexpected error | `Authentication failed` |

**Frontend action on 401:** Clear stored token → redirect to login.

---

## 4. Standard Response Format

### Success
```json
{
  "success": true,
  "message": "Description",
  "data": { }
}
```

### Paginated Success
```json
{
  "success": true,
  "message": "Description",
  "data": [ ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

### Error
```json
{
  "success": false,
  "message": "Human-readable error message"
}
```

### HTTP Status Codes
| Code | Meaning | When |
|---|---|---|
| 200 | OK | Successful request |
| 400 | Bad Request | Missing/invalid params |
| 401 | Unauthorized | Missing/expired/invalid JWT |
| 404 | Not Found | Record does not exist |
| 409 | Conflict | Duplicate resource |
| 422 | Validation Error | Wrong param types (FastAPI schema) |
| 500 | Internal Server Error | Unexpected server error |
| 503 | Service Unavailable | External service (PocketBase) down |

---

## 5. Base URL

```
https://<your-domain>/mps-be/api/v1
```

---

## 6. Events Endpoints

### 6.1 GET `/events/summary` — Dashboard Summary Cards

**Purpose:** Get 4 top-level count cards for the dashboard.

**Query Params:**
| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `year` | int | No | current year | Filter by year |

**Execution Flow:**
1. Validate JWT
2. Determine year (param or current year)
3. Fetch all events for the year from database
4. Count: `system_total_events`, `events_this_month`, `events_on_track`, `events_delayed`
5. Return summary

**Success Response `200`:**
```json
{
  "success": true,
  "data": {
    "system_total_events": 1200,
    "events_this_month": 85,
    "events_on_track": 60,
    "events_delayed": 25
  }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 401 | Invalid/missing JWT |
| 400 | Unexpected error fetching summary |
| 500 | Database failure |

---

### 6.2 GET `/events/event-types` — Event Type Filter Options

**Purpose:** Populate event type filter dropdown.

**No query params required.**

**Execution Flow:**
1. Validate JWT
2. Fetch all active event types from `mpsEventTypes` collection
3. Return list

**Success Response `200`:**
```json
{
  "success": true,
  "data": {
    "event_types": [
      { "id": "abc123", "name": "Project" },
      { "id": "def456", "name": "Maintenance" },
      { "id": "ghi789", "name": "Training" }
    ]
  }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 401 | Invalid/missing JWT |
| 400 | Unexpected fetch error |
| 500 | Database failure |

---

### 6.3 GET `/events/` — Aggregated Events View (Year / Month / Week / List)

**Purpose:** Main dashboard view — aggregated event data for charting.

**Query Params:**
| Param | Type | Required | Default | Valid Values |
|---|---|---|---|---|
| `event_types` | list[str] | No | `["all"]` | `all`, `project`, `maintenance`, `training` |
| `time_window` | str | No | `year` | `year`, `month`, `week`, `list` |
| `year` | int | No | current year | Any valid year |
| `month` | int | No | — | 1–12 (required if `time_window=month`) |
| `week_start` | str | No | — | ISO date (required if `time_window=week`) |
| `include_summary` | bool | No | `true` | `true`, `false` |

**Validation (before any DB call):**
1. Each item in `event_types` must be one of: `all`, `project`, `maintenance`, `training` → else `400 Invalid event type: '<value>'`
2. If `all` is in list → only `["all"]` is used (others ignored)
3. If `time_window=month` → `month` AND `year` required → else `400`
4. If `time_window=week` → `week_start` required → else `400`

**Execution Flow:**
1. Validate JWT
2. Validate event_types and time_window params
3. If `include_summary=true`: fetch all year events → calculate summary
4. Fetch filtered events based on event_types + time params
5. Build view based on time_window:
   - `year` → group by month → count on_track/delayed + peak week per month
   - `month` → filter to month → list each event with date and status
   - `week` → filter to 7-day window → group by day of week
   - `list` → return flat list sorted by start_date descending

**Success Response — Year View `200`:**
```json
{
  "success": true,
  "data": {
    "view": "year",
    "year": 2025,
    "summary": {
      "system_total_events": 1200,
      "events_this_month": 85,
      "events_on_track": 60,
      "events_delayed": 25
    },
    "year_data": [
      {
        "month": "January",
        "month_number": 1,
        "on_track": 45,
        "delayed": 12,
        "total_this_month": 57,
        "peak_week": 18,
        "event_breakdown": {
          "project": 30,
          "maintenance": 15,
          "training": 12
        }
      }
    ]
  }
}
```

**Success Response — Month View `200`:**
```json
{
  "success": true,
  "data": {
    "view": "month",
    "month_data": [
      {
        "date": "2025-03-10",
        "event_id": "AW-123050",
        "event_name": "AW-123050",
        "event_type": "project",
        "status": "delayed",
        "description": "SO: SO-001, Qty: 5"
      }
    ]
  }
}
```

**Success Response — Week View `200`:**
```json
{
  "success": true,
  "data": {
    "view": "week",
    "week_data": [
      {
        "day": "Monday",
        "date": "2025-03-03",
        "events": [ ]
      }
    ]
  }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | Invalid event type value |
| 400 | `month`/`year` missing for month view |
| 400 | `week_start` missing for week view |
| 400 | Any unexpected error (logged server-side) |
| 401 | Invalid/missing JWT |
| 500 | Database failure |

---

### 6.4 GET `/events/list` — Paginated Event List

**Purpose:** Searchable, filterable, paginated table of events (one type per request).

**Query Params:**
| Param | Type | Required | Default | Constraints |
|---|---|---|---|---|
| `event_type` | str | **Yes** | — | `project`, `maintenance`, `training` (NOT `all`) |
| `page` | int | No | 1 | >= 1 |
| `limit` | int | No | 20 | 1–100 |
| `search` | str | No | — | Free text |
| `year` | int | No | — | Filter year |
| `month` | int | No | — | Filter month |
| `status` | str | No | — | `on_track` or `delayed` |
| `sort_by` | str | No | `-start_date` | Field name, prefix `-` for desc |

**Validation:**
1. `event_type` cannot be `all` → `400 Please specify a single event type for list view`
2. page >= 1, limit 1–100 enforced by FastAPI (422 if violated)

**Execution Flow:**
1. Validate JWT
2. Validate event_type is not `all`
3. Fetch paginated records from collection matching event_type
4. Transform each record:
   - `project`: `event_name=workorder_base_id`, `start_date=planned_start_date`, `end_date=customer_want_date`, `description="SO: {so_number}, Qty: {qnty}"`
   - others: use fields as-is
5. Apply sort_by if needed
6. Return paginated response

**Success Response `200`:**
```json
{
  "success": true,
  "data": [
    {
      "event_id": "AW-123050",
      "event_name": "AW-123050",
      "event_type": "project",
      "status": "delayed",
      "start_date": "2025-01-01",
      "end_date": "2025-03-15",
      "description": "SO: SO-001, Qty: 5"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | `event_type=all` not allowed |
| 400 | Any other unexpected error |
| 401 | Invalid/missing JWT |
| 422 | page/limit constraint violated |
| 500 | Database failure |

---

### 6.5 GET `/events/{event_id}` — Single Event

**Purpose:** Fetch one event record by its ID.

**Path Params:**
| Param | Type | Required | Description |
|---|---|---|---|
| `event_id` | str | **Yes** | Event identifier |

**Execution Flow:**
1. Validate JWT
2. Fetch event by ID from database
3. Return event record

**Success Response `200`:**
```json
{
  "success": true,
  "data": { }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | Unexpected fetch error |
| 401 | Invalid/missing JWT |
| 404 | Event not found |
| 503 | PocketBase unreachable |

---

## 7. Event Details Endpoints

All endpoints below require `event_id` as a **query parameter**.

**Shared validation for all event detail endpoints:**
- `event_id` must be non-empty and non-whitespace → else `400 event_id is required and cannot be empty`

---

### 7.1 GET `/events/details/project/schema` — Page Structure

**Purpose:** Get the dynamic UI structure (header + tabs) for a project detail page. Call this first when opening a project.

**Query Params:**
| Param | Type | Required |
|---|---|---|
| `event_id` | str | **Yes** |

**Execution Flow:**
1. Validate JWT
2. Validate event_id
3. Fetch `mpsEventTracker` records for this event_id
4. If no records → `404 No project found with ID '{event_id}'`
5. Determine overall status: `delayed` if any record has `status=delayed`, else `on_track`
6. Fetch customer name from `ERPSyncJobData` table
7. Return schema with header and 5 tab definitions

**Success Response `200`:**
```json
{
  "success": true,
  "data": {
    "tabView": true,
    "header": {
      "title": "AW-123050",
      "sub_title": "ABC Corp",
      "status": "delayed"
    },
    "tabs": [
      { "name": "Order Info",  "url": "details/project/order-info",  "type": "info" },
      { "name": "BOM View",    "url": "details/project/bom-view",    "type": "table", "pagination": true },
      { "name": "Work Orders", "url": "details/project/work-orders", "type": "table", "pagination": true },
      { "name": "Timeline",    "url": "details/project/timeline",    "type": "timeline" },
      { "name": "Notes",       "url": "details/project/notes",       "type": "notes",  "pagination": true }
    ]
  }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | event_id empty |
| 401 | Invalid/missing JWT |
| 404 | No project found for given event_id |
| 500 | Database failure |

---

### 7.2 GET `/events/details/project/order-info` — Order Info Tab

**Purpose:** Key-value order information for a project.

**Query Params:**
| Param | Type | Required |
|---|---|---|
| `event_id` | str | **Yes** |

**Execution Flow:**
1. Validate JWT + event_id
2. Fetch records from `erpConsolidateData` for event_id
3. If no records → `404`
4. Extract from first record:
   - `salesOrderNumber` ← `CUST_ORDER_ID`
   - `workOrder` ← `"{BOM_WORKORDER_BASE_ID}.{BOM_WORKORDER_SUB_ID}"`
   - `customer` ← `customer_ID`
   - `productDescription` ← `WO_PRODUCT_CODE`
   - `quantity` ← `WO_ASSMB_QTY` (parsed as int, default 0)
   - `expectedDeliveryDate` ← `CUST_ORDER_LINE_WANT_DATE` (extract YYYY-MM-DD)
5. Return order info

**Success Response `200`:**
```json
{
  "success": true,
  "data": {
    "salesOrderNumber": "SO-001",
    "workOrder": "AW-123050.1",
    "customer": "ABC Corp",
    "productDescription": "PUMP ASSEMBLY",
    "quantity": 5,
    "expectedDeliveryDate": "2025-03-15"
  }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | event_id empty |
| 401 | Invalid/missing JWT |
| 404 | No ERP data found for event_id |
| 500 | Database failure |

---

### 7.3 GET `/events/details/project/bom-view` — BOM View Tab

**Purpose:** Paginated Bill of Materials with search.

**Query Params:**
| Param | Type | Required | Default | Constraints |
|---|---|---|---|---|
| `event_id` | str | **Yes** | — | — |
| `page` | int | No | 1 | >= 1 |
| `limit` | int | No | 20 | 10–100 |
| `search` | str | No | — | Free text |

**Search Logic:**
- If search contains full WO (e.g. `AW-122039.1-5`) → extracts `sub_id` part and searches by that
- Otherwise → searches by sub_id value exactly

**Execution Flow:**
1. Validate JWT + event_id
2. Fetch ERP records (filtered by search if provided)
3. If no records → `404`
4. Group records by `(BOM_PART_ID, BOM_WORKORDER_BASE_ID, BOM_WORKORDER_SUB_ID)`
5. For each group, merge data from transaction-type specific records:
   - `PR` (Purchase Req) → `requiredQuantity` from `BOM_QTY`
   - `INV` (Inventory) → `inventoryStatus` = `"Available"` if `INV_TRANS_QTY > 0` else `"Not Available"`
   - `PO` (Purchase Order) → `poNumber` from `PURC_ORDER_ID`, `estimatedArrival` from `PO_ETA/PO_ETD`
   - `GRN` (Goods Received) → `actualArrival` from `GRN_DATE/GRN_CREATE_DATE`
6. Sort by `(part_id, workorder)`, paginate, return

**Success Response `200`:**
```json
{
  "success": true,
  "data": [
    {
      "part_id_description": "BOLT-M10",
      "requiredQuantity": 50,
      "inventoryStatus": "Available",
      "workOrder": "AW-123050.1-1",
      "poNumber": "PO-9988",
      "estimatedArrival": "2025-02-10",
      "actualArrival": "2025-02-12"
    }
  ],
  "pagination": { "page": 1, "limit": 20, "total": 85, "pages": 5 }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | event_id empty |
| 401 | Invalid/missing JWT |
| 404 | No BOM data found |
| 422 | page/limit constraint violated |
| 500 | Database failure |

---

### 7.4 GET `/events/details/project/work-orders` — Work Orders Tab

**Purpose:** Paginated list of work orders for a project.

**Query Params:**
| Param | Type | Required | Default | Constraints |
|---|---|---|---|---|
| `event_id` | str | **Yes** | — | — |
| `page` | int | No | 1 | >= 1 |
| `limit` | int | No | 20 | 10–100 |
| `search` | str | No | — | Free text |

**Search Logic:**
- If search contains `-` → split and search by `base_id + sub_id` (e.g. `AW-2718.1-1`)
- Otherwise → search in `base_id`, `quantity`, or `status` fields

**Execution Flow:**
1. Validate JWT + event_id
2. Fetch paginated records from `mpsEventTracker` filtered by `workorder_base_id=event_id`
3. Fetch ERP records to build product code lookup map: `{(base_id, sub_id) → WO_PRODUCT_CODE}`
4. For each tracker record:
   - `woNumber` = `"{base_id}-{sub_id}"`
   - `product_code_description` from lookup map
   - `quantity` from `qnty` (int, default 0)
   - `status` from `status` field (formatted for display)
   - `productionCommitment` from `planned_end_date` or `customer_want_date` (YYYY-MM-DD)
   - `blocker` from `blocker` field
5. Return paginated response

**Success Response `200`:**
```json
{
  "success": true,
  "data": [
    {
      "woNumber": "AW-123050-1",
      "product_code_description": "PUMP ASSEMBLY",
      "quantity": 5,
      "status": "In Progress",
      "productionCommitment": "2025-03-15",
      "blocker": null
    }
  ],
  "pagination": { "page": 1, "limit": 20, "total": 12, "pages": 1 }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | event_id empty |
| 401 | Invalid/missing JWT |
| 404 | No work orders found |
| 422 | page/limit violated |
| 500 | Database failure |

---

### 7.5 GET `/events/details/project/timeline` — Timeline Tab

**Purpose:** 9-phase project production timeline with status and progress per phase.

**Query Params:**
| Param | Type | Required |
|---|---|---|
| `event_id` | str | **Yes** |

**Execution Flow:**
1. Validate JWT + event_id
2. Fetch `mpsJobTimeline` records with `activity_type` expansion
3. If no records → `404`
4. Group records by `activity_code`
5. For each of the 9 phases (in fixed order):
   - `startDate` = min `planned_start_date`
   - `endDate` = max `planned_end_date`
   - `actualEndDate` = max `actual_end_date` (empty string if none)
   - `status` = `"Delayed"` if any record has `status=delayed`, else `"On Track"`
   - `progressPercent` = `(count with actual_end_date / total records) × 100`
6. Return ordered list

**The 9 Fixed Phases (always in this order):**
1. Sales Order Creation
2. Release of BOM & Work Order
3. Purchase Requisition & Planning
4. Purchase Order Creation
5. Receiving Part
6. Inward Inspection
7. Material Issue to Production
8. Production / Sub Assembly Execution
9. Final Assembly / Work Order Completion

**Success Response `200`:**
```json
{
  "success": true,
  "data": [
    {
      "phase": "Sales Order Creation",
      "startDate": "2025-01-01",
      "endDate": "2025-01-03",
      "actualEndDate": "2025-01-02",
      "status": "On Track",
      "progressPercent": 100
    },
    {
      "phase": "Release of BOM & Work Order",
      "startDate": "2025-01-03",
      "endDate": "2025-01-13",
      "actualEndDate": "",
      "status": "Delayed",
      "progressPercent": 40
    }
  ]
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | event_id empty |
| 401 | Invalid/missing JWT |
| 404 | No timeline data found |
| 500 | Database failure |

---

### 7.6 GET `/events/details/project/note-types` — Delay Reason Dropdown

**Purpose:** Populate the delay reason dropdown when adding a note.

**No query params required.**

**Execution Flow:**
1. Validate JWT
2. Fetch all records from `noteType` collection
3. Return list

**Success Response `200`:**
```json
{
  "success": true,
  "data": [
    { "id": "reason001", "name": "Supplier Delay" },
    { "id": "reason002", "name": "Design Change" },
    { "id": "reason003", "name": "Material Shortage" }
  ]
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 401 | Invalid/missing JWT |
| 500 | Database failure |

---

### 7.7 GET `/events/details/project/notes` — Notes List

**Purpose:** Paginated notes list for a project.

**Query Params:**
| Param | Type | Required | Default | Constraints |
|---|---|---|---|---|
| `event_id` | str | **Yes** | — | — |
| `page` | int | No | 1 | >= 1 |
| `limit` | int | No | 20 | 10–100 |
| `workorder_sub_id` | str | No | — | Filter by sub work order |

**Execution Flow:**
1. Validate JWT + event_id
2. Fetch paginated notes from `mpsNotes` filtered by `event_id` (and `workorder_sub_id` if provided)
3. For each note record:
   - `id` from record
   - `username` from `user` field
   - `note` from `note` field
   - `time` from `created` field formatted as `"YYYY-MM-DD HH:MM:SS"`
   - `delayReason` from `expand.noteTypeId.name`
   - `delayReasonId` from `noteTypeId` field
4. Return paginated response

**Success Response `200`:**
```json
{
  "success": true,
  "data": [
    {
      "id": "note123",
      "username": "john.doe",
      "note": "Supplier delayed due to customs clearance",
      "delayReason": "Supplier Delay",
      "delayReasonId": "reason001",
      "time": "2025-02-15 10:30:00"
    }
  ],
  "pagination": { "page": 1, "limit": 20, "total": 5, "pages": 1 }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | event_id empty |
| 401 | Invalid/missing JWT |
| 422 | page/limit violated |
| 500 | Database failure |

---

### 7.8 POST `/events/details/project/notes` — Add Note

**Purpose:** Add a delay note to a project. Username is automatically taken from JWT.

**Query Params:**
| Param | Type | Required | Description |
|---|---|---|---|
| `event_id` | str | **Yes** | Project event ID |
| `workorder_sub_id` | str | No | Sub work order ID |

**Request Body:**
```json
{
  "delayReasonId": "reason001",
  "note": "Supplier delayed due to customs clearance"
}
```
Both fields are required in the body.

**Execution Flow:**
1. Validate JWT + event_id
2. Extract `user_name` from JWT claims
3. Create record in `mpsNotes`:
   - `event_id`, `workorder_sub_id` (if provided), `noteTypeId=delayReasonId`, `note`, `user=user_name`
4. Return created note ID

**Success Response `200`:**
```json
{
  "success": true,
  "message": "Note added successfully",
  "data": { "id": "newnote789" }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | event_id empty or invalid body |
| 401 | Invalid/missing JWT |
| 422 | Body field missing or wrong type |
| 500 | Database failure |

---

## 8. Machines Endpoints

### 8.1 GET `/machines/` — List All Machines

**Execution Flow:**
1. Validate JWT
2. Fetch all records from `machines` collection
3. Return list

**Success Response `200`:**
```json
{
  "success": true,
  "data": [
    { "id": "m001", "name": "CNC Machine 1" },
    { "id": "m002", "name": "Lathe Machine 2" }
  ]
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 401 | Invalid/missing JWT |
| 500 | Database failure |

---

### 8.2 POST `/machines/` — Create Machine

**Request Body:**
```json
{ "name": "New Machine Name" }
```

**Execution Flow:**
1. Validate JWT
2. Validate body schema (name required)
3. Check name is not empty/whitespace → else `400 Machine name cannot be empty`
4. Create record in `machines` collection
5. Return created machine

**Success Response `200`:**
```json
{
  "success": true,
  "data": { "id": "m003", "name": "New Machine Name" }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | Name is empty or whitespace |
| 401 | Invalid/missing JWT |
| 422 | Body validation error (name missing) |
| 500 | Database failure |

---

## 9. Project Processor Control Endpoints (Admin)

> Controls the background job that recalculates all project statuses every 30 minutes.

---

### 9.1 GET `/project-processor/status`

**Execution Flow:**
1. Validate JWT
2. Get job state from scheduler
3. Return status

**Success Response `200`:**
```json
{
  "success": true,
  "data": {
    "job_name": "project_processor",
    "running": true,
    "is_processing": false,
    "last_cycle_time": "2025-03-02T10:00:00Z"
  }
}
```

If job was never started, all fields default to `false` / `null`.

---

### 9.2 POST `/project-processor/start`

**Execution Flow:**
1. Validate JWT
2. Check if job already running → return `"already running"` (idempotent, no error)
3. Start job: interval=1800s (30 min), delay between projects=0.1s
4. Wait 0.1s to confirm task created
5. Return running status

**Success Response `200`:**
```json
{
  "success": true,
  "data": { "running": true, "message": "Project processor started" }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 401 | Invalid/missing JWT |
| 500 | Failed to start job |

---

### 9.3 POST `/project-processor/stop`

**Execution Flow:**
1. Validate JWT
2. Check if already stopped → return `"already stopped"` (idempotent)
3. Stop job gracefully
4. Return stopped status

**Success Response `200`:**
```json
{
  "success": true,
  "data": { "running": false, "message": "Project processor stopped" }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 401 | Invalid/missing JWT |
| 500 | Failed to stop job |

---

### 9.4 POST `/project-processor/trigger`

**Purpose:** Manually run one full processing cycle right now (does not wait for 30-min interval).

**Execution Flow:**
1. Validate JWT
2. Run one processing cycle:
   a. Fetch all activity type definitions (step configs)
   b. Fetch all ERP records from source
   c. If no records → fail with `"No records found in source database"`
   d. Get unique project keys
   e. Process every project (calculate status, persist results)
3. Return result with counts

**Success Response `200`:**
```json
{
  "success": true,
  "data": {
    "message": "Processing cycle completed",
    "processed": 1200,
    "errors": 3,
    "total": 1203,
    "duration_seconds": 142.5
  }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | No source records found / trigger failed |
| 401 | Invalid/missing JWT |
| 500 | Processing cycle threw exception |

---

### 9.5 POST `/project-processor/recalculate/{base_id}/{sub_id}`

**Purpose:** Recalculate status for one specific project immediately.

**Path Params:**
| Param | Type | Required | Description |
|---|---|---|---|
| `base_id` | str | **Yes** | Work order base ID (e.g. `AW-123050`) |
| `sub_id` | str | **Yes** | Work order sub ID (e.g. `1`) |

**Execution Flow:**
1. Validate JWT
2. Validate base_id not empty/whitespace → else `400`
3. Validate sub_id not empty/whitespace → else `400`
4. Load step definitions (activity type configs from DB)
   - If none found → fail with `500`
5. Load ERP records for this project
   - If none found → `404 No ERP records found for base_id=..., sub_id=...`
6. Run project processing (calculate dates, status, persist to tracking tables)
   - If processing throws → `500`
7. Return success

**Success Response `200`:**
```json
{
  "success": true,
  "data": {
    "message": "Project recalculated successfully",
    "base_id": "AW-123050",
    "sub_id": "1"
  }
}
```

**Failure Responses:**
| Status | Reason |
|---|---|
| 400 | base_id or sub_id is empty/whitespace |
| 401 | Invalid/missing JWT |
| 404 | No ERP records found for this project |
| 500 | Step definitions not loaded / processing error |

---

## 10. Background Job — How Project Status Is Calculated

This runs automatically every 30 minutes. Understanding this helps frontend devs know why data might be up to 30 minutes stale.

### Full Cycle Steps:
1. Fetch all activity type definitions (step configs with field mappings and workday durations)
2. Fetch all ERP records from `erpConsolidateData`
3. Get unique project keys `(base_id, sub_id)`
4. For each project (with 0.1s delay between each to avoid overload):
   a. Filter ERP rows for this project
   b. Build 9 steps with planned/actual/expected dates using:
      - ERP mapped fields (when configured)
      - Cascade fallback (previous step's planned_end → next step's planned_start)
      - Train-delay model (if a step is delayed, all downstream steps shift)
   c. Calculate overall project status:
      - Check each step's actual vs planned dates
      - Apply hard deadline check: if today > `CUST_ORDER_LINE_WANT_DATE` → force `delayed`
      - If last step's planned_end > deadline → force `delayed`
   d. Persist to:
      - `mpsEventTracker` (one record per project, upsert)
      - `mpsJobTimeline` (one record per phase per project, upsert)
      - `mpsSalesOrderDateChangeLog` (if delivery date changed)
5. Log cycle summary: total processed, errors, duration

### Step Status Values (per phase):
| Value | Meaning |
|---|---|
| `pending` | No actual_start yet |
| `in_progress` | Has actual_start, no actual_end |
| `completed` | Has actual_end |

### Transaction Types:
| Value | Meaning |
|---|---|
| `NEW` | New manufacturing order |
| `REPEAT` | Repeated production order |
| `REPAIR` | Repair order |

Each type has different workday durations per phase. Unknown types default to `NEW`.

---

## 11. Key Business Concepts for Frontend

### Event Status
| Value | Display | Color |
|---|---|---|
| `on_track` | On Track | Green |
| `delayed` | Delayed | Red |

### 9 Production Phases (fixed order, always shown)
| # | Phase Name |
|---|---|
| 1 | Sales Order Creation |
| 2 | Release of BOM & Work Order |
| 3 | Purchase Requisition & Planning |
| 4 | Purchase Order Creation |
| 5 | Receiving Part |
| 6 | Inward Inspection |
| 7 | Material Issue to Production |
| 8 | Production / Sub Assembly Execution |
| 9 | Final Assembly / Work Order Completion |

### Date Fields Explained
| Field | Meaning |
|---|---|
| `planned_start` / `planned_end` | Originally scheduled dates (never change) |
| `actual_start` / `actual_end` | Real dates from ERP when work happened |
| `expected_start` / `expected_end` | Recalculated realistic dates accounting for delays |
| `customer_want_date` | Hard delivery deadline set by customer |

### progressPercent Calculation
```
progressPercent = (number of records with actual_end_date / total records for phase) × 100
```
- `100` = phase fully complete
- `0` = not started
- `40` = partially complete

---

## 12. Environment Variables (Backend)

| Variable | Description |
|---|---|
| `POCKETBASE_URL` | PocketBase database URL |
| `PB_ADMIN_EMAIL` | PocketBase admin email |
| `PB_ADMIN_PASSWORD` | PocketBase admin password |
| `PLANT_CODE` | Plant prefix for all collections (e.g. `ASWNDUBAI`) |
| `PUBLIC_KEY` | RS256 public key for JWT verification (base64, no BEGIN/END headers) |
| `DEBUG` | `True` for dev (exposes error details in 422/500 responses) |

**Run server:**
```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

---

## 13. Database Collections Reference

All collections are prefixed with `PLANT_CODE` (e.g. `ASWNDUBAI_`):

| Collection | Purpose |
|---|---|
| `erpConsolidateData` | Source ERP data (work orders, BOM, PO, GRN) |
| `mpsEventTracker` | Processed project status (one row per project) |
| `mpsJobTimeline` | Per-phase timeline data (9 rows per project) |
| `mpsActivityType` | Step/phase definitions with field mappings |
| `mpsEventTypes` | Event type master list |
| `mpsNotes` | User-added notes per project |
| `noteType` | Delay reason types |
| `ERPSyncJobData` | Customer and job metadata |
| `schedule` | Production schedule data |
| `machines` | Machine/equipment master list |
| `mpsSalesOrderDateChangeLog` | Audit log of delivery date changes |
