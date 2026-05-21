# PAC — Page Action Contract

**Specification v2.0 — Draft for Public Review**
**May 2026**

---

## Abstract

PAC is a JSON document format that lets web pages declare what actions an agent can take on them. It is to AI agents what `robots.txt` is to crawlers and `sitemap.xml` is to search engines — a small, declarative file that makes the web machine-negotiable without changing how it works for humans.

A PAC document answers one question: **"What can an agent do on this page, right now, for this user?"**

It does not replace existing web infrastructure. It annotates it.

---

## 1. Motivation

AI agents interact with web pages by parsing DOM trees or interpreting screenshots. Both approaches reverse-engineer user intent from surfaces designed for human eyes.

The server already knows what each page means. It knows what actions are available, what data is displayed, what state the user is in, and what happens next. This information exists at render time and is discarded before it reaches any agent.

Existing standards address parts of this:

- **OpenAPI** describes what a *service* can do in general.
- **ARIA** describes UI *structure* for screen readers.
- **MCP** describes what *tools* an agent can call.
- **HTML forms** describe *input fields* for humans.

None of these answer the page-level question: **what can this specific user do on this specific page in this specific moment?** OpenAPI documents the API catalog. PAC documents the current moment.

PAC fills this gap with a single JSON document per page.

---

## 2. The PAC Document

A PAC document is a JSON object served at a URL. It describes the actions available on one page for the current user session.

```json
{
  "pac": "1.0",

  "page": {
    "title": "New Leave Request",
    "description": "Submit a leave of absence request for manager approval.",
    "url": "/leave/new"
  },

  "state": {
    "employee": "Alex Chen",
    "remainingAnnualDays": 14,
    "manager": "Jordan Park",
    "existingRequests": 2
  },

  "actions": [
    {
      "id": "submit-request",
      "label": "Submit Leave Request",
      "description": "Sends the request to your manager for approval. You will receive an email confirmation.",
      "endpoint": "/api/leave/submit",
      "method": "POST",
      "confirm": true,
      "destructive": false,
      "schema": {
        "type": "object",
        "properties": {
          "leaveType": {
            "type": "string",
            "enum": ["Annual Leave", "Sick Leave", "Parental Leave", "Personal Leave"],
            "description": "Type of leave requested"
          },
          "startDate": {
            "type": "string",
            "format": "date",
            "description": "First day of leave"
          },
          "endDate": {
            "type": "string",
            "format": "date",
            "description": "Last day of leave"
          },
          "reason": {
            "type": "string",
            "description": "Brief reason for the request"
          },
          "coveringColleague": {
            "type": "string",
            "description": "Name of colleague covering your responsibilities"
          }
        },
        "required": ["leaveType", "startDate", "endDate"]
      },
      "result": {
        "success": "Request submitted. Manager will respond within 2 business days.",
        "nextPage": "/leave/{requestId}/submitted"
      }
    },
    {
      "id": "save-draft",
      "label": "Save as Draft",
      "description": "Saves the form without submitting. You can return to it later.",
      "endpoint": "/api/leave/draft",
      "method": "POST",
      "confirm": false,
      "schema": { "$ref": "#/actions/0/schema" }
    }
  ],

  "auth": {
    "type": "bearer",
    "tokenUrl": "/oauth/token",
    "hint": "Standard OAuth2 — use existing app credentials."
  }
}
```

That is a complete PAC document. There is no other format, no other transport, no other mechanism.

---

## 3. Schema

### 3.1 Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `pac` | string | Yes | Spec version. Currently `"1.0"`. |
| `page` | object | Yes | Page metadata. |
| `state` | object | No | Current page data visible to the user. Freeform JSON. The agent reads this as context for decision-making. |
| `actions` | array | Yes | Available actions on this page. May be empty. |
| `auth` | object | No | How to authenticate to the action endpoints. Follows OpenAPI Security Scheme format. |

### 3.2 Action Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `id` | string | Yes | — | Unique identifier for this action within the page. |
| `label` | string | Yes | — | Human-readable name. |
| `description` | string | Yes | — | What this action does and what happens after. Written for an agent to understand consequences. |
| `endpoint` | string | Yes | — | Relative or absolute URL. |
| `method` | string | No | `POST` | HTTP method. |
| `confirm` | boolean | No | `false` | If `true`, the agent SHOULD confirm with the user before executing. |
| `destructive` | boolean | No | `false` | If `true`, the action is irreversible. |
| `schema` | object | No | — | JSON Schema describing the expected request body. Standard JSON Schema draft 2020-12. |
| `result` | object | No | — | Hints about what happens on success: a message, a next page URL, or both. |

