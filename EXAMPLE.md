# PAC — Worked Example

**A leave request submission from discovery to execution**

---

## The Application

Acme HR Portal (`hr.acme.com`). An employee wants to submit a leave request. Their agent (ChatGPT, Claude, or any agent framework) helps them.

## Step 1: Agent Discovers the PAC Document

The agent fetches the page (or just its headers):

```http
GET /leave/new HTTP/1.1
Host: hr.acme.com
Authorization: Bearer <user-token>
```

The response includes:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Link: </pac/leave/new>; rel="pac"; type="application/pac+json"
```

The agent sees the `Link` header and fetches the PAC document.

## Step 2: Agent Reads the PAC Document

```http
GET /pac/leave/new HTTP/1.1
Host: hr.acme.com
Authorization: Bearer <user-token>
Accept: application/pac+json
```

```json
{
  "pac": "1.0",
  "page": {
    "title": "New Leave Request",
    "url": "/leave/new",
    "description": "Submit a leave of absence request for manager approval."
  },
  "state": {
    "employee": "Alex Chen",
    "employeeId": "E-1042",
    "remainingAnnualDays": 14,
    "remainingSickDays": 8,
    "manager": "Jordan Park",
    "pendingRequests": 0
  },
  "actions": [
    {
      "id": "submit-request",
      "label": "Submit Leave Request",
      "description": "Sends the request to your manager (Jordan Park) for approval. You will receive an email confirmation. Manager typically responds within 2 business days.",
      "endpoint": "/api/leave/submit",
      "method": "POST",
      "confirm": true,
      "destructive": false,
      "schema": {
        "type": "object",
        "properties": {
          "leaveType": {
            "type": "string",
            "enum": ["Annual Leave", "Sick Leave", "Parental Leave", "Personal Leave"]
          },
          "startDate": { "type": "string", "format": "date" },
          "endDate": { "type": "string", "format": "date" },
          "reason": { "type": "string" },
          "coveringColleague": { "type": "string" }
        },
        "required": ["leaveType", "startDate", "endDate"]
      },
      "result": {
        "success": "Leave request submitted. Your manager will be notified.",
        "nextPage": "/leave/{requestId}/submitted"
      }
    },
    {
      "id": "save-draft",
      "label": "Save as Draft",
      "description": "Saves the current form state without submitting.",
      "endpoint": "/api/leave/draft",
      "method": "POST",
      "confirm": false,
      "schema": { "$ref": "#/actions/0/schema" }
    }
  ],
  "auth": {
    "type": "bearer",
    "hint": "Use existing OAuth2 token from app login."
  }
}
```

## Step 3: Agent Reasons

The agent reads structured JSON. No DOM parsing, no screenshot, no custom directives. Standard JSON Schema that every agent framework already handles natively.

Agent's internal reasoning:

```
State shows: Alex Chen, 14 remaining annual days, manager is Jordan Park, 0 pending requests.
User wants: annual leave for first week of June.
Available actions: submit-request (confirm required), save-draft.
submit-request schema requires: leaveType, startDate, endDate. Optional: reason, coveringColleague.
I'll construct the payload and confirm with the user because confirm=true.
```

## Step 4: Agent Confirms with User

Because `confirm: true`, the agent asks before executing:

```
Agent: "I'll submit your annual leave request to Jordan Park:

        • Leave type: Annual Leave
        • Dates: June 2–6, 2026 (5 working days)
        • You have 14 annual days remaining — this will use 5.
        • I'll note 'Family holiday' as the reason and Jamie Osei as cover.

        Should I submit this?"

User:   "Yes."
```

## Step 5: Agent Calls the Endpoint

```http
POST /api/leave/submit HTTP/1.1
Host: hr.acme.com
Authorization: Bearer <user-token>
Content-Type: application/json

{
  "leaveType": "Annual Leave",
  "startDate": "2026-06-02",
  "endDate": "2026-06-06",
  "reason": "Family holiday.",
  "coveringColleague": "Jamie Osei"
}
```

This is a normal API call to an existing endpoint. PAC didn't proxy it, intercept it, or add middleware. The endpoint doesn't know PAC exists.

```json
{
  "status": "submitted",
  "requestId": "LVR-2024-0312",
  "message": "Leave request submitted. Your manager has been notified."
}
```

## Step 6: Agent Follows the Next Page (Optional)

The PAC document hinted `nextPage: "/leave/{requestId}/submitted"`. If the agent wants to continue, it fetches the next PAC document:

```http
GET /pac/leave/LVR-2024-0312/submitted HTTP/1.1
```

And receives the PAC for the confirmation page — which might have actions like "Withdraw Request" or "Download Confirmation PDF."

## What Happened

The entire interaction was:

| Step | What | Protocol |
|------|------|----------|
| Discover PAC | Read `Link` header from page response | HTTP |
| Read PAC | `GET /pac/leave/new` | HTTP + JSON |
| Confirm | Agent asks user in chat | Agent framework (not PAC) |
| Execute | `POST /api/leave/submit` | Existing REST API |
| **Total** | **2 HTTP GETs + 1 HTTP POST** | **No WebSocket. No browser script. No middleware.** |

---

## The Same Flow as an MCP Tool

The PAC document can be mechanically converted to an MCP tool definition:

```json
{
  "name": "submit_leave_request",
  "description": "Sends the request to your manager (Jordan Park) for approval. You will receive an email confirmation.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "leaveType": { "type": "string", "enum": ["Annual Leave", "Sick Leave", "Parental Leave", "Personal Leave"] },
      "startDate": { "type": "string", "format": "date" },
      "endDate": { "type": "string", "format": "date" },
      "reason": { "type": "string" },
      "coveringColleague": { "type": "string" }
    },
    "required": ["leaveType", "startDate", "endDate"]
  }
}
```

PAC adds what MCP doesn't: the page context (`state`), the confirmation hint, the next-page pointer, and the fact that this tool is relevant *on this page right now* — not just that it exists in the abstract.
