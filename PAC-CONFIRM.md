# PAC-Confirm — Cryptographic Approval for PAC Actions

**Companion specification for regulated environments**

---

## Purpose

PAC declares that certain actions need confirmation (`confirm: true`). By default, how confirmation happens is the agent framework's responsibility — a chat dialog, a popup, a voice prompt.

PAC-Confirm replaces the soft confirmation with a hard cryptographic guarantee: a browser-signed, payload-bound, one-time approval token that the action endpoint verifies before executing.

Use PAC-Confirm when you need to prove — to an auditor, a regulator, or a court — that a specific human approved a specific action with a specific payload at a specific time.

---

## When to Use This

Most applications do not need PAC-Confirm. Use it when:

- Regulatory compliance requires provable user consent for each action (financial services, healthcare).
- The value at stake justifies the engineering cost (wire transfers, contract execution).
- You need a tamper-evident audit trail of human approvals.

If your application is an HR portal, a project tracker, or a content editor — standard PAC with agent-framework confirmation is sufficient.

---

## How It Works

### 1. PAC Document Declares the Confirm Method

```json
{
  "id": "wire-transfer",
  "label": "Initiate Wire Transfer",
  "confirm": true,
  "confirmMethod": "pac-confirm-v1",
  "endpoint": "/api/transfers/initiate",
  "schema": { ... }
}
```

The `confirmMethod` field tells the agent framework: don't use a soft confirmation. Use the PAC-Confirm protocol.

### 2. Browser Holds a Non-Exportable Signing Key

On first visit to a PAC-Confirm-enabled site, a small JavaScript snippet (delivered by the application, not by PAC) generates an ECDSA P-256 keypair:

```javascript
const keyPair = await crypto.subtle.generateKey(
  { name: "ECDSA", namedCurve: "P-256" },
  false,  // extractable: false — private key bytes never leave the browser's crypto engine
  ["sign", "verify"]
);
```

The public key is registered with the server. The private key stays in IndexedDB, inaccessible to any JavaScript including injected scripts.

### 3. Agent Requests Approval Through the Browser

When the agent wants to execute a `pac-confirm-v1` action, it sends the payload to a browser-side approval component (extension or JS widget) rather than confirming in chat.

The browser component shows the user:

```
┌──────────────────────────────────────┐
│  Agent wants to execute:             │
│                                      │
│  Initiate Wire Transfer              │
│  Amount: $50,000 to Acme Suppliers   │
│                                      │
│  [ Deny ]            [ Approve ]     │
└──────────────────────────────────────┘
```

### 4. Browser Signs the Approval

On approval, the browser signs a payload containing:

```json
{
  "actionId": "wire-transfer",
  "payloadHash": "sha256:<hash-of-action-payload>",
  "timestamp": 1716200300,
  "nonce": "<unique-nonce>"
}
```

The signature is produced using the non-exportable private key. No JavaScript can read the key bytes — the browser's cryptographic engine performs the operation.

### 5. Agent Submits Action + Signed Approval

```http
POST /api/transfers/initiate HTTP/1.1
Authorization: Bearer <user-token>
X-PAC-Confirm: <base64-ecdsa-signature>
X-PAC-Confirm-Payload: <base64-signed-payload>
Content-Type: application/json

{ "amount": 50000, "recipient": "Acme Suppliers", ... }
```

### 6. Endpoint Verifies

The endpoint checks:
- Signature is valid against the registered public key.
- `payloadHash` matches the hash of the submitted request body.
- `nonce` has not been used before (one-time use).
- `timestamp` is within a 60-second window.

If any check fails, the action is rejected.

---

## What This Proves

- **Human presence.** The signing operation requires user interaction in the browser.
- **Payload integrity.** The user approved *this specific payload*, not a different one.
- **Temporal binding.** The approval is valid for one execution within a narrow time window.
- **Non-forgeability.** A compromised agent cannot produce a valid signature because the private key is non-exportable.

## What This Does Not Prove

- **User understanding.** The user may have clicked Approve without reading the details. Cryptography proves intent to approve, not comprehension of consequences. This is the same limitation as every consent mechanism, including physical signatures.
- **Server honesty.** If the server lies about what the action does, the user approves based on false information. PAC-Confirm binds the payload, not the semantics.

---

## Relationship to PAC

PAC-Confirm is strictly optional. The core PAC spec works without it. PAC-Confirm adds a `confirmMethod` field to the action object and a pair of HTTP headers to the action request. No other part of PAC changes.

Applications can mix — some actions use `confirm: true` (soft, agent-framework confirmation) and others use `confirmMethod: "pac-confirm-v1"` (hard, cryptographic confirmation) on the same page.

---

*License: CC BY 4.0*
