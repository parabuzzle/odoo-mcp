# Odoo MCP

A Model Context Protocol server for Odoo cloud apps.

## Overview

Odoo provides lots of functionality through its various apps. The goal of this repository is provide an MCP that supports as many of these apps as possible for using with various LLMs.

_note: This MCP supports the Odoo SaaS product._

## Remote HTTP service (Docker)

For ChatGPT and other remote MCP clients, build the Docker image and expose
`/mcp` through your HTTPS reverse proxy. The optional HTTP service supports
configurable OIDC sign-in, dynamic OAuth registration (CIMD and DCR), explicit
user allowlists, encrypted OAuth persistence, and mounted secret files.
For unattended agents, configure [optional bearer tokens](docs/http-service.md#agent-bearer-tokens)
through `MCP_AGENT_TOKENS` alongside OAuth.
It serves one configured Odoo connection and exposes read tools by default;
operators explicitly enable individual write tools.

See [HTTP service deployment and configuration](docs/http-service.md). Ansible
automation, production configuration, and secrets belong in your separate
deployment repository. The stdio setup below remains supported.

Google Workspace OIDC is supported with signed-domain checks and exact user
allowlists. The [deployment handoff](docs/deployment-handoff.txt) covers Google,
Docker, HTTPS and ChatGPT setup for a separate private Ansible repository.
See [security guidance](SECURITY.md) and [third-party notices](THIRD_PARTY_NOTICES.txt)
before distributing or operating an image.

## Setup

You need some environment variables set in a `.env` file:

```shell
ODOO_URL=https://yourcompany.odoo.com
ODOO_DB=yourcompany
ODOO_USERNAME=you@yourcompany.com
ODOO_API_KEY=<your api key>
# ODOO_COMPANY_ID=1  # optional, required in multi-company setups
```

### Installation

Install dependencies:

```bash
pip install .
```

Or install the package in development mode:

```bash
pip install -e .
```

### Testing the Connection

Test your Odoo connection:

```bash
python test_connection.py
```

### Running the MCP Server

Run the server directly:

```bash
python -m odoo_mcp.server
```

Or if installed:

```bash
odoo-mcp
```

### Claude Desktop

Add to your Claude Desktop config (`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS):

```json
{
  "mcpServers": {
    "odoo": {
      "command": "python",
      "args": ["-m", "odoo_mcp.server"],
      "cwd": "/path/to/odoo-mcp"
    }
  }
}
```

### Claude Code

A `.mcp.json` file is included at the project root. When you open this project in Claude Code, it will automatically detect the MCP server configuration and prompt you to approve it.

Alternatively, you can manually add the server using:

```bash
claude mcp add odoo --scope project python -m odoo_mcp.server
```

### Cursor

Add to your Cursor MCP settings.

## Available Tools

### Projects

- **list_projects**: List all projects in Odoo with names, IDs, managers, customers, and task counts
- **get_project**: Get a specific project by ID with full details including name, description, manager, customer, and task count
- **create_project**: Create a new project with name and optional description
- **update_project**: Update an existing project - modify name or description
- **archive_project**: Archive a project (hidden from default views but can be restored later)
- **get_project_tasks**: Get all tasks/tickets for a specific project with comprehensive details including assignees, customer, stages, kanban state (Ready/Blocked/Done), priorities, tags, deadlines, date assigned, subtask count, and descriptions
- **search_tasks_by_tag**: Search for tasks by tag name across all projects. Returns all tasks with the specified tag with full details including customer, kanban state, date assigned, and subtask count
- **create_task**: Create a new task in a project with comprehensive field support including description, assignees (by name or email), customer/partner, stage, kanban state, priority, deadline, and parent task (for subtasks)
- **update_task**: Update an existing task - modify any field including name, description, assignees, customer/partner, stage, kanban state, priority, or deadline
- **delete_task**: Permanently delete a task and all its subtasks
- **archive_task**: Archive a task (hidden from default views but can be restored later)
- **send_task_message**: Send a message on a task for comments, discussions, or internal notes. **Supports full HTML formatting** including bold (`<strong>`), italic (`<em>`), lists (`<ul>`, `<li>`), links (`<a href="">`), and line breaks (`<br>`). Plain text with newlines will be automatically converted to HTML.
- **get_task_messages**: Get all messages from a task's message thread with authors, dates, and content

### Knowledge

- **list_articles**: List knowledge articles with optional filtering by parent ID for hierarchical navigation
- **get_article**: Get a specific article by ID with full content, metadata, and hierarchy information
- **create_article**: Create a new knowledge article with optional body content and parent article for organization
- **update_article**: Update an existing article - modify name, body content, or parent article
- **delete_article**: Permanently delete a knowledge article
- **archive_article**: Archive an article (hidden from default views but can be restored later)

### Helpdesk

- **list_helpdesk_teams**: List all helpdesk teams with names, IDs, ticket counts, and configuration details
- **list_tickets**: List helpdesk tickets with optional filtering by team ID. Returns comprehensive details including customer contact info (name, email, phone), tags, ticket type, kanban state (Ready/Blocked/Done), SLA deadline, priority, and assignment
- **get_ticket**: Get a specific ticket by ID with full details including customer contact information (name, email, phone), description, tags, ticket type, kanban state, SLA deadline, and assignment
- **get_ticket_messages**: Get all messages from a ticket's message thread with authors and content
- **create_ticket**: Create a new helpdesk ticket with comprehensive field support including subject, description, customer, priority, tags, ticket type, and kanban state
- **update_ticket**: Update an existing ticket - modify any field including subject, description, customer, stage, priority, assignment, tags, ticket type, or kanban state
- **close_ticket**: Close a ticket by moving it to the closed/done stage
- **send_ticket_message**: Send a message on a ticket for customer communication or internal notes. **Supports full HTML formatting** including bold (`<strong>`), italic (`<em>`), lists (`<ul>`, `<li>`), links (`<a href="">`), and line breaks (`<br>`). Plain text with newlines will be automatically converted to HTML.

### Contacts

- **list_contacts**: List contacts in Odoo with optional filtering by type (company or individual). Returns names, IDs, emails, phones, tags, and company information
- **get_contact**: Get a specific contact by ID with comprehensive details including address, email, phone, mobile, website, VAT/tax ID, title, job function, internal reference, tags, internal notes, and related company
- **search_contacts**: Search contacts by name, email, or company name. Returns matching contacts with basic information including tags
- **search_contacts_by_tag**: Search contacts by tag name. Returns all contacts that have the specified tag
- **create_contact**: Create a new contact with comprehensive support for all res.partner fields including email, phone, mobile, website, VAT/tax ID, title, job function, internal reference, address, state/province, country, parent company, tags, internal notes, and logo/image from URL. Supports both company and individual contacts
- **update_contact**: Update an existing contact - modify any field including name, email, phone, mobile, website, VAT/tax ID, title, job function, internal reference, address, state/province, country, tags, internal notes, or upload logo/image from URL
- **delete_contact**: Permanently delete a contact
- **archive_contact**: Archive a contact (hidden from default views but can be restored later)

### Mailing Lists

- **list_mailing_lists**: List all mailing lists with subscriber counts
- **get_mailing_list**: Get a specific mailing list by ID with full details, subscriber list, and opt-out status with timestamps
- **create_mailing_list**: Create a new mailing list
- **update_mailing_list**: Update mailing list name
- **delete_mailing_list**: Permanently delete a mailing list and all its subscriptions
- **subscribe_contact**: Subscribe a contact to a mailing list by email (creates mailing contact if needed)
- **unsubscribe_contact**: Unsubscribe a contact from a mailing list
- **get_contact_subscriptions**: Get all mailing lists a contact is subscribed to by email
- **opt_in_contact**: Opt a contact back into a mailing list (reverses opt-out)
- **opt_out_contact**: Opt a contact out of a mailing list (manual opt-out with timestamp)

### Users

- **list_users**: List Odoo users with names, IDs, logins, and email addresses. Useful for assigning tasks and tickets to team members

### Activities (Scheduled Follow-ups)

- **list_activities**: List activities/to-dos with optional filtering by user, state (overdue, today, planned, done), or activity type. Returns all scheduled activities with details
- **get_activity**: Get a specific activity by ID with full details including type, assignee, deadline, state, and linked record
- **create_activity**: Create a new activity/to-do with summary, description, deadline, and assignee. Can be linked to any Odoo record or created as standalone
- **update_activity**: Update an existing activity - modify summary, description, deadline, assignee, or activity type
- **mark_activity_done**: Mark an activity as done/completed with optional feedback note
- **delete_activity**: Permanently delete an activity
- **list_activity_types**: List all available activity types (To-do, Call, Email, Meeting, etc.) with their default settings

### To-Do App (Personal Tasks)

- **list_todos**: List personal to-dos from the To-Do app with optional filtering by stage (Today, This Week, Inbox, Later) or user. Returns tasks without a project assignment
- **get_todo**: Get a specific to-do by ID with full details including stage, priority, deadline, tags, and description
- **create_todo**: Create a new personal to-do with name, description, deadline, stage, priority, and tags. Defaults to "Today" stage
- **update_todo**: Update an existing to-do - modify name, description, deadline, stage (move between Today/This Week/etc.), or priority
- **mark_todo_done**: Mark a to-do as done by moving it to the "Done" stage. Quick way to complete personal tasks
- **delete_todo**: Permanently delete a to-do from the To-Do app
- **list_todo_stages**: List all available to-do stages (Inbox, Today, This Week, This Month, Later, Done, etc.) with their sequence and fold status

### Spreadsheets (Documents App)

Manage spreadsheets stored in the Odoo Documents app (`documents.document` with `handler='spreadsheet'`). Content is stored as an o-spreadsheet JSON payload.

- **list_spreadsheets**: List spreadsheets in the Documents app, with an optional name filter
- **get_spreadsheet**: Get a spreadsheet's metadata and a content summary (sheets, cell/figure counts); optionally return the raw o-spreadsheet JSON
- **create_spreadsheet**: Create a new spreadsheet (empty, or from supplied o-spreadsheet JSON) in a Documents folder/workspace
- **update_spreadsheet**: Update a spreadsheet's name and/or o-spreadsheet content
- **delete_spreadsheet**: Delete a spreadsheet

### Dashboards (Dashboards App)

Manage spreadsheet dashboards from the Odoo Dashboards app (`spreadsheet.dashboard` and `spreadsheet.dashboard.group`), including a dedicated builder for inventory dashboards.

- **list_dashboard_groups**: List dashboard groups (sections)
- **create_dashboard_group**: Create a new dashboard group (section)
- **list_dashboards**: List dashboards, optionally filtered by group
- **get_dashboard**: Get a dashboard's metadata and content summary; optionally return the raw o-spreadsheet JSON
- **create_dashboard**: Create a new dashboard from raw o-spreadsheet JSON (or empty)
- **update_dashboard**: Update a dashboard's name, group, and/or o-spreadsheet content
- **delete_dashboard**: Delete a dashboard
- **create_inventory_dashboard**: Build a custom inventory dashboard from stock data. Queries on-hand stock (`stock.quant`, internal locations), grouped by product/location/warehouse/category, written into a new dashboard, an existing dashboard (`dashboard_id`), or a Documents spreadsheet. Two modes:
  - `mode: "snapshot"` (default) — writes a data table plus chart as plain values (robust across Odoo versions); re-run the tool to refresh. Supports `measure` (quantity or value), product/location filters, chart type, and a top-N limit.
  - `mode: "live"` — writes a **self-refreshing pivot** (quantity + value measures, optional two-level grouping via `sub_group_by`, e.g. location → product) plus a live chart. Both re-query Odoo every time the dashboard is opened — no re-running needed. The payload's schema version is cloned from an existing dashboard on the instance for compatibility.

  Both modes accept `location_ids` to restrict to specific stock locations (e.g. beta/loaner buckets).

### Manufacturing (Read-Only)

Scoped read tools for products, bills of materials, stock levels, and locations — built so callers (e.g. a clear-to-build spreadsheet generator) can pull BoM structures and stock without a browser session. Read-only by design: no writes to product, BoM, stock, or location models, and no generic model passthrough. Results include a machine-readable JSON block.

- **list_products**: List products by internal-reference prefix (e.g. `IB`) or explicit IDs, optionally including archived ones. Returns code, name, template, active, type, `is_storable`, and a variant-aware `has_bom` flag
- **get_boms**: Get complete BoM structures for a product set with lines resolved to component identity (code, name, qty, UoM, active, storable) in one call. Variant-bound BoMs report their variant; archived components on active BoM lines are surfaced instead of silently vanishing
- **get_stock**: On-hand quantity and value aggregates for a product set, grouped by product or product+location, with location include/exclude scoping. Supports the current Odoo `formatted_read_group` API and legacy `read_group`. Negative quantities pass through; absence of a row means zero
- **list_locations**: List stock locations (ID, complete name, usage, active) so callers stop hardcoding location IDs. Names can repeat across active and archived records; use IDs and the active flag to distinguish them. An active location does not establish that it holds stock

### Accounting (Read-Only)

Scoped read tools for accounting visibility: invoices and bills (`account.move`), payments (`account.payment`), account balances and AR/AP aging aggregated from journal items (`account.move.line`), and reference data (`account.account`, `account.journal`, `account.tax`). Read-only by design: no writes to any accounting model and no generic model passthrough; record rules apply. Results include a machine-readable JSON block.

- **list_invoices**: List customer invoices, vendor bills, and credit notes with filters (kind, state, payment status, partner, date range). Document-currency amounts plus company-currency signed fields
- **get_invoice**: Get one invoice/bill/credit note with its line items (product, quantity, price, discount, taxes, subtotal, account)
- **list_payments**: List customer/vendor payments with filters (direction, partner, state, journal, date range)
- **get_account_balances**: Trial-balance style debit/credit/balance per account (or rolled up per account type) for a date range — doubles as a P&L summary via `account_types: ["income", "expense"]`
- **get_aged_balances**: Aged receivables or payables by partner with standard buckets (not due, 1-30, 31-60, 61-90, 90+ days)
- **list_journal_items**: Raw journal items (the line-level general ledger) filtered by account code/ID, move, journal, partner, date range, or reconciled flag. Reconciled lines share a `matching_number`, supporting move-by-move pairing on reconcilable accounts
- **list_accounts**: Chart of accounts with code, type, and deprecated/active flags
- **list_journals**: Accounting journals with code, type, currency, and default account
- **list_taxes**: Taxes with amount, computation type, and scope

## Supported Apps (Roadmap)

- [x] Projects - interact with projects. Read, create, update, delete, and archive tasks.
- [x] Knowledge - interact with knowledge base. Read, create, update, delete, and archive articles.
- [x] Helpdesk - interact with helpdesk. Read, create, update, close tickets. Send messages for customer communication.
- [x] Contacts - full CRUD operations on contacts. Read, create, update, delete, and archive contacts (companies and individuals).
- [x] Mailing Lists - manage email marketing lists. Create, update, delete lists. Subscribe/unsubscribe contacts. Query subscriptions.
- [x] Activities - manage scheduled follow-ups and activities. List, create, update, mark done, and delete activities. Link activities to any record.
- [x] To-Do App - manage personal to-do list. List, create, update, mark done, and delete to-dos. Organize by stages (Today, This Week, etc.).
- [x] Spreadsheets - manage spreadsheets in the Documents app. List, read, create, update, and delete spreadsheets (o-spreadsheet JSON).
- [x] Dashboards - manage spreadsheet dashboards. Full CRUD on dashboards and groups, plus a builder for custom inventory dashboards from live stock data.
- [x] Manufacturing (read-only) - list products, read complete BoM structures, aggregate on-hand stock, and list stock locations.
- [x] Accounting (read-only) - list invoices/bills/credit notes and payments, invoice line detail, account balances (trial balance / P&L), aged receivables/payables, raw journal items, chart of accounts, journals, and taxes.

... more to come (or you can open a PR and add what you need!)

## Development

The MCP server is built with:
- `mcp` - Model Context Protocol SDK
- `odoorpc` - Odoo XML-RPC/JSON-RPC client
- `python-dotenv` - Environment variable management
- `requests` - HTTP library for downloading images

### Architecture

The codebase follows a modular architecture with separate handler modules for each Odoo app:

```
odoo-mcp/
├── odoo_mcp/
│   ├── __init__.py
│   ├── server.py          # Main MCP server (tool registration and routing)
│   ├── base.py            # Base class with shared Odoo connection logic
│   ├── projects.py        # Projects and tasks operations (13 tools)
│   ├── knowledge.py       # Knowledge articles operations (6 tools)
│   ├── helpdesk.py        # Helpdesk tickets operations (8 tools)
│   ├── contacts.py        # Contacts/partners operations (8 tools)
│   ├── mailing.py         # Mailing lists operations (10 tools)
│   ├── users.py           # Users operations (1 tool)
│   ├── activities.py      # Activities/scheduled follow-ups (7 tools)
│   ├── todos.py           # To-Do app/personal tasks (7 tools)
│   ├── spreadsheets.py    # Documents spreadsheets (5 tools)
│   ├── dashboards.py      # Spreadsheet dashboards + inventory builder (8 tools)
│   ├── manufacturing.py   # Read-only products/BoMs/stock/locations (4 tools)
│   ├── accounting.py      # Read-only invoices/payments/balances/journal items/reference data (9 tools)
│   └── spreadsheet_utils.py  # o-spreadsheet JSON builder helpers
├── test_connection.py     # Test script for Odoo connectivity
├── test_payload_limit.py  # Regression test: 100KB+ payload round-trip
├── test_accounting.py     # Read-only smoke test for accounting tools
├── pyproject.toml        # Project dependencies
├── .env                  # Environment variables (gitignored)
└── README.md
```

**Design Pattern:**
- `OdooBase` - Base class providing Odoo connection management and cleanup
- Handler classes inherit from `OdooBase` and implement operations for each Odoo app
- `OdooMCPServer` - Main server class that initializes all handlers and routes tool calls
- Tools are defined as async methods in handler classes
- Each tool connects to Odoo via `odoorpc` and returns formatted results

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on contributing to this project.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
