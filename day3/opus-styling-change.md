# Day 3 — Opus Chatbot Config via MCP

## Task

Connect Claude Code to the Opus MCP (`@finchatbot/opus-mcp`), exercise it against one
named test tenant, and ship a styling change end-to-end through the MCP tools —
tenant creation → chatbot creation → style stage → style publish.

## Tenant & chatbot used

- **Tenant:** `Marvellous Day 3 Training` (id `b828e004-9322-4619-a7c6-8f2e08013577`)
- **Chatbot:** `Day 3 Training Bot` (id `e33b5d50-ef4c-4882-9bcf-025c49392559`)
- **Domain:** `training.local` (placeholder domain, not tied to a real site)

Both were created fresh for this exercise so the blast radius is limited to a single,
clearly-named, disposable tenant.

## Steps taken (all via Claude Code + opus-dev MCP tools)

1. Connected `opus-dev` MCP server using a **personal super-admin key** (minted for
   this exercise, not reused from a teammate) — required only because tenant
   creation (`create_tenant`) needs the `tenants:write` scope, which tenant-pinned
   keys don't have.
2. Created the test tenant with `create_tenant`. This tool is confirmation-gated —
   Claude Code surfaced an explicit "type to confirm" style prompt before executing,
   which was reviewed and accepted per-call (not "don't ask again").
3. Switched the Opus dashboard tenant selector to the new tenant and minted a
   **tenant-pinned MCP key**, scoped only to `chatbots:read`, `chatbots:write`,
   `media:read`, `media:write` — deliberately excluding `tenants:write` and
   `deployments:trigger` since neither was needed for the rest of the task.
4. Reconfigured Claude Code's `opus-dev` MCP entry to use the tenant-pinned key
   instead of the super-admin key, restarted, and verified via `/mcp` plus a
   `list_chatbots` call, which correctly returned an empty list scoped to the new
   tenant with no `tenantId` argument required.
5. Created a chatbot with `create_chatbot`, explicitly naming the tenant in the
   prompt (tenant-safe prompting practice). The tool required a domain decision
   up front (`training.local` chosen as a clearly-labelled placeholder) before it
   would proceed.
6. Read the chatbot's current style config — `primaryColor` was unset (`null`).
7. Staged a style change with `update_chatbot_style` (`primaryColor` → `#4F46E5`).
   This writes to a draft, not the live config.
8. Reviewed the staged draft output before publishing.
9. Published with `publish_chatbot_style` (confirmation-gated, accepted per-call).
   `primaryColor` is now live at `#4F46E5` and the draft was cleared.

## Before / after

| Field          | Before | After     |
| -------------- | ------ | --------- |
| `primaryColor` | `null` | `#4F46E5` |

## Additional tool coverage

Beyond the styling flow above, also exercised on the same tenant/chatbot:

- **`get_chatbot_stats`** — returned tenant-wide aggregate stats only (1 total
  chatbot, 1 active, 0 inactive); confirmed there's no per-chatbot scoping on this
  tool, which is a real limitation worth noting for the extension spec.
- **`upload_media`** — uploaded a small test PNG to the tenant's media library
  (id `082d4d18-0f97-47e1-8d19-9baf0832ef82`). Media uploads land at the tenant
  level, not attached to a specific chatbot, until separately staged into a
  chatbot's style/config.

## Safety practices followed

- Every prompt named the tenant explicitly, even though the key was auto-pinned —
  practicing the habit for when working across multiple tenants.
- Used the minimum-scope key for all work except the one action (`create_tenant`)
  that genuinely required elevated scope, and switched back down immediately after.
- Every irreversible/confirmation-gated tool call (`create_tenant`,
  `create_chatbot`'s domain choice, `publish_chatbot_style`) was accepted
  individually rather than with "don't ask again," so each stayed reviewable.
- All work stayed inside a single, obviously-named training tenant/chatbot —
  nothing touched dev/qa/uat/live tenants or real client data.
