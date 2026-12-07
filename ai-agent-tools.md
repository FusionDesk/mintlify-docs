# AI Agent Tools & Custom Webhooks

FusionDesk AI Agents support **built-in Genkit tools** and **custom user-defined webhook tools** so agents can look up customer context, update tickets, search the knowledge base, escalate to humans, and call your external APIs.

---

## Security & Customer Isolation

- **Server-bound `organizationId` & `customerId`**: The LLM never supplies `organizationId` or `customerId` as tool parameters. Both are bound server-side from the active ticket or conversation.
- **Cross-customer protection**: Built-in ticket and profile tools verify that `ticket.organizationId === organizationId` and `ticket.sender.uid === customerId` before returning or modifying any record.
- **SSRF protection**: Custom webhook URLs are validated to block `localhost`, `127.0.0.1`, `169.254.169.254`, `.local`/`.internal` hostnames, and private RFC1918 IP ranges.

---

## Built-in Tools

| Tool | Description |
| :--- | :--- |
| `get_my_tickets` | Lists recent tickets belonging to the active customer in the organization. |
| `get_ticket_details` | Fetches a specific ticket owned by the active customer. |
| `add_ticket_reply` | Adds a reply or status update to a ticket owned by the active customer. |
| `search_kb_articles` | Searches published Knowledge Base articles for the organization. |
| `get_my_profile` | Returns the active customer's own profile (`name`, `email`, `role`). |
| `escalate_to_human` | Marks the ticket or conversation as escalated and unassigns the AI agent. |

---

## Custom Webhook Tools

Organization admins can define custom webhook tools in **Automation → AI Agent → Custom Webhook Tools** (stored in `organizations/{organizationId}/aiTools`).

### Webhook Payload (`POST`)

```json
{
  "organizationId": "org_123",
  "customerId": "cust_456",
  "toolName": "lookup_order_status",
  "arguments": {
    "orderId": "ORD-9876"
  },
  "timestamp": 1733500000000
}
```

### Verifying `X-FusionDesk-Signature`

If a signing secret is configured on the tool, FusionDesk sends:

```
X-FusionDesk-Signature: sha256=<hex-hmac-sha256>
```

Verify it in your webhook handler:

```js
import crypto from "node:crypto";

const expected =
  "sha256=" + crypto.createHmac("sha256", WEBHOOK_SECRET).update(rawBody).digest("hex");
const valid = crypto.timingSafeEqual(
  Buffer.from(signatureHeader),
  Buffer.from(expected),
);
```
