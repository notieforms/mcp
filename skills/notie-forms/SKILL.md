---
name: notie-forms
description: Build, edit, audit, and read responses from Notie (notie.pro) document-style forms, quizzes, surveys, and client intake worksheets over the remote Notie MCP server (https://notie.pro/mcp). Use whenever the user asks to create a form, client intake questionnaire, coaching check-in, worksheet, survey, or scored quiz in Notie, edit conditional logic or questions on an existing Notie page, or summarize/triage Notie form responses.
---

# Notie Forms & Remote MCP Skill (`https://notie.pro/mcp`)

Use this skill whenever working with **Notie (`https://notie.pro`)** forms, pages, templates, or form responses through the `notie` MCP server.

## 1. Connection & Authentication Rules (Critical)

- **Remote HTTP + OAuth 2.1 endpoint:** `https://notie.pro/mcp`
- **Never put `https://notie.pro/mcp` directly into `claude_desktop_config.json`:** Use the remote connector flow for an HTTP server.
  - **Claude Desktop / Claude Web:** Connect in **Settings › Connectors › + Add › Add custom connector** with `https://notie.pro/mcp`.
  - **Claude Code:** `claude mcp add --transport http notie https://notie.pro/mcp` then `/mcp` (or `claude mcp login notie`).
  - **Codex CLI:** `codex mcp add notie --url https://notie.pro/mcp` (and `codex mcp login notie` if needed).
  - **Cursor:** Add `{"mcpServers":{"notie":{"url":"https://notie.pro/mcp"}}}` to `mcp.json`, then click **Sign In** in **Customize › MCPs**.
  - **VS Code:** Command Palette → **MCP: Add Server** → **HTTP** → `https://notie.pro/mcp`.
  - **Legacy stdio-only hosts:** `npx -y mcp-remote https://notie.pro/mcp`.
- If `notie` MCP tools are not yet available in the current session, give the user the exact 2-line setup step for their client above instead of improvising fake REST API calls (Notie does not use static REST API keys).

## 2. Available MCP Tools by Scope

### Read pages, templates, links & analytics (`pages:read`)
- `get_organization` — Check the connected organization's plan (`free` vs `pro`) and permitted workspaces.
- `list_workspaces` — List workspaces this OAuth connection is allowed to access.
- `list_pages` — Search or list recent forms and pages (most recently modified first).
- `get_page` — Read page text, questions, options and quiz points. Private notes are excluded. The app sees conditions on questions and sections only. Check other blocks in Notie before drawing conclusions about visibility.
- `get_share_links` — Retrieve the public link (`notie.pro/p/<id>` or custom subdomain URL) and embed snippet for a published page.
- `get_analytics` — Read views, starts, and completions for a form.
- `list_templates` — Browse Notie's 15 ready-made templates before creating from scratch.

### Draft & edit forms (`pages:write`)
- `create_form` — Create a new draft form with formatted prose, headings, sections, questions, conditional show rules, and thank-you content.
- `create_from_template` — Clone a Notie template into a new draft in the target workspace.
- `edit_page` — Add, modify, or reorder questions, options, placeholder text, required flags, conditional rules, and quiz points on an existing page. Always saves as a draft without altering the live published version until published.
- `remove_page_content` — Separate destructive-annotated tool required whenever removing questions, options, or text blocks. Summarize exactly what will be removed so the user can confirm cleanly.
- `update_form_settings` — Turn quiz scoring on/off or update the submit button label.
- `rename_page` — Rename a page's title.

### Publish & unpublish (`pages:publish`)
- `publish_page` — Publish a draft or push draft edits live. On a new connection, publishing starts unchecked when the app requests both publishing and response access. Check the actual grant. If publishing is unavailable, give the user the Notie editor link to review and publish the draft.
- `unpublish_page` — Take a published page offline.

### Read & triage responses (`responses:read`)
- `list_responses` — List and filter form submissions by date range, search text, status, or quiz score.
- `get_response` — Read one response without marking it as seen. Locked answers and scores are withheld. File names and signature details can appear. The tool does not return uploaded files or signature images.

## 3. Best-Practice Form Design Workflow

1. **Write document-style forms, not sterile database tables:**
   - Open with a concise heading or 1–2 sentence intro setting expectations (for example, how long the form takes and what happens after submission).
   - Group multi-part intake forms into clear sections (`section` blocks) with plain-language transitions.
   - End with a specific post-submission thank-you section telling the respondent what happens next.
2. **Know what works on Free vs Pro:**
   - **Notie Free** includes unlimited forms and responses within fair use, uploads up to 10 MB per file with 1 GB of storage, conditional logic, quiz scoring, signatures, up to 3 Google Sheets connections and up to 5 webhooks per form. An upload can still be waiting for a malware check or have no result.
   - **Notie Pro** ($24/month or $228/year) allows 100 MB per file, 25 GB of storage, up to 10 Google Sheets connections and up to 20 webhooks per form. It removes the Notie badge, supports a `yourname.notie.pro` subdomain and allows up to 5 organization members including the owner, plus up to 15 client guests.
3. **Keep conditional rules acyclic and explicit:**
   - Any question or section can depend on an answer to another question above or below it, provided rules do not form a cycle.
   - Avoid making a conditionally hidden question block an unrelated downstream step unless the rule is clear.
4. **Draft-first review handoff:**
   - After `create_form`, `create_from_template`, or `edit_page`, always give the user the direct Notie review link so they can preview the draft in desktop/mobile and publish when ready.
   - Do **not** call `publish_page` unless the user explicitly asked to make the form live immediately.
5. **Preserve existing data when editing live forms:**
   - Prefer `edit_page` over `remove_page_content` when rewording or reordering an existing question so historical response columns stay aligned.
   - Note that Notie MCP cannot add images, alter visual theme/SEO settings, configure auto-close schedules, or wire email/webhook integrations — direct the user to the Notie UI for those finishing touches.
