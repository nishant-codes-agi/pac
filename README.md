# PAC — Page Action Contract

> A JSON document format that tells AI agents what they can do on a web page.

PAC is to agents what `robots.txt` is to crawlers — a small, declarative file that makes the web machine-negotiable without changing how it works for humans.

A PAC document answers one question: **"What can an agent do on this page, right now, for this user?"**

---

## What It Looks Like

Your web page serves HTML to humans as usual. Alongside it, you publish a JSON document:

```json
{
  "pac": "1.0",
  "page": { "title": "New Leave Request", "url": "/leave/new" },
  "state": {
    "employee": "Alex Chen",
    "remainingAnnualDays": 14,
    "manager": "Jordan Park"
  },
  "actions": [
    {
      "id": "submit-request",
      "label": "Submit Leave Request",
      "description": "Sends the request to your manager for approval.",
      "endpoint": "/api/leave/submit",
      "method": "POST",
      "confirm": true,
      "schema": {
        "type": "object",
        "properties": {
          "leaveType": { "type": "string", "enum": ["Annual Leave", "Sick Leave", "Parental Leave", "Personal Leave"] },
          "startDate": { "type": "string", "format": "date" },
          "endDate": { "type": "string", "format": "date" }
        },
        "required": ["leaveType", "startDate", "endDate"]
      }
    }
  ]
}
```

The agent reads it, understands what's possible, confirms with the user, and calls your existing API endpoint. No middleware. No WebSocket. No browser script.

## Why Not Just Use OpenAPI / MCP / ARIA?

Those standards answer different questions:

| Standard | Question it answers |
|----------|---|
| **OpenAPI** | "What endpoints does this service have?" |
| **MCP** | "What tools can this agent call?" |
| **ARIA** | "What UI elements are on this page?" |
| **PAC** | "What can this user do on this page right now?" |

OpenAPI documents the API catalog. MCP documents available tools. PAC documents the **current moment** — which actions are relevant here, what the user's state is, and whether to confirm before acting. PAC composes with all of these. It doesn't replace them.

## Minimal Integration

One `<link>` tag and one JSON endpoint:

```html
<link rel="pac" href="/pac/leave/new" type="application/pac+json" />
```

```python
@app.get("/pac/leave/new")
async def pac(user = Depends(get_current_user)):
    return {
        "pac": "1.0",
        "page": {"title": "New Leave Request", "url": "/leave/new"},
        "actions": [{
            "id": "submit",
            "label": "Submit Leave Request",
            "description": "Sends to your manager for approval.",
            "endpoint": "/api/leave/submit",
            "confirm": True,
            "schema": LeaveRequestSchema.model_json_schema()
        }]
    }
```

Your existing API endpoints stay unchanged. PAC just documents them at the page level.

---

## Documents

| Document | Description |
|----------|-------------|
| **[SPEC.md](SPEC.md)** | The full specification — document format, schema, discovery, integration, security considerations |
| **[EXAMPLE.md](EXAMPLE.md)** | Complete worked example — leave request from discovery to execution in 3 HTTP calls |
| **[PAC-CONFIRM.md](PAC-CONFIRM.md)** | Optional companion spec for cryptographic approval gates (regulated environments) |

## Design Principles

**Declarative, not prescriptive.** PAC describes what actions exist. It doesn't prescribe how agents reason about them, how confirmation happens, or how errors are handled.

**Compose, don't replace.** PAC uses JSON Schema for payloads. Reuses OAuth2/OpenAPI for auth. Actions point to existing REST endpoints. Nothing new where something existing works.

**Progressive enhancement.** Adding PAC to an existing app is one `<link>` tag and one GET endpoint. No middleware, no WebSocket, no browser script, no build step.

**Transport-agnostic.** PAC is a JSON document format. You can serve it over HTTP, embed it in an API response, include it in an MCP tool listing, or deliver it however you want.

---

## Feedback Welcome

This is a draft for public review. We're particularly interested in:

1. Is `state` (current page data in freeform JSON) the right abstraction, or should it be more structured?
2. Is the `confirm` field sufficient, or do agents need more nuanced execution hints?
3. Should the document include a way to describe relationships between actions (e.g., "submit" depends on "validate")?

---

*License: CC BY 4.0*