### 3.3 The `state` Object

The `state` object is freeform JSON representing data currently visible on the page. It gives the agent the context it needs to make decisions without parsing HTML.

An OpenAPI spec tells the agent the *shape* of an endpoint. The `state` object tells the agent the *situation* — remaining leave days, current balance, pending items, who the manager is. This is the information the agent would otherwise have to extract from the DOM.

The `state` object is read-only context. It is not submitted with actions.

### 3.4 The `confirm` Field

`confirm: true` means the agent should get explicit user confirmation before calling this endpoint. The protocol does not prescribe how confirmation happens. That is the agent framework's responsibility.

How different systems handle `confirm: true`:

- **ChatGPT:** shows a confirmation card in chat before calling the function.
- **Claude:** describes the action and asks "Should I proceed?"
- **A browser extension:** shows a popup over the page with action details.
- **An enterprise system:** uses a cryptographic approval gate with non-exportable browser keys and payload binding.

All of these are valid. PAC declares the *intent* (this action needs confirmation). The mechanism is chosen by whoever runs the agent.

---

## 4. Discovery

Agents discover PAC documents through three mechanisms, in order of preference:

### 4.1 HTML Link Tag (Recommended)

```html
<link rel="pac" href="/pac/leave/new" type="application/pac+json" />
```

Agents that can access page HTML (browser extensions, tools that fetch the page) find the PAC URL here.

### 4.2 HTTP Response Header

```http
Link: </pac/leave/new>; rel="pac"; type="application/pac+json"
```

Agents that receive HTTP responses but don't parse HTML (API clients, server-side agent runners) find the PAC URL here. This also works for non-HTML responses (JSON APIs that have associated UI pages).

### 4.3 Well-Known Path Convention

```
HTML page:     /leave/new
PAC document:  /.well-known/pac/leave/new
```

Agents that know the page URL can construct the PAC URL by convention, without fetching the HTML first.

Servers SHOULD support at least one of these. Supporting all three maximizes compatibility.

---

## 5. Integration

### 5.1 Adding PAC to an Existing Application

Adding PAC support requires two things:

**1. A route that returns the PAC document for each page.**

```python
# FastAPI
from pac import pac_document, action

@app.get("/pac/leave/new")
async def leave_request_pac(user: User = Depends(get_current_user)):
    return pac_document(
        page={"title": "New Leave Request", "url": "/leave/new"},
        state={
            "employee": user.name,
            "remainingAnnualDays": user.remaining_annual_days,
            "manager": user.manager.name
        },
        actions=[
            action(
                id="submit-request",
                label="Submit Leave Request",
                description="Sends the request to your manager for approval.",
                endpoint="/api/leave/submit",
                method="POST",
                confirm=True,
                schema=LeaveRequestSchema  # existing Pydantic model
            ),
            action(
                id="save-draft",
                label="Save as Draft",
                endpoint="/api/leave/draft",
                schema=LeaveRequestSchema
            )
        ]
    )
```

**2. A `<link>` tag in the HTML page.**

```html
<link rel="pac" href="/pac/leave/new" type="application/pac+json" />
```

The action endpoints (`/api/leave/submit`, `/api/leave/draft`) already exist. PAC doesn't change them. It documents them at the page level.

### 5.2 Generating PAC from Existing Sources

For applications that already have OpenAPI specs, the PAC document can be generated automatically by selecting which API operations apply to which page and adding the `state` context:

```python
# Generate PAC from OpenAPI + page context
pac = pac_from_openapi(
    openapi_spec="openapi.yaml",
    operations=["submitLeaveRequest", "saveLeaveDraft"],
    state=get_page_state(user),
    page_url="/leave/new"
)
```

For applications that use MCP, PAC documents can be generated from MCP tool definitions:

```python
# Generate PAC from MCP tools + page context
pac = pac_from_mcp_tools(
    tools=["submit_leave_request", "save_leave_draft"],
    state=get_page_state(user),
    page_url="/leave/new"
)
```

PAC composes with existing standards. It does not replace them.

---

## 6. How Agents Use PAC

### 6.1 Agent Reads the PAC Document

```http
GET /pac/leave/new HTTP/1.1
Host: hr.acme.com
Authorization: Bearer <user-token>
Accept: application/pac+json
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/pac+json
Cache-Control: no-store
```

