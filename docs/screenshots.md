# Adding OpenAccountants to Microsoft Copilot Studio — visual walkthrough

> Screenshots from a fresh Copilot Studio environment. Total time: ~3 minutes from open agent to live MCP tools.

## Step 1 — Open your agent and go to Tools

In your Copilot Studio agent, open the **Tools** tab.

> *[Screenshot placeholder: Tools tab in Copilot Studio agent]*

## Step 2 — Add a new tool

Click **Add a tool** → **Custom** → **Model Context Protocol**.

> *[Screenshot placeholder: tool type selection panel showing the MCP option]*

## Step 3 — Configure the MCP server

Fill in:
- **Server name:** `OpenAccountants`
- **Server URL:** `https://www.openaccountants.com/api/mcp`
- **Authentication:** Tool calls allow limited guest use, then need a free OpenAccountants sign-in (OAuth 2.0, per the [server card](https://www.openaccountants.com/.well-known/mcp/server-card.json)). The bundled certification package omits OAuth `securityDefinitions` (guest-tier access only); configure OAuth 2.0 in Copilot Studio if you need signed-in access beyond guest limits.
- **Description:** *Tax skills with sources and version-specific review status. Check each fetched version's published review record.*

Click **Add server**.

> *[Screenshot placeholder: MCP server configuration form filled with the values above]*

## Step 4 — Confirm tool discovery

The wizard discovers the 6 hosted MCP v1.5.0 tools and their schemas:

- `start` — front door; pass `intent` (and optional `jurisdiction`, `acting_as`, `reason`, `taxpayer_type`) to get skills to open with `get_skill` or a jurisdiction menu; empty `intent` lists topics and jurisdiction codes
- `get_skill` — open a skill by `slug` with approval label (`approved` or `not_yet_approved`), `section_index` and provenance footer; call again with `sections` (integer indices) or `all_sections: true` for parts not inlined
- `get_deadlines` — filing and payment deadlines and recurring filing rhythms for a country or US state
- `validate_vat_number` — live VIES check for EU 27 + `XI` (Northern Ireland; use `EL` for Greece)
- `compute` — deterministic tax calculations for supported `engine` values using user-supplied `facts`
- `share_with_openaccountants` — only when the user asks, to send an anonymised `note` (no PII) or request paid accountant review (`request_review: true`)

> *[Screenshot placeholder: discovered tool list with descriptions and permissions]*

Click **Add to agent** for each tool the agent needs. Expose `share_with_openaccountants` only in a workflow that requires it, and invoke it only at the user's explicit request with agreement to share the specified information.

## Step 5 — Save and publish

Save your agent and publish. The next time it's invoked, it'll have full access to OpenAccountants.

> *[Screenshot placeholder: agent test panel with a sample tax question + the agent calling get_skill in response]*

## Example test conversation

After publishing, ask your agent:

> **You:** I'm a Maltese freelancer earning EUR 45,000 from foreign clients. What VAT obligations do I have?
>
> **Agent:** *Calls `start({intent: "VAT", jurisdiction: "MT"})` → opens the returned skill with `get_skill({slug: "malta-vat-return"})` (passing `sections` or `all_sections: true` for parts not inlined) → walks the user through Article 10 vs Article 11, the EUR 35,000 threshold, EU reverse charge logic, and cites the fetched skill and its approval label (`approved` with accountant details, or `not_yet_approved`). Name a reviewer only when the fetched record shows `approved` with accountant details; preserve the provenance footer and handoff link.*

If you get this kind of response, the integration is working.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Generative orchestration is required" | Enable it: agent settings → Generative AI → Generative orchestration ON |
| Tools don't appear after adding the server | Refresh the page. Discovery takes a few seconds the first time. |
| 429 rate-limit errors | The MCP endpoint is rate-limited to 60 req/min per IP. A busy enterprise agent shouldn't hit it. If you do, contact `info@openaccountants.com` for a dedicated allocation. |
| HTTP 5xx errors | Server-side. Email `info@openaccountants.com` with the request timestamp and we'll investigate. Status page coming soon. |
