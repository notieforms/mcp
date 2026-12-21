# Notie Remote MCP Server (`https://notie.pro/mcp`) + Agent Skill

Official setup recipes, structured intake workflows, tool & permission reference, and installable Companion Agent Skill for **[Notie](https://notie.pro)**'s remote Model Context Protocol (MCP) server.

- **Remote MCP Server URL:** `https://notie.pro/mcp` (Streamable HTTP + OAuth 2.1 PKCE)
- **Plans:** Included on **Free ($0 forever)** and **Pro ($24/mo, or $19/mo billed yearly)**
- **Live Documentation:** [https://notie.pro/integrations/mcp](https://notie.pro/integrations/mcp)
- **Machine-readable docs** · [Site index](https://notie.pro/llms.txt) · [MCP guide in Markdown](https://notie.pro/integrations/mcp.md)
- **Try the Editor (No Account Needed):** [https://notie.pro/try](https://notie.pro/try)

> **Important — Do NOT paste `https://notie.pro/mcp` directly into `claude_desktop_config.json`:**
> `https://notie.pro/mcp` is a **remote HTTP + OAuth 2.1** MCP server, not a local `stdio` command. Use [Claude’s custom connector flow](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) to add it.
> - **In Claude Desktop & Claude Web:** Open **Settings › Connectors › + Add › Add custom connector**, paste `https://notie.pro/mcp`, and complete browser sign-in.
> - **In legacy stdio-only MCP hosts:** Bridge via `npx -y mcp-remote https://notie.pro/mcp` (see [Other MCP apps](#7-other-mcp-apps--stdio-only-hosts) below).

---

## Install the Companion Agent Skill (Optional, Recommended)

Give Claude Code, Codex, Cursor, Antigravity, or Claude Projects instant knowledge of Notie's 17 MCP tools, draft-first safety workflow, conditional logic rules, and front-door structured intake patterns:

```bash
npx skills add notieforms/mcp
```

Or copy [`skills/notie-forms/SKILL.md`](./skills/notie-forms/SKILL.md) into your project's `.agents/skills/notie-forms/SKILL.md` (or `.claude/skills/notie-forms/SKILL.md`) or upload it to a Claude Project.

---

## Quick Connect (OAuth 2.1)

Sign in through your browser and choose the workspaces and permissions to share. You don’t need an API key. Open [Settings › MCP](https://notie.pro/settings/mcp) in Notie to review activity or disconnect an app you connected.

### 1. Claude (Web & Desktop)

1. In Claude, open **Settings › Connectors**.
2. For an individual account, choose **+ Add** and then **Add custom connector**.
3. Paste the server URL:
   ```text
   https://notie.pro/mcp
   ```
4. Follow the prompts to name the connector **Notie** and add it. Connect, sign in to Notie, choose workspaces and permissions, then allow access.

*(Note: Claude Free allows one custom connector. On Claude Team or Enterprise, an owner adds the connector once under **Organization settings › Connectors**, and each teammate connects their own Notie account.)*

### 2. ChatGPT

Availability depends on your ChatGPT plan and workspace settings. See [OpenAI’s guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

1. If your ChatGPT workspace offers **Customize › Plugins**, choose **Add**, then **Add custom MCP server**.
2. Name it **Notie**.
3. Paste `https://notie.pro/mcp` as the **Server URL**.
4. For **Authentication**, choose **OAuth**, tick **I understand and want to continue**, and choose **Create as a plugin**.
5. Sign in to Notie and allow access. Install the plugin, then select it in a chat.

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
| `pages:write` | | `remove_page_content` | Remove content inside a page. Notie marks this as destructive. Whether you see a confirmation prompt depends on the client and its settings. |
| `pages:write` | | `update_form_settings` | Toggle quiz scoring on/off or change the submit button text. |
| `pages:write` | | `rename_page` | Change a page's title. |
| `pages:publish` | **Publish and unpublish** | `publish_page` | Publish a draft or make its changes live. On a new connection, publishing starts unchecked if the app also requests response access. |
| `pages:publish` | | `unpublish_page` | Take a live page offline. |
| `responses:read` | **Read form responses** | `list_responses` | Filter responses by date, text, status, or quiz score. |
| `responses:read` | | `get_response` | Read an individual response without marking it as seen. Locked answers and scores are withheld. File names and signature details can appear, but uploaded files and signature images are excluded. |

### Built-in Safety & Privacy Guardrails

- **Draft-first edits:** `create_form`, `create_from_template`, and `edit_page` save drafts. Live respondents keep seeing the published version until you click **Update** in Notie (or explicitly grant `pages:publish` and ask the assistant to call `publish_page`).
- **No destructive page or response deletion:** There is **no MCP tool** to delete a whole form, page, or response, invite users, change billing, or read private notes (`privateNote` blocks are stripped before `get_page` returns).
- **Restoring drafts.** In [version history](https://notie.pro/help/writing-pages/version-history), review an available earlier version before confirming a restore. Restoring the title and content can undo later edits too. It leaves settings such as quiz mode and the submit button label unchanged. Click **Update** to apply the restored draft to an already published page.

---

## 2026 Free Form Builder Limits & MCP Benchmark

Last checked in **December 2026**. The table compares free plans and US dollar prices. A dash means the figure is omitted. Check the linked vendor guides for plan limits and permissions.

| Form Builder | Free Monthly Responses | Free Form Cap | Conditional Logic | E-Signatures on Free | File Uploads | First-Party Remote MCP Server | First Paid Tier (Monthly) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[Notie](https://notie.pro)** | **Unlimited** (fair use) | **Unlimited** | Free | **Free** (drawn or typed) | **Free** (10 MB/file, 1 GB; Pro 100 MB/file, 25 GB) | **Yes — `https://notie.pro/mcp` (OAuth 2.1, Free & Pro)** | **$24/mo** ($19/mo yearly) |
| **Google Forms** | [Up to 500,000 stored responses and 1 GB of form and response data per form](https://support.google.com/docs/answer/139706), excluding uploads | — | Basic section jumps | [Not listed as a question type](https://support.google.com/docs/answer/7322334) | Free (respondents sign in to Google) | [Forms is not listed in the Workspace MCP guide](https://developers.google.com/workspace/guides/configure-mcp-servers) | Workspace tiers |
| **[Tally](https://tally.so/pricing)** | Unlimited (fair use) | Unlimited | Free | Free | Free (10 MB/file) | Yes — `https://api.tally.so/mcp` | $29/mo ($290/yr) |
| **[Fillout](https://www.fillout.com/pricing)** | 1,000 / mo | Unlimited | Free | Paid (Starter+) | Free | [Zite MCP excludes creating and editing Fillout forms](https://www.zite.com/help/platform/workspaces/mcp-and-agents) | $19/mo ($15/mo yearly) |
| **[Jotform](https://www.jotform.com/pricing/)** | 100 / mo (500 stored; 10,000 views/mo) | 5 active forms | Free (within caps) | Free (within caps) | Free (100 MB total space) | Yes — `https://mcp.jotform.com` | $39/mo ($34/mo yearly) |
| **[Typeform](https://www.typeform.com/pricing)** | 10 / mo across account | Unlimited | Free (within 10/mo cap) | [Signature requires a qualifying paid plan](https://help.typeform.com/hc/en-us/articles/47582561560724-Signature-question) | Paid plans | Yes — `https://api.typeform.com/mcp` (OAuth) | $39/mo |
| **[Paperform](https://paperform.com/pricing/)** | 30 / mo | Unlimited | Free | Free (Signature field; 3 Papersign docs/mo) | Free (100 MB total storage) | Yes — `https://api.paperform.app/mcp` (OAuth, scoped) | $59/mo ($49/mo yearly) |
| **[ScoreApp](https://www.scoreapp.com/pricing/)** | 10 / mo | 1 live scorecard | [Logic jumps](https://support.scoreapp.com/article/150-logic-jumps-conditional-questions) (Free eligibility unclear) | [Not listed in the question guide](https://support.scoreapp.com/article/71-understanding-score-logic) | [Not listed in the question guide](https://support.scoreapp.com/article/71-understanding-score-logic) | [Read only or read and write](https://support.scoreapp.com/article/239-scoreapp-mcp) — `https://mcp.scoreapp.com` | $39/mo |

### Where other builders fit

- **File collection.** [Google Forms](https://support.google.com/docs/answer/7322334) saves uploads to Google Drive. [Typeform](https://help.typeform.com/hc/en-us/articles/47582561560724-Signature-question) lets people upload an image of a signature on qualifying paid plans.
- **Payments and bookings.** [Tally](https://tally.so/pricing) includes payment collection on Free. [Jotform Starter](https://www.jotform.com/pricing/) allows 10 payment submissions per month. [Fillout](https://www.fillout.com/pricing) includes scheduling forms on Free.
- **Documents and reports.** [Paperform](https://paperform.com/pricing/) includes three Papersign documents a month on Free, separately from its signature field. [ScoreApp Business](https://www.scoreapp.com/pricing/) offers dynamic PDF reports.

---

## Links & Support

- **Product & Live Editor:** [https://notie.pro](https://notie.pro) · [https://notie.pro/try](https://notie.pro/try)
- **MCP Integration Hub:** [https://notie.pro/integrations/mcp](https://notie.pro/integrations/mcp)
- **Help Center (MCP Guides):** [https://notie.pro/help/mcp](https://notie.pro/help/mcp)
- **Support (pre-signup & account questions):** [support@notie.pro](mailto:support@notie.pro)

## License

MIT — see [LICENSE](./LICENSE).
