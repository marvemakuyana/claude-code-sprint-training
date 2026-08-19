# Opus MCP Extension Spec — 3 Proposed Tools

Drafted after hands-on use of `@finchatbot/opus-mcp` (tenant creation, chatbot
creation, staged styling publish) on a single test tenant. Each proposal below is
grounded in a concrete gap hit during that exercise, not a hypothetical.

---

## 1. `preview_chatbot_style`

**Gap it addresses:** the staging flow (`update_chatbot_style` →
`publish_chatbot_style`) is currently blind — a hex color or config value is staged
and there's no way to see it rendered before it goes live. Today's exercise picked
`#4F46E5` on faith; there was no way to check contrast, readability, or actual
widget appearance before publishing.

**Proposed behavior:** given a chatbot id (and implicitly the pinned tenant),
return a short-lived preview URL (or a rendered screenshot) reflecting the current
*staged draft* against the widget's real layout, without affecting the live config.

**Inputs:** `chatbotId`
**Scope required:** `chatbots:read` (read-only, no new scope needed)
**Confirmation-gated:** No — this is read-only and non-destructive.

---

## 2. `revert_chatbot_style`

**Gap it addresses:** `discard_chatbot_style` only discards an *unpublished draft*.
Once a style is published there is no rollback path — reverting a bad live change
means manually remembering and re-staging the previous values by hand. In a
multi-tenant setting where several people might publish styling changes, this is a
real operational risk.

**Proposed behavior:** roll the *live* published style back to its previous
published version (or a specified version id, if style history is versioned).

**Inputs:** `chatbotId`, optional `versionId` (defaults to "previous")
**Scope required:** `chatbots:write` (same scope as publish — this is just the
inverse operation)
**Confirmation-gated:** Yes — this is a live, tenant-visible change, same class as
`publish_chatbot_style`.

---

## 3. `get_chatbot_style_audit_log`

**Gap it addresses:** there's currently no way to see who staged, published, or
discarded a style change and when. For a multi-tenant SaaS product where multiple
admins/agents (including MCP-driven ones) can publish changes, this is a
visibility gap — especially relevant given today's exercise itself was an MCP
client publishing a live config change with no separate audit trail beyond
whatever request logging exists server-side.

**Proposed behavior:** return a chronological list of style-related actions for a
chatbot — stage/publish/discard/revert — each with actor (API key or user id),
timestamp, and a diff of the fields changed.

**Inputs:** `chatbotId`, optional `limit`/date range
**Scope required:** `chatbots:read`
**Confirmation-gated:** No — read-only.

---

## Why these three

All three follow the existing staged-draft design pattern rather than introducing
a new one, and none require new elevated scopes beyond the existing
`chatbots:read`/`chatbots:write` pair — they extend safety and visibility around
an action (styling publish) that's already in daily use, rather than adding new
surface area to secure.
