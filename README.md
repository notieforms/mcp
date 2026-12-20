# Notie Remote MCP Server (`https://notie.pro/mcp`) + Agent Skill

Official setup recipes, structured intake workflows, tool & permission reference, and installable Companion Agent Skill for **[Notie](https://notie.pro)**'s remote Model Context Protocol (MCP) server.

- **Remote MCP Server URL:** `https://notie.pro/mcp` (Streamable HTTP + OAuth 2.1 PKCE)
- **Plans:** Included on **Free ($0 forever)** and **Pro ($24/mo, or $19/mo billed yearly)**
- **Live Documentation:** [https://notie.pro/integrations/mcp](https://notie.pro/integrations/mcp)
- **Machine-Readable Docs:** [https://notie.pro/llms.txt](https://notie.pro/llms.txt) (or send `Accept: text/markdown` to any public URL on `notie.pro`)
- **Try the Editor (No Account Needed):** [https://notie.pro/try](https://notie.pro/try)

> **Important — Do NOT paste `https://notie.pro/mcp` directly into `claude_desktop_config.json`:**
> `https://notie.pro/mcp` is a **remote HTTP + OAuth 2.1** MCP server, not a local `stdio` command. Claude's `claude_desktop_config.json` only launches local processes (`command` / `args`) and ignores bare remote `url` entries.
> - **In Claude Desktop & Claude Web:** Open **Settings › Connectors › Add custom connector**, paste `https://notie.pro/mcp`, and complete browser sign-in.
> - **In legacy stdio-only MCP hosts:** Bridge via `npx -y mcp-remote https://notie.pro/mcp` (see [Other MCP apps](#7-other-mcp-apps--stdio-only-hosts) below).

---

## Install the Companion Agent Skill (Optional, Recommended)

Give Claude Code, Codex, Cursor, Antigravity, or Claude Projects instant knowledge of Notie's 17 MCP tools, draft-first safety workflow, conditional logic rules, and front-door structured intake patterns:

```bash
npx skills add notieforms/mcp
```

Or copy [`skills/notie-forms/SKILL.md`](./skills/notie-forms/SKILL.md) into your project's `.agents/skills/notie-forms/SKILL.md` (or `.claude/skills/notie-forms/SKILL.md`) or upload it to a Claude Project.

---

## Quick Connect (OAuth 2.1 — Zero Local Secret Files)

Notie uses browser-based **OAuth 2.1** with dynamic client registration and workspace/permission scoping. You never paste static API keys into plaintext `.json` files on disk, and you can inspect edit history or revoke any connected app at **[notie.pro/settings/mcp](https://notie.pro/settings/mcp)**.

### 1. Claude (Web & Desktop)

1. In Claude, open **Settings › Connectors**.
2. Choose **Add custom connector** and name it **Notie**.
3. Paste the server URL:
   ```text
   https://notie.pro/mcp
   ```
4. Choose **Connect**, sign in to Notie, choose which workspaces and permissions Claude may use, and allow access.

*(Note: Claude Free allows one custom connector. On Claude Team or Enterprise, an owner adds the connector once under **Organization settings › Connectors**, and each teammate connects their own Notie account.)*

### 2. ChatGPT

1. In ChatGPT, open **Customize › Plugins** and choose **Add**, then **Add custom MCP server**.
2. Name it **Notie**.
3. Paste `https://notie.pro/mcp` as the **Server URL**.
4. For **Authentication**, choose **OAuth**, tick **I understand and want to continue**, and choose **Create as a plugin**.
5. Sign in to Notie and allow access.

### 3. Claude Code

```bash
claude mcp add --transport http notie https://notie.pro/mcp
```

Then in Claude Code, run `/mcp` and choose **notie** to sign in (or run `claude mcp login notie`).

### 4. OpenAI Codex CLI

```bash
codex mcp add notie --url https://notie.pro/mcp
```

It opens Notie in your browser to sign in and allow access. If the browser did not open automatically, run:

```bash
codex mcp login notie
```

### 5. Cursor

Open [notie.pro/integrations/mcp](https://notie.pro/integrations/mcp) and click **Add to Cursor**, or add Notie to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "notie": {
      "url": "https://notie.pro/mcp"
    }
  }
}
```

Then open **Customize › MCPs**, click **Sign In** next to `notie`, and allow access in Notie.

### 6. VS Code

1. Open the Command Palette and run **MCP: Add Server**.
2. Choose **HTTP** and paste `https://notie.pro/mcp`.
3. Name it **Notie** (choose **Global** if asked where to install it).
4. Sign in to Notie when VS Code prompts you and allow access.

### 7. Other MCP apps & stdio-only hosts

- **Remote-capable clients (Antigravity, Windsurf / Devin Desktop, Zed, Raycast):** Add a remote HTTP MCP server with `https://notie.pro/mcp` and complete browser sign-in.
- **Local stdio-only hosts:** Bridge over `mcp-remote`:
  ```bash
  npx -y mcp-remote https://notie.pro/mcp
  ```

---

## Front-Door Structured Client Intake for AI Workflows

AI agents break down when client requirements arrive scattered across Slack threads, voice notes, and unstructured emails. Use Notie as the **structured intake front door** before your coding or operations agent starts work:

1. **Draft the intake form from your spec:**
   > *"Create a client intake form for a web design studio with project goals, budget range, a follow-up question only if they need a rush timeline, a file upload for brand assets, and a signature. Then give me the link to review it."*
2. **Coaching & recurring check-ins:**
   > *"Build a 90-second weekly coaching check-in with a 1-to-5 energy scale, one win, one blocker and next week's priority, and give me the link to review it."*
3. **Clone & adapt a verified template:**
   > *"Make a copy of Notie's sample quiz, name it 'Workshop check', and list its questions so I can replace them with my own. Give me the link to review it."*
4. **Surgical draft edits on a live form:**
   > *"In my Client intake form, add a required question after the email asking how they found me, with the options Referral, Instagram and Search, and give me the link to review it."*
5. **Pull structured submissions directly into your agent's context:**
   > *"Show me the latest responses and the completion stats for my Client Onboarding form."*

---

## All 17 Tools & 4 OAuth Scopes

Every connection scopes access to **All workspaces** or **specific workspaces you pick**, across four granular OAuth permissions:

| Scope | Permission | Tools | What Each Tool Does |
| :--- | :--- | :--- | :--- |
| `pages:read` | **See pages, share links and analytics** | `get_organization` | Your plan and the workspaces the connection may use. |
| `pages:read` | | `list_workspaces` | Workspaces this connection can reach. |
| `pages:read` | | `list_pages` | Your forms and pages, last changed first, with title search. |
| `pages:read` | | `get_page` | A page's text and questions (**private notes are stripped**). |
| `pages:read` | | `get_share_links` | Public link (`notie.pro/p/<id>` or subdomain) and embed code of a published page. |
| `pages:read` | | `get_analytics` | Views, starts, and completions. |
| `pages:read` | | `list_templates` | Notie's 15 ready-made templates to start from. |
| `pages:write` | **Create and edit pages and forms** | `create_form` | Create a new draft form from structured blocks and questions. |
| `pages:write` | | `create_from_template` | Create a new draft from a Notie template. |
| `pages:write` | | `edit_page` | Add, change, and move questions, options, conditional rules, and quiz points (saved as a draft). |
| `pages:write` | | `remove_page_content` | Remove questions or content inside a page — annotated as destructive so your client asks first. |
| `pages:write` | | `update_form_settings` | Toggle quiz scoring on/off or change the submit button text. |
| `pages:write` | | `rename_page` | Change a page's title. |
| `pages:publish` | **Publish and unpublish** *(off by default when `responses:read` is also requested)* | `publish_page` | Publish a draft to its public link, or push draft changes live. |
| `pages:publish` | | `unpublish_page` | Take a live page offline. |
| `responses:read` | **Read form responses** | `list_responses` | Filter responses by date, text, status, or quiz score. |
| `responses:read` | | `get_response` | Read one response in full (does not mark unread responses as seen). |

### Built-in Safety & Privacy Guardrails

- **Draft-first edits:** `create_form`, `create_from_template`, and `edit_page` save drafts. Live respondents keep seeing the published version until you click **Update** in Notie (or explicitly grant `pages:publish` and ask the assistant to call `publish_page`).
- **No destructive page or response deletion:** There is **no MCP tool** to delete a whole form, page, or response, invite users, change billing, or read private notes (`privateNote` blocks are stripped before `get_page` returns).
- **One-click rollback:** Every assistant edit is attributed in Version History (for example, *"Dana via Claude"*) with a **Restore to before Claude's changes** checkpoint.

---

## 2026 Free Form Builder Limits & MCP Benchmark

Verified against official vendor pricing and documentation on **December 20, 2026**:

| Form Builder | Free Monthly Responses | Free Form Cap | Conditional Logic | E-Signatures on Free | File Uploads | First-Party Remote MCP Server | First Paid Tier (Monthly) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[Notie](https://notie.pro)** | **Unlimited** (fair use) | **Unlimited** | Free | **Free** (drawn or typed) | **Free** (10 MB/file, 1 GB; Pro 100 MB/file, 25 GB) | **Yes — `https://notie.pro/mcp` (OAuth 2.1, Free & Pro)** | **$24/mo** ($19/mo yearly) |
| **Google Forms** | Unlimited | Unlimited | Basic section jumps | Not built-in | Free (respondents sign in to Google) | No official MCP (third-party wrappers) | Workspace tiers |
| **Tally** | Unlimited (fair use) | Unlimited | Free | Free | Free (10 MB/file) | Yes — `https://api.tally.so/mcp` | $29/mo ($290/yr) |
| **Fillout** | 1,000 / mo | Unlimited | Free | Paid (Starter+) | Free | No official MCP | $19/mo ($15/mo yearly) |
| **Jotform** | 100 / mo (500 stored; 10,000 views/mo) | 5 active forms | Free (within caps) | Free (within caps) | Free (100 MB total space) | Yes — `https://mcp.jotform.com` | $39/mo ($34/mo yearly) |
| **Typeform** | 10 / mo across account | Unlimited | Free (within 10/mo cap) | Not built-in | Paid plans | Yes — `https://api.typeform.com/mcp` (OAuth) | $39/mo ($28/mo yearly) |
| **Paperform** | 30 / mo | Unlimited | Free | Free (Signature field; 3 Papersign docs/mo) | Free (100 MB total storage) | Yes — `https://api.paperform.app/mcp` (OAuth, scoped) | $59/mo ($49/mo yearly) |
| **ScoreApp** | 10 / mo | 1 live scorecard | Paid (Starter+) | Not built-in | Not built-in | Yes — `https://mcp.scoreapp.com` (OAuth, read & write) | $39/mo ($351/yr) |

For a deeper OAuth scope, workspace isolation, and delete-safety breakdown across official MCP form servers, see **[Best MCP Form Builders Compared (2026)](https://notie.pro/blog/best-mcp-form-builders)**.

---

## Links & Support

- **Product & Live Editor:** [https://notie.pro](https://notie.pro) · [https://notie.pro/try](https://notie.pro/try)
- **MCP Integration Hub:** [https://notie.pro/integrations/mcp](https://notie.pro/integrations/mcp)
- **Help Center (MCP Guides):** [https://notie.pro/help/mcp](https://notie.pro/help/mcp)
- **Support (pre-signup & account questions):** [support@notie.pro](mailto:support@notie.pro)

## License

MIT — see [LICENSE](./LICENSE).