```json
{
  "pac": "1.0",
  "page": { "title": "New Leave Request", "url": "/leave/new" },
  "state": { "employee": "Alex Chen", "remainingAnnualDays": 14, "manager": "Jordan Park" },
  "actions": [ ... ]
}
```

### 6.2 Agent Reasons Over It

The agent receives structured JSON. It sees the available actions, their schemas, which ones need confirmation, and the current page state. It decides what to do using its own reasoning — PAC doesn't prescribe agent architecture.

### 6.3 Agent Calls the Endpoint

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

The agent calls the existing API endpoint directly with the existing auth. PAC doesn't proxy, intercept, or mediate the call. The endpoint is a normal REST endpoint that already exists.

### 6.4 If `confirm: true`

Before making the call, the agent should confirm with the user. How it does this depends on the agent framework:

```
Agent: "I'd like to submit your annual leave request:
        June 2–6, 2026 (5 days). Covering: Jamie Osei.
        Your manager Jordan Park will be notified.
        Should I proceed?"

User:   "Yes, go ahead."

Agent:  [calls POST /api/leave/submit]
```

The confirmation is between the user and the agent. The server doesn't need to know how it happened.

---

## 7. Security Considerations

### 7.1 What PAC Trusts

PAC documents are served by the application server. The agent trusts the PAC document the same way it trusts any API response — because the user chose to use this application and authenticated to it.

If the server is malicious, the PAC document lies. This is the same trust model as the rest of the web: if you're on a malicious website, everything it tells you is suspect. PAC doesn't solve this and doesn't pretend to.

### 7.2 The `confirm` Field Is a Hint, Not a Gate

`confirm: true` is a declaration that the server considers this action consequential. It is not a security boundary. A malicious or prompt-injected agent can ignore it.

The security boundary is the *agent framework's* responsibility. A well-built agent runner should:

- Always show confirmation for `confirm: true` actions.
- Always show confirmation for `destructive: true` actions.
- Never auto-execute actions from PAC documents fetched from untrusted origins.

For environments that need cryptographic enforcement (regulated industries, high-value transactions), we publish a separate companion spec: **PAC-Confirm** (see Section 9).

### 7.3 Prompt Injection

The `state` object contains page data that will be read by the agent's LLM. If this data includes user-generated content, it can contain prompt injection.

PAC doesn't solve prompt injection. No protocol can. But PAC *reduces the surface* compared to DOM/screenshot approaches:

- The `state` object is a structured JSON document, not a raw HTML page with thousands of nodes. The server chooses exactly what to include.
- Action schemas are JSON Schema, not natural language embedded in HTML. The agent doesn't need to infer what fields a form expects.
- The `confirm` field provides a last line of defense: even if the agent is injected, the user gets a chance to review before consequential actions execute.

### 7.4 Scope

PAC does not include an authorization layer. Agents authenticate to action endpoints using the application's existing auth (OAuth2, API keys, session tokens). The PAC document reflects only the actions available to the currently authenticated user — if the user doesn't have permission to cancel orders, the cancel action doesn't appear in the PAC document.

---

## 8. Relationship to Existing Standards

| Standard | What it describes | PAC's relationship |
|----------|------------------|--------------------|
| **OpenAPI** | The full API surface of a service. | PAC selects the relevant subset of API operations for one page and adds contextual state. A PAC document can be generated from OpenAPI. |
| **MCP** | Tools an agent can call. | PAC describes tools in a page context. A PAC action can be exposed as an MCP tool. They compose. |
| **ARIA** | UI structure for screen readers. | ARIA describes what elements are. PAC describes what they do and what calling them means. |
| **HTML forms** | Input fields for humans. | Forms are the human UI for an action. PAC is the machine description of the same action. |
| **JSON Schema** | Data validation. | PAC uses JSON Schema directly for action payloads. No custom format. |
| **robots.txt** | Crawl permissions. | Same pattern: a small declarative file that makes the web machine-negotiable. |
| **HAL / JSON:API** | Hypermedia affordances in API responses. | Similar concept applied to pages instead of API responses. PAC could be seen as "HAL for UI pages." |

PAC does not replace any of these. It sits alongside them.

---

## 9. PAC-Confirm: Optional Cryptographic Approval

For applications that need provable user approval (financial services, healthcare, enterprise compliance), PAC-Confirm is a separate companion specification that adds:

- A browser-side signing mechanism using the Web Crypto API (`extractable: false` ECDSA keys).
- Payload hash binding — the user approves a specific payload, and the signature covers the hash.
- One-time approval tokens with expiry.

PAC-Confirm is published as a standalone spec. It is not required to implement PAC. Most applications will never need it.

When PAC-Confirm is in use, the action declares it:

```json
{
  "id": "wire-transfer",
  "confirm": true,
  "confirmMethod": "pac-confirm-v1",
  "label": "Initiate Wire Transfer",
  "endpoint": "/api/transfers/initiate",
  "schema": { ... }
}
```

The agent framework recognizes `confirmMethod: "pac-confirm-v1"` and activates the cryptographic approval flow instead of a simple text confirmation. The PAC document itself is unchanged — only the confirmation mechanism upgrades.

---

## 10. What PAC Is Not

**PAC is not a transport protocol.** It's a JSON document format. You fetch it over HTTP.

**PAC is not an auth system.** Use your existing auth. PAC documents are served behind the same auth as your HTML pages.

**PAC is not a workflow engine.** Each PAC document describes one page. Multi-page workflows are sequences of pages, each with their own PAC document. The agent navigates between them.

**PAC is not a rendering system.** It doesn't change how your pages look. HTML is for humans. PAC is for agents. They coexist.

**PAC is not a browser coordination protocol.** The browser doesn't need to know PAC exists (unless you opt into PAC-Confirm). The agent reads the PAC document server-to-server.

**PAC is not an alternative to MCP or OpenAPI.** It composes with them. MCP describes tools. OpenAPI describes APIs. PAC describes what's relevant on this page right now.

---

## 11. Content Type

PAC documents use the content type `application/pac+json`.

Servers MUST set `Cache-Control: no-store` on PAC responses because they contain user-specific state. A cached PAC document for user A served to user B's agent would expose user A's data.

---

## 12. Versioning

The `pac` field in the document indicates the specification version. Changes to the required field set constitute a major version change. Additions of optional fields are minor version changes and do not break existing consumers.

Agents SHOULD ignore fields they don't recognize. Servers SHOULD NOT remove fields that were present in earlier versions of the same PAC endpoint.

---

## Appendix A: Minimal Implementation

The smallest possible PAC integration is three lines of HTML and a JSON endpoint:

```html
<!-- In your existing page -->
<link rel="pac" href="/pac/leave/new" type="application/pac+json" />
```

```python
# In your existing server
@app.get("/pac/leave/new")
async def pac(user: User = Depends(get_current_user)):
    return {
        "pac": "1.0",
        "page": {"title": "New Leave Request", "url": "/leave/new"},
        "actions": [{
            "id": "submit",
            "label": "Submit Leave Request",
            "description": "Sends to your manager for approval.",
            "endpoint": "/api/leave/submit",
            "method": "POST",
            "confirm": True,
            "schema": LeaveRequestSchema.model_json_schema()
        }]
    }
```

No middleware. No WebSocket. No browser script. No separate auth server.

The agent fetches the JSON document, reads the actions, and calls the existing endpoints.

---

## Appendix B: FAQ

**Why not just use OpenAPI?**

OpenAPI describes the full API surface of a service. PAC describes the actions available on one page for one user in one moment. OpenAPI says "this endpoint exists and accepts this shape." PAC says "on this page, right now, this user can take these actions, and here's the current context."

**Why not just use MCP?**

MCP connects agents to tools. PAC describes which tools are relevant on which page with what context. An MCP server could read PAC documents to auto-generate page-contextual tools. They compose naturally.

**Why JSON instead of markdown?**

Protocols need determinism, validation, and composability. JSON Schema is an industry standard that every agent framework already parses. Markdown optimizes for human readability, which is not the same thing.

**Why not just build better DOM parsers?**

DOM parsing is reverse-engineering. The server already knows the answer. Having it write the answer down costs less than having every agent independently figure it out from pixel layouts.

**Is this the semantic web again?**

No. The semantic web tried to make all data universally machine-readable. PAC makes one specific thing machine-readable: what actions are available on this page. It's a small, practical file format, not an ontology.

**Why is security declarative instead of enforced?**

Because the enforcement mechanism depends on the deployment context. A ChatGPT plugin confirms in chat. A browser extension confirms in a popup. An enterprise system uses cryptographic signatures. PAC declares the intent ("this action needs confirmation"). The mechanism is chosen by whoever runs the agent. For environments that need enforcement, PAC-Confirm provides it as a separate spec.

---

*This specification is a draft for public review. Feedback is welcome on the document format, the discovery mechanism, the relationship with existing standards, and whether the `state` object is the right abstraction for page context.*

*License: CC BY 4.0*
