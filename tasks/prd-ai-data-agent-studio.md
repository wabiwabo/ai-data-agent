# PRD: AI Data Agent Studio — MVP (Design + Development)

## Introduction

AI Data Agent Studio is a self-hosted web/desktop application that lets users ask data questions in natural language, run SQL-based analysis end-to-end, and receive fast, verifiable, and secure insights. The product is designed around three core principles:

1. **Context-first**: Correct answers depend on rich context — table metadata, human annotations, institutional knowledge, memory, and runtime inspection.
2. **Trust-by-design**: Every answer must be auditable — assumptions used, queries executed, data sources accessed, and how output compares to baselines.
3. **Agent-as-collaborator**: Iterative, not one-shot. The agent asks for clarification when needed, can be interrupted mid-analysis, remembers corrections, and chooses sensible defaults when instructions are incomplete.

**Deployment model**: Self-hosted / on-premise. Customers deploy on their own infrastructure.
**Data connectivity**: Pluggable connector architecture. MVP ships with 1–2 connectors as proof of concept.
**Codebase**: Greenfield — built from scratch.
**Microcopy**: Bilingual (Bahasa Indonesia primary, English optional labels for technical terms).
**Target platforms**: Web and desktop browsers; mobile is not a priority.
**Auth**: SSO (SAML 2.0 / OIDC). Data permissions follow pass-through model — users can only query what they're already authorized for in the underlying data platform.

This PRD covers **MVP scope only** and serves as the single source of truth for both the **design team** (Figma deliverables) and the **development team** (implementation specs). Post-MVP features are listed in Non-Goals.

### Design Inspiration

**Adopt from OpenAI's internal data agent:**
- Chat input with "Ask a data question" placeholder and "Use a workflow" affordance
- Long-running status ("Working for …") with cancel/interrupt
- "Save learning to memory" prompt after corrections, with global/personal scope
- Transparency: assumptions + execution steps + access to raw query results

**Diverge from OpenAI:**
- OpenAI's agent is internal-only. This is a generic enterprise product: multi-tenant workspaces, explicit RBAC/permissions UI, audit logs, pluggable multi-source connectors as first-class surfaces.

**Adopt from Dash (agno-agi/dash):**
- 6-layer context grounding approach
- Continuous learning loop (Knowledge curated vs Learnings discovered)
- Hybrid search for retrieval
- Orientation toward actionable insights, not just data rows

---

## Personas

| Persona | Context | Primary Goal | Key Blocker | UI Success Criteria |
|---|---|---|---|---|
| **Business user** (GTM/Finance/Product Ops) | Asks metrics, trends, launch impact without SQL | Fast answers + convincing explanations | Doesn't know the right table; fears misinterpretation | Natural language input, agent clarifies + picks defaults, output has summary + chart + "sources/assumptions" |
| **Data analyst / data scientist** | Builds analyses that must be correct and replicable | Validate queries, iterate fast, share results | SQL failure modes (bad joins, wrong filters, nulls) eat debugging time | SQL viewer, result preview, execution steps, trace/debug; can save "query patterns" |
| **Data engineer / platform** | Maintains connections, metadata, context quality | Keep context fresh; reduce drift; measure reliability | "Meaning lives in code" — pipeline changes not reflected in schema | Lineage/definition screens, indexing status, runtime introspection, controlled toolset |
| **Security admin / governance** | Controls access, audit, compliance | Ensure agent never exceeds permissions; audit who accessed what | Data leak concerns, lack of transparency | Clear role/permission UI, full audit log, informative "permission denied" errors, verifiable execution trail |
| **Manager / executive** | Needs monitoring and routine reports | Scheduled reports and anomaly notifications | No time to debug; needs "insight" not "data" | Workflow templates, scheduling (Phase next), 1-page summaries, alerts |

---

## Goals

- Enable non-technical business users to ask data questions in natural language and receive trustworthy, explainable insights without writing SQL
- Provide data analysts with full transparency into generated SQL, execution steps, assumptions, and raw results for verification
- Implement a pluggable data connector architecture that supports at least 1–2 warehouse/database types at launch
- Build a memory system (personal + global scope) so the agent learns from corrections and avoids repeating mistakes
- Enforce pass-through security: users can only query data they already have permission to access in the underlying data platform
- Deliver a self-hosted product that enterprises can deploy on their own infrastructure with SSO integration
- Produce a complete Figma design system (tokens, components, screens) ready for developer handoff

---

## Feature Priority Roadmap

| Area | Feature | Priority | Rationale |
|---|---|---|---|
| Ask & answer | Chat "Ask a data question" + streaming + history | **MVP** | Core interaction loop |
| Workflow | "Use a workflow" button + picker + starter templates | **MVP** (minimal) | Primary affordance alongside chat |
| Transparency | Verify panel: assumptions + steps + SQL + raw results | **MVP** | Trust guardrail — every answer auditable |
| Interrupt & status | "Working for …" timer, cancel, resume | **MVP** | Control for long-running queries |
| Context browsing | Data sources / Tables / Definitions browser | **MVP** | Solves "which table?" confusion |
| Knowledge & memory | "Save to memory" prompt + memory editor (global/personal) | **MVP** | Self-learning loop; scoped memory |
| Security & access | RBAC UI + pass-through enforcement + audit log (minimal) | **MVP** (minimal) | Enterprise requirement |
| Learnings → Knowledge | "Promote learning → knowledge" review/approve flow | Phase next | Dash-style curation |
| Document connectors | Docs/Wiki/Notion/Slack indexing + permissions | Phase next | Institutional knowledge |
| Evals dashboard | Golden SQL sets, regression tracking, eval scoring | Phase next | Systematic drift prevention |
| Scheduling | Cron workflows, output destinations, notifications | Phase next | Routine insights for executives |
| Monitoring & debug | Run history + trace + tool calls | Phase next | "Diagnose → fix → save learning" loop |
| Advanced RBAC | Permission diff view, conflict detection, advanced scopes | Phase next | Builds on MVP minimal RBAC |
| Retrieval optimization | Hybrid search, VectorChord + BM25 tuning | Later | Performance optimization |
| Storage schema | Custom SQL schema for memory store | Later | Flexible memory storage |

---

## User Stories

### US-001: Sign in via SSO
**Description:** As any user, I want to sign in using my organization's SSO provider so that I don't need a separate password and my identity is verified.

**Acceptance Criteria:**
- [ ] SSO redirect flow works with at least SAML 2.0 or OIDC
- [ ] Error states shown for: SSO failure, locked account, no workspace access
- [ ] "Switch organization" option available post-login
- [ ] Keyboard focus lands on primary CTA on load
- [ ] Error messages use text (not color alone)
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-002: Select workspace
**Description:** As a user belonging to multiple tenants, I want to select which workspace to enter so that I work in the correct data environment.

**Acceptance Criteria:**
- [ ] Workspace list is searchable
- [ ] "Request access" link shown for workspaces user cannot enter
- [ ] Empty state shown when user has no workspaces
- [ ] Pending request state shown when access is awaiting approval
- [ ] List navigable via arrow keys with high contrast
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-003: View home overview
**Description:** As a user, I want a home screen that helps me start asking questions quickly, see recent activity, and access my agents.

**Acceptance Criteria:**
- [ ] Quick ask bar prominently displayed with placeholder "Tanyakan pertanyaan data… / Ask a data question…"
- [ ] Recent runs section shows last 10 runs with status chips
- [ ] Pinned insights section shows user-pinned results
- [ ] Agents list with click-to-open-chat action
- [ ] Empty state for new users with onboarding guidance
- [ ] Proper landmark navigation (sidebar/main) and heading hierarchy
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-004: Browse agents library
**Description:** As a user, I want to browse available agents, filter by team, and create new ones so that I can find or build the right agent for my data domain.

**Acceptance Criteria:**
- [ ] Grid/list toggle view of agents
- [ ] Filter by team/domain
- [ ] "Create agent" button visible to users with create permission
- [ ] Archive action with confirmation dialog and undo option
- [ ] Permission denied state when user lacks access
- [ ] Empty state when no agents exist
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-005: Create agent via wizard
**Description:** As a data engineer or admin, I want to create a new agent step-by-step so that the agent is properly configured with the right data access, memory scope, and tools.

**Acceptance Criteria:**
- [ ] Stepper with steps: Identity → Data Access → Memory → Tools → Review
- [ ] Each step validates before allowing "Next"
- [ ] "Test permissions" button in Data Access step verifies connector + scopes
- [ ] Tools selection follows "Less is More" pattern: subset displayed with "Recommended" and "Advanced" grouping
- [ ] Instructions builder guides user to write goals/outcomes, not prescriptive steps (hint text: "Describe what the agent should achieve, not how")
- [ ] Save draft at any step
- [ ] Stepper has text labels + progress indicator accessible to screen readers
- [ ] Validation errors shown per-step with specific field-level messages
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-006: Connect a data source
**Description:** As a data engineer, I want to add a database/warehouse connection so that the agent can query real data.

**Acceptance Criteria:**
- [ ] Form for credentials with "reveal" toggle (masked by default)
- [ ] Schema discovery runs after successful connection test
- [ ] "Least privilege" suggestions shown for scope configuration
- [ ] Error states: invalid credentials, connection timeout, permission errors
- [ ] At least 1–2 connector types available (e.g., PostgreSQL + one cloud warehouse)
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-007: View data sources list
**Description:** As a data engineer, I want to see all connected data sources with their health status so that I can monitor and manage connections.

**Acceptance Criteria:**
- [ ] List of connectors showing: name, type, health status, last sync timestamp
- [ ] Status indicators use icon + text (not color alone): Connected, Disconnected, Degraded, Indexing
- [ ] Actions: add connection, test connection, disable connection
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-008: Ask a data question (core chat)
**Description:** As a business user, I want to type a natural language question and receive an insight with charts, numbers, and explanations so that I can make data-driven decisions without writing SQL.

**Acceptance Criteria:**
- [ ] Chat input with placeholder: "Tanyakan pertanyaan data… / Ask a data question…"
- [ ] "Gunakan workflow / Use a workflow" button near input
- [ ] Agent response streams in real-time (token-by-token rendering)
- [ ] Each response has consistent structure: (a) TL;DR, (b) Key numbers, (c) Chart/table, (d) "How I got this" section, (e) "Next questions" suggestions
- [ ] Follow-up questions preserve full conversation context
- [ ] Input has accessible label and hint text
- [ ] Focus returns to input after sending
- [ ] Keyboard shortcut for send (Enter) and newline (Shift+Enter)
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-009: Clarification and default handling
**Description:** As a user, I want the agent to ask for clarification when my question is ambiguous (e.g., missing date range) and suggest sensible defaults so that I get accurate results without excessive back-and-forth.

**Acceptance Criteria:**
- [ ] When date range is missing, agent suggests default (e.g., "Kamu belum menyebut rentang tanggal. Mau pakai 30 hari terakhir?") with options: 7 hari / 30 hari / Custom
- [ ] When table is ambiguous, agent lists candidate tables with descriptions and asks user to confirm
- [ ] Agent states assumptions explicitly before executing
- [ ] User can accept defaults with one click or override
- [ ] Typecheck/lint passes

### US-010: Interrupt and cancel a running analysis
**Description:** As a user, I want to stop a long-running analysis and keep my context so that I can refine my question or try a different approach without starting over.

**Acceptance Criteria:**
- [ ] Status indicator shows: "Sedang bekerja • [duration]" with live timer
- [ ] "Hentikan / Stop" button visible during execution
- [ ] Confirmation dialog: "Hentikan analisis sekarang? Saya akan menyimpan konteks agar kamu bisa lanjut."
- [ ] After cancellation, conversation context is preserved for follow-up
- [ ] Cancelled state clearly shown in chat thread
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-011: Verify answer via transparency panel
**Description:** As a data analyst, I want to inspect the SQL executed, data sources accessed, assumptions made, and raw query results so that I can verify the agent's answer is correct.

**Acceptance Criteria:**
- [ ] Right-side "Verify" panel in 3-column layout (sidebar | chat | verify)
- [ ] Panel shows: context sources used, metric definitions, assumptions list, executed queries with SQL
- [ ] Each SQL query has: syntax-highlighted viewer (monospace), copy button, "Open in warehouse" placeholder action
- [ ] Raw result preview (data table) for each query
- [ ] Panel is collapsible but defaults to visible on desktop (>= 1280px)
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-012: Select and run a workflow template
**Description:** As a manager or ops user, I want to start from a pre-built workflow template so that I can get standard analyses without formulating the question from scratch.

**Acceptance Criteria:**
- [ ] Workflow picker triggered by "Gunakan workflow / Use a workflow" button
- [ ] Search and category filtering (e.g., KPI, Launch, Experiment)
- [ ] Template preview before selection
- [ ] Selected template opens parameter form, then runs
- [ ] Empty state when no templates exist
- [ ] Template cards have alt text and logical tab order
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-013: Browse knowledge base (tables, definitions, glossary)
**Description:** As any user, I want to browse available data tables, their definitions, query patterns, and business glossary so that I understand what data is available and what terms mean.

**Acceptance Criteria:**
- [ ] Tabs: Tables, Query Patterns, Business Glossary
- [ ] Search across all tabs
- [ ] Each table entry shows: name, description, column list, lineage summary
- [ ] Business glossary entries show: term, definition, related tables
- [ ] Editor supports keyboard navigation with clear focus outlines
- [ ] Empty state per tab
- [ ] Read-only mode for users without edit permissions
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-014: Save and manage memory (learnings)
**Description:** As a user, I want the agent to save corrections and learnings to memory (personal or global scope) so that it doesn't repeat the same mistakes and improves over time.

**Acceptance Criteria:**
- [ ] After agent self-corrects or user provides correction, banner appears: "Agent ingin menyimpan 2 learning ke memori."
- [ ] Options: Simpan ke Personal / Simpan ke Global / Jangan simpan
- [ ] Memory management page lists all saved learnings with scope labels (Personal/Global)
- [ ] Edit and delete actions with destructive action confirmation
- [ ] Pending review state for global learnings awaiting approval
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-015: Handle permission denied gracefully
**Description:** As a user, I want clear feedback when I don't have access to a dataset, with actionable options, so that I'm not stuck and don't accidentally see unauthorized data.

**Acceptance Criteria:**
- [ ] Permission denied message: "Kamu tidak punya akses ke dataset ini. Saya bisa: (a) minta akses, atau (b) pakai dataset alternatif yang kamu punya akses."
- [ ] Agent suggests alternative datasets user does have access to
- [ ] "Request access" triggers workflow (or placeholder in MVP)
- [ ] Pass-through enforcement: agent never queries tables the user doesn't have permission for in the underlying data platform
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-016: Handle SQL errors with actionable feedback
**Description:** As a user, I want clear explanations when a query fails, with the option for the agent to auto-fix, so that I don't need to debug SQL myself.

**Acceptance Criteria:**
- [ ] Error message identifies root cause: "Query gagal dijalankan. Saya mendeteksi: [join menghasilkan 0 baris / tipe kolom tidak sesuai / filter terlalu ketat]. Mau saya coba perbaiki?"
- [ ] User can approve auto-fix or manually edit the query
- [ ] Failed query is visible in Verify panel with error details
- [ ] Typecheck/lint passes

### US-017: View run history and monitoring
**Description:** As a data analyst or engineer, I want to see a history of all runs with status, cost, and latency so that I can monitor usage and identify issues.

**Acceptance Criteria:**
- [ ] Runs table with columns: run ID, question/workflow, status chip, duration, timestamp
- [ ] Filters by: status, date range, agent
- [ ] Click to open run detail
- [ ] Rerun action available
- [ ] Export to CSV
- [ ] Empty and loading states
- [ ] Table headers sortable via keyboard with aria-sort
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-018: Inspect run detail and debug
**Description:** As a data analyst, I want to drill into a specific run to see the step-by-step execution timeline, tool calls, SQL, results, and errors so that I can diagnose what went wrong.

**Acceptance Criteria:**
- [ ] Timeline of execution steps: each step shows name, status, duration
- [ ] Expandable detail per step showing: tool call, input, output
- [ ] SQL viewer with syntax highlighting and copy button
- [ ] Result preview table per query
- [ ] Error panel with summary + expandable detail + copy button
- [ ] "Save learning" action from error context
- [ ] Rerun individual step action
- [ ] Permission denied errors shown with clear explanation
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-019: Manage roles and permissions (minimal)
**Description:** As an admin, I want to assign roles, manage member access, and define dataset scopes so that the right people access the right data.

**Acceptance Criteria:**
- [ ] Roles list with predefined roles (Admin, Editor, Viewer) and custom role option
- [ ] Member management: invite, assign role, remove
- [ ] Dataset scope assignment per role
- [ ] Permission change shows diff view before confirming
- [ ] Multi-step confirmation for destructive changes (revoke access)
- [ ] Pending approval state for access requests
- [ ] Permission conflict detection and warning
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-020: View audit logs (minimal)
**Description:** As a security admin, I want to view a log of who accessed what data and when so that I can ensure compliance and investigate incidents.

**Acceptance Criteria:**
- [ ] Log table with columns: timestamp, user, action, resource accessed, result (success/denied)
- [ ] Filter by: user, action type, date range, resource
- [ ] Export audit logs
- [ ] Timestamp shows local time with UTC toggle
- [ ] Detail view for each log entry
- [ ] Restricted access state for non-admin users
- [ ] Screen reader-friendly table
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-021: Configure settings and integrations
**Description:** As an admin, I want to configure global settings (notifications, API keys, integrations) so that the system works with our infrastructure.

**Acceptance Criteria:**
- [ ] Sections: Notifications, API Keys, External Integrations
- [ ] API key management: generate, rotate, revoke with confirmation
- [ ] Save and reset actions
- [ ] Error state for invalid configuration
- [ ] Sensitive fields have accessibility warnings
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

---

## Functional Requirements

### Authentication & Multi-tenancy
- FR-01: The system must support SSO authentication via SAML 2.0 and/or OIDC
- FR-02: The system must support multiple workspaces (tenants) with isolated data and configuration
- FR-03: Users may belong to multiple workspaces and must select one after login
- FR-04: Locked accounts must show an informative error, not a generic failure

### Agent Management
- FR-05: The system must provide a wizard to create agents with steps: Identity, Data Access, Memory scope, Tools, Review
- FR-06: Agent tool configuration must display tools in "Recommended" and "Advanced" groups (not a flat list) — follows "Less is More" principle
- FR-07: Agent instruction builder must guide users to describe goals/outcomes, not prescriptive step-by-step instructions (hint text: "Describe what the agent should achieve, not how") — follows "Guide the goal, not the path" principle
- FR-08: Agents can be duplicated and archived (archive requires confirmation with undo)

### Data Connectivity
- FR-09: The system must implement a pluggable connector architecture with a defined interface for adding new data source types
- FR-10: MVP must ship with at least 1–2 functional connectors (e.g., PostgreSQL + one cloud warehouse)
- FR-11: Each connector must support: credential input (masked), connection test, schema discovery, and health monitoring
- FR-12: Connection form must suggest least-privilege scopes

### Chat & Conversation
- FR-13: The chat interface must stream agent responses token-by-token
- FR-14: Each agent response must include: TL;DR, key numbers, chart/table (when applicable), "How I got this" section, and "Next questions" suggestions
- FR-15: Conversation context must persist across follow-up messages within a session (no context loss)
- FR-16: The input area must display a "Gunakan workflow / Use a workflow" affordance

### Clarification & Defaults
- FR-17: When a question is ambiguous (e.g., missing date range, ambiguous table), the agent must ask for clarification with default suggestions
- FR-18: Default suggestions must be selectable with one click (e.g., "7 hari / 30 hari / Custom")
- FR-19: The agent must explicitly state its assumptions before executing queries

### Interrupt & Long-running Jobs
- FR-20: The system must display a live timer during query execution ("Sedang bekerja • [duration]")
- FR-21: Users must be able to cancel a running analysis at any time via a "Hentikan / Stop" button
- FR-22: Cancellation must preserve conversation context so the user can refine and retry
- FR-23: A confirmation dialog must appear before stopping, informing the user that context will be preserved

### Transparency & Verification
- FR-24: A "Verify" panel must be accessible for every agent answer that involved query execution
- FR-25: The Verify panel must display: context sources used, metric definitions, assumptions, and list of executed SQL queries
- FR-26: Each SQL query in the panel must have: syntax-highlighted viewer, copy button, and placeholder "Open in warehouse" action
- FR-27: Raw query results must be previewable as a data table within the Verify panel

### Workflow Templates
- FR-28: Users must be able to browse, search, and filter workflow templates by category
- FR-29: Selecting a template must open a parameter form before execution
- FR-30: Template categories include at minimum: KPI, Launch Analysis, Experiment

### Knowledge Base
- FR-31: The system must provide a searchable knowledge base with tabs: Tables, Query Patterns, Business Glossary
- FR-32: Table entries must display: name, description, column list, and lineage summary
- FR-33: Business glossary entries must display: term, definition, and related tables
- FR-34: Editing knowledge requires appropriate permissions; unauthorized users see read-only mode

### Memory & Learning
- FR-35: After corrections or self-corrections, the agent must prompt to save learnings to memory
- FR-36: Memory must support two scopes: Personal (user-specific) and Global (workspace-wide)
- FR-37: Users must be able to view, edit, and delete saved memory entries
- FR-38: Global memory changes must go through an approval flow
- FR-39: The save prompt must clearly label the scope: "Simpan ke Personal / Global / Jangan simpan"

### Security & Access Control
- FR-40: The system must enforce pass-through permissions: the agent can only query tables/datasets the authenticated user has access to in the underlying data platform
- FR-41: When access is denied, the system must offer actionable alternatives: request access or use an alternative permitted dataset
- FR-42: The system must provide role-based access control with at least: Admin, Editor, Viewer roles
- FR-43: Permission changes must show a diff view and require multi-step confirmation
- FR-44: All data access events must be recorded in an audit log

### Audit & Compliance
- FR-45: Audit logs must record: timestamp, user, action type, resource accessed, and result (success/denied)
- FR-46: Audit logs must support filtering by user, action type, date range, and resource
- FR-47: Audit logs must be exportable (CSV minimum)
- FR-48: Timestamps must display in local time with a UTC toggle option

### Error Handling
- FR-49: SQL errors must identify root cause category (join producing 0 rows, column type mismatch, filter too restrictive) and offer auto-fix
- FR-50: All error messages must be actionable — tell the user what happened and what they can do about it
- FR-51: Permission denied errors must never reveal data the user doesn't have access to

### Run History & Debugging
- FR-52: The system must maintain a searchable run history with: run ID, question/workflow, status, duration, timestamp
- FR-53: Run detail must show a step-by-step execution timeline with expandable tool calls, SQL, and results
- FR-54: Users must be able to rerun a full run or an individual step
- FR-55: From the debugger, users must be able to save a learning directly to memory

### Responsive Layout
- FR-56: The application must be usable at breakpoints: 1440px, 1280px, 1024px, 768px
- FR-57: Tables and log views must remain usable at 1024px with controlled horizontal scrolling
- FR-58: The 3-column layout (sidebar | chat | verify) must gracefully collapse: verify panel collapses first (below 1280px), then sidebar (below 1024px)

---

## Non-Goals (Out of Scope for MVP)

- **Learnings promotion to Knowledge**: Dash-style "promote learning → curated knowledge" workflow (Phase next)
- **Document connectors**: Integration with Docs/Wiki/Notion/Slack for institutional knowledge indexing (Phase next)
- **Evals dashboard**: Golden SQL evaluation sets, regression tracking, and eval scoring (Phase next)
- **Scheduling**: Cron-based scheduled queries/workflows with output destinations and notifications (Phase next)
- **Advanced retrieval optimization**: Hybrid search tuning, VectorChord + BM25 configuration (Later)
- **Custom SQL schema for memory store**: Flexible schema configuration for memory storage (Later)
- **Mobile-responsive design**: Mobile is not a priority; web/desktop browser is the target
- **Real-time collaboration**: Multiple users editing or co-querying simultaneously
- **Custom chart builder**: Users building their own chart types; MVP uses system-generated charts
- **Public/external sharing**: Sharing insights outside the workspace without authentication
- **Agent-to-agent communication**: Agents delegating sub-tasks to other agents

---

## Screen Specifications

Each screen has: purpose, key elements, interactions, required states, and accessibility notes. Frames in Figma use format `Sxx - Screen Name`.

**MVP scope (first design sprint):** S01, S03, S05, S06, S08, S09, S11. These cover the core "ask → insight → verify → learn" loop. Remaining screens (S02, S04, S07, S10, S12–S16) are designed at wireframe level only in the first sprint.

### S01 — Sign in / SSO

| Aspect | Detail |
|---|---|
| **Purpose** | Authenticate user via organization SSO |
| **Key elements** | Logo, SSO button, help link |
| **Interactions** | Redirect SSO → workspace selector; error fallback; "switch org" |
| **Required states** | Default, loading, SSO error, locked account |
| **Accessibility** | Keyboard focus on primary CTA on load; error messages text-based (not color alone) |

### S02 — Workspace selector

| Aspect | Detail |
|---|---|
| **Purpose** | Select workspace/tenant after login |
| **Key elements** | Workspace list, search input, "request access" link |
| **Interactions** | Select → enter workspace; request access flow |
| **Required states** | Default, empty (no workspaces), pending request |
| **Accessibility** | List navigable via arrow keys; high contrast |

### S03 — Home overview

| Aspect | Detail |
|---|---|
| **Purpose** | Quick start: ask questions, see recent activity, access agents |
| **Key elements** | Quick ask bar, recent runs section, pinned insights, agents list |
| **Interactions** | Click agent → open chat; click run → detail; submit question → chat |
| **Required states** | Default, empty (new user with onboarding), loading |
| **Accessibility** | Landmark navigation (sidebar/main); heading hierarchy; quick ask bar has accessible label |

### S04 — Agents library

| Aspect | Detail |
|---|---|
| **Purpose** | Browse and manage agents |
| **Key elements** | Grid/list toggle, filter by team, "Create agent" button |
| **Interactions** | Create, duplicate, archive (with confirm + undo) |
| **Required states** | Default, empty, permission denied |
| **Accessibility** | Archive confirm has undo; grid items have descriptive labels |

### S05 — Create agent wizard

| Aspect | Detail |
|---|---|
| **Purpose** | Step-by-step agent creation |
| **Key elements** | Stepper: Identity → Data Access → Memory → Tools → Review |
| **Interactions** | Next/back, test permissions, save draft at any step |
| **Required states** | Validation errors per step, draft saved, creation success |
| **Accessibility** | Stepper has text labels + progress indicator for screen readers; field-level validation messages |

**Agent configuration design principles:**
- **Tools & Capabilities — "Less is More"**: Do not show tools as a flat, overwhelming list. Display subset with "Recommended" and "Advanced" grouping.
- **Instructions builder — "Guide the goal, not the path"**: UI must encourage users to write goals/outcomes, not prescriptive steps. Hint text: "Describe what the agent should achieve, not how."

### S06 — Agent workspace (Chat) — PRIMARY SCREEN

This is the product's centerpiece. Design with highest fidelity.

| Aspect | Detail |
|---|---|
| **Purpose** | Core interaction: ask question → get insight → verify |
| **Layout** | 3-column: Left sidebar (Agents/Workflows/Runs nav) · Main chat thread · Right "Verify" panel |
| **Key elements** | Chat thread, input bar ("Tanyakan pertanyaan data…"), "Gunakan workflow" button, Verify panel |
| **Interactions** | Streaming answer, interrupt/cancel, follow-up, pin/share, expand Verify panel |
| **Required states** | Typing/streaming, long-running (timer + stop), cancelled, error (tool/SQL/permission), empty conversation |
| **Accessibility** | Input has label + hint; focus returns to input after send; Enter = send, Shift+Enter = newline |

**Agent response structure** (every answer follows this format):
1. **TL;DR** — One-sentence summary
2. **Key numbers** — Highlighted metrics
3. **Chart/table** — Visual data representation
4. **"How I got this"** — Assumptions + queries + sources (links to Verify panel)
5. **"Next questions"** — Suggested follow-ups (clickable)

**Long-running state:**
- Timer: "Sedang bekerja • 1m 22d" with animated indicator
- CTA: "Hentikan" button
- Stop confirmation dialog: "Hentikan analisis sekarang? Saya akan menyimpan konteks agar kamu bisa lanjut."

**Clarification pattern:**
- When date range missing: "Kamu belum menyebut rentang tanggal. Mau pakai 30 hari terakhir?" with options: 7 hari / 30 hari / Custom
- When table ambiguous: List candidate tables with descriptions, ask user to confirm
- Agent states assumptions explicitly before executing

**Verify panel detail:**
- Context sources used (tables, docs, memory entries)
- Metric definitions referenced
- Assumptions list
- Executed SQL queries (each with syntax-highlighted viewer, copy, "Open in warehouse")
- Raw result preview (data table) per query
- Collapsible, defaults visible >= 1280px

### S07 — Workflow picker

| Aspect | Detail |
|---|---|
| **Purpose** | Select a pre-built workflow template |
| **Key elements** | Search, category filter (KPI/Launch/Experiment), template cards with preview |
| **Interactions** | Select template → parameter form → run |
| **Required states** | Default, empty (no templates), loading |
| **Accessibility** | Template cards have alt text and logical tab order |

### S08 — Data sources list

| Aspect | Detail |
|---|---|
| **Purpose** | View/manage data connections and health |
| **Key elements** | List of connectors (DB/Warehouse), status health indicators, last sync timestamp |
| **Interactions** | Add connection, test, disable |
| **Required states** | Connected, disconnected, degraded, indexing, empty |
| **Accessibility** | Status uses icon + text (not color alone) |

### S09 — Add/edit data source wizard

| Aspect | Detail |
|---|---|
| **Purpose** | Onboard a new data connection |
| **Key elements** | Credential form, scopes config, schema discovery panel, sample query test |
| **Interactions** | Validate → test connection → discover schema; "least privilege" suggestions |
| **Required states** | Default, invalid credentials, timeout, permission error, discovery complete |
| **Accessibility** | Secrets masked by default with "reveal" toggle + warning |

### S10 — Knowledge base

| Aspect | Detail |
|---|---|
| **Purpose** | Browse and manage tables, query patterns, business glossary |
| **Key elements** | Tabs: Tables, Query Patterns, Business Glossary |
| **Interactions** | Search across tabs, edit (with permissions), versioning |
| **Required states** | Default, empty per tab, read-only (no edit permission), conflict |
| **Accessibility** | Editor supports keyboard navigation; clear focus outlines |

### S11 — Learnings & memory

| Aspect | Detail |
|---|---|
| **Purpose** | Review and manage learnings/memory (personal + global) |
| **Key elements** | Learnings list, scope labels, approve/reject controls, memory editor |
| **Interactions** | Save to global/personal, edit, delete, (Phase next: promote to knowledge) |
| **Required states** | Pending review, saved, rejected, empty |
| **Accessibility** | Destructive actions have clear confirmation; scope labels ("Global"/"Personal") always visible |

### S12 — Runs & monitoring

| Aspect | Detail |
|---|---|
| **Purpose** | Monitor run history and performance |
| **Key elements** | Runs table with filters, status chips, cost/latency columns |
| **Interactions** | Open run detail, rerun, export |
| **Required states** | Default, empty, loading, partial data |
| **Accessibility** | Table headers sortable via keyboard; aria-sort |

### S13 — Run detail & debugger

| Aspect | Detail |
|---|---|
| **Purpose** | Debug a specific run step-by-step |
| **Key elements** | Execution timeline, tool calls, SQL viewer, result preview, error panel |
| **Interactions** | Jump to step, rerun step, save learning from error context |
| **Required states** | SQL error, tool error, permission denied, success |
| **Accessibility** | Error panel has summary + expandable detail; copy button |

### S14 — Audit logs

| Aspect | Detail |
|---|---|
| **Purpose** | Compliance and forensics |
| **Key elements** | Log table: who/what/when, resource accessed |
| **Interactions** | Filter, export, view detail |
| **Required states** | Default, empty, restricted access (non-admin) |
| **Accessibility** | Timestamps local + UTC toggle; screen reader-friendly table |

### S15 — Permissions & roles

| Aspect | Detail |
|---|---|
| **Purpose** | Admin access control |
| **Key elements** | Roles list, member management, dataset scopes, approval queue |
| **Interactions** | Grant/revoke, request approval, diff view for changes |
| **Required states** | Default, permission conflict, pending approval |
| **Accessibility** | "Diff" component for permission changes; multi-step confirmation for destructive actions |

### S16 — Settings & integrations

| Aspect | Detail |
|---|---|
| **Purpose** | Global configuration |
| **Key elements** | Notifications, API keys, external integrations |
| **Interactions** | Save, reset, rotate key |
| **Required states** | Default, invalid config, save error |
| **Accessibility** | Accessibility warnings on sensitive fields |

---

## Design System & Component Library

### Design Tokens

Use **Figma Variables** for all tokens. Support light + dark theme. Dark theme is default. Token naming follows `category.property.variant` pattern.

| Category | Token | Scale / Example | Usage Rule |
|---|---|---|---|
| Color – Background | `color.bg.canvas` / `color.bg.surface` / `color.bg.elevated` | 3 elevation levels | Differentiate chat area, verify panel, and modals without heavy borders |
| Color – Text | `color.text.primary` / `secondary` / `tertiary` / `inverse` | 4 levels | WCAG AA contrast for body text and metric numbers |
| Color – Border | `color.border.subtle` / `default` / `strong` | 3 levels | Tables/forms use subtle; focus states use strong |
| Color – Semantic | `color.success` / `warn` / `error` / `info` (+ `*.bg` and `*.text`) | 4 statuses | Never use color as the sole status indicator |
| Typography | `type.display` `type.h1/h2/h3` `type.body` `type.mono` | 12–32px scale | SQL viewer and logs must use `type.mono` |
| Spacing | `space.0/1/2/3/4/6/8/12/16` | 4px grid | Consistent padding for cards, table cells, chat bubbles |
| Radius | `radius.sm` / `md` / `lg` | 6/10/14px | Chat bubbles and input bar use larger radius |
| Iconography | `icon.size.sm` / `md` / `lg` | 16/20/24px | Icons must have tooltip labels and ARIA text |
| Shadow | `shadow.sm` / `md` / `lg` | 3 levels | Used for modals, popovers, floating panels |

### Base Component Library

Build as **Component Sets** with variants and states (`state=default|hover|pressed|disabled|loading|error`):

`Button`, `IconButton`, `Input`, `Textarea`, `Select`, `Multi-select`, `Date range picker`, `Toggle`, `Checkbox`, `Radio`, `Tabs`, `Badge/Status chip`, `Toast`, `Modal`, `Drawer`, `Tooltip`, `Popover`, `Breadcrumb`, `Card`, `Empty state`, `Skeleton loader`

### Data-Agent-Specific Components

| Component | Variants / Detail |
|---|---|
| **Chat message** | Variants: `User`, `Agent`, `System`, `Error`, `Streaming`. Agent messages follow the 5-part response structure. |
| **Run step** | Shows step name, status badge, duration, expandable detail (tool call, input, output). Supports the diagnose/fix/save-learning loop. |
| **SQL Viewer** | Monospace, syntax highlighting (grayscale + semantic), copy button, "Open in warehouse" action placeholder. |
| **Data table** | Sorting, filtering, column resize, sticky header, pagination/virtualization, cell types (number, currency, percent, datetime). |
| **Log line** | Timestamp, severity, source (tool/model), message. Supports filtering. |
| **Chart primitives** | Line (trend), bar (comparison), area (accumulation), small multiples (KPI). States: "no data", "insufficient permission". |

---

## User Flows

### Flow 1: Core MVP — Ask → Insight → Verify → Learn

```
Home (S03)
  → Create Agent Wizard (S05)
    → Connect Data Source (S09)
      → Test Connection + Discover Schema
      → Configure Memory Scope
  → Agent Ready: Open Chat (S06)
    → Ask Question
      → Needs clarification? → Agent asks + suggests default → Ask again
      → No clarification needed → Run: Plan → SQL → Execute → Interpret
        → User interrupts? → Stop Run + Keep Context
        → Complete → Answer + Verify Panel (SQL/results/assumptions)
          → Save Learning? → Save to Personal/Global
          → Done
```

### Flow 2: Permission Pass-through

```
User asks question
  → UI checks access to needed tables/docs via Permission Layer
  → Allowed → Agent gets allowed context only → Execute SQL → Results
  → Denied → Show: "Kamu tidak punya akses. (a) Minta akses, (b) pakai alternatif"
  → All paths → Audit log entry created
```

### Flow 3: Scheduling (Phase next)

```
Schedules → Create Schedule
  → Pick Agent + Workflow/Question
  → Set Frequency + Destination
  → Run Preview/Test → Activate
  → Runs & Monitoring
    → Failure/Anomaly? → Run Detail + Debugger → Save Learning + Rerun
    → Success → Publish Insight + Notify Stakeholders → Audit Log Entry
```

### MVP Prototype Route (clickable in Figma)

```
S03 Home → S05 Create Agent Wizard → S09 Add Data Source → S06 Agent Chat
  → Overlay: Verify Panel Expanded → Modal: Save to Memory → S13 Run Detail
```

---

## Microcopy Reference

| Situation | Microcopy (ID) | Microcopy (EN optional) |
|---|---|---|
| Input placeholder | "Tanyakan pertanyaan data…" | "Ask a data question…" |
| Workflow CTA | "Gunakan workflow" | "Use a workflow" |
| Date clarification | "Kamu belum menyebut rentang tanggal. Mau pakai 30 hari terakhir?" (Pilihan: 7 hari / 30 hari / Custom) | "No date range provided. Use last 30 days?" |
| Running status | "Sedang bekerja • 1m 22d" + tombol "Hentikan" | "Working • 1m 22s" + "Stop" |
| Stop confirmation | "Hentikan analisis sekarang? Saya akan menyimpan konteks agar kamu bisa lanjut." | "Stop now? I'll keep context so you can resume." |
| Permission denied | "Kamu tidak punya akses ke dataset ini. Saya bisa: (a) minta akses, atau (b) pakai dataset alternatif yang kamu punya akses." | "You don't have access. Request access or use an alternative." |
| SQL error | "Query gagal dijalankan. Saya mendeteksi: [root cause]. Mau saya coba perbaiki?" | "Query failed. [root cause]. Want me to fix it?" |
| Save memory | Banner: "Agent ingin menyimpan 2 learning ke memori." (Pilihan: Simpan ke Personal / Global / Jangan simpan) | "Agent wants to save 2 learnings to memory." |
| Promote to knowledge | "Promosikan learning ini menjadi 'Knowledge' agar dipakai sebagai pola valid?" | "Promote this learning to curated knowledge?" (Phase next) |
| Evals regression | "Skor eval turun sejak versi terakhir. Lihat contoh gagal dan SQL golden" | "Eval score regressed. View failing cases & golden SQL." (Phase next) |

---

## Technical Considerations

### Architecture
- Greenfield self-hosted application
- Pluggable connector interface for data sources (MVP: 1–2 connectors)
- Streaming support for real-time response rendering (SSE or WebSocket)
- Pass-through security model: agent inherits the authenticated user's data platform permissions

### API Integration Points
- `POST /runs` — Execute a question or workflow (supports streaming)
- `GET /runs/:id` — Get run status, steps, output, errors
- `GET /audit` — Query audit logs
- `GET /memory` / `POST /memory` — List and manage memory entries (personal/global scope)
- `GET /knowledge` / `POST /knowledge/promote` — Knowledge base and learning promotion (Phase next, but API designed now)
- `GET /evals` / `POST /evals` — Evaluation integration (Phase next)

### Export Specs
- Icons: SVG with consistent padding and grid alignment
- Raster/illustrations: PNG @2x
- All icons include tooltip labels and ARIA text

### Performance
- Chat responses must begin streaming within 2 seconds of submission
- Run history table must handle 10,000+ rows with pagination/virtualization
- Data tables in Verify panel must handle up to 1,000 rows with smooth scrolling

---

## Design Considerations

### Layout Architecture
- **3-column layout** for the core chat workspace (S06): Left sidebar (agents/workflows/runs nav) | Main chat thread | Right "Verify" panel
- Verify panel defaults to visible at >= 1280px, collapsible via toggle
- Sidebar collapses to icon-only at 1024px

### Microcopy Principles
- Bilingual: Bahasa Indonesia primary, English in parentheses for technical labels
- Agent asks clarification when ambiguous, states assumptions explicitly
- Error messages are always actionable (what happened + what to do)
- Status indicators use icon + text, never color alone

### Accessibility
- WCAG AA compliance for color contrast
- All interactive elements keyboard-navigable
- Focus states visible on all components
- Screen reader support: proper landmarks, heading hierarchy, aria-sort on tables, aria-labels on icons
- Error messages text-based (not color-dependent)
- Destructive actions require confirmation with clear labeling

### Figma File Structure

| Page | Content |
|---|---|
| `Cover` | Purpose, prototype link, owners |
| `Research` | Design principles (context-first, trust-by-design, agent-as-collaborator), OpenAI + Dash inspiration notes, persona summaries, assumptions |
| `Flows` | User journey diagrams, IA sitemap, prototype flow connections |
| `Wireframes` | Low-fi for all screens S01–S16 (prioritize S06) with key states |
| `UI` | High-fi screens with `Sxx` frame naming |
| `Components` | Token tables, component sets + variants + usage documentation |
| `Prototype` | Clickable happy path + 1 error/debug path |
| `Handoff` | Naming conventions, export settings, API integration notes, content spec, final checklist |

### Naming Conventions
- Frames: `Sxx - <Screen>`
- Sections within screens: `Section/<name>`
- Components: `Component/<Category>/<Name>`
- States as variants: `state=default|hover|pressed|disabled|loading|error`

### Breakpoints
1440px (desktop), 1280px, 1024px, 768px

---

## Design Deliverables & Timeline

For a team of 2 designers working in parallel:

| Deliverable | Content | Est. Time | Figma Output |
|---|---|---:|---|
| Research synthesis | Principles & risks (context, trust, security, eval) | 4–6 hrs | Page `Research` with notes & citations |
| Persona & JTBD | 5 personas + goals + success criteria | 2–3 hrs | Section persona + table |
| IA + flows | Sitemap + flows (from mermaid diagrams) | 4–6 hrs | Page `Flows` + screen connections |
| Wireframes | Low-fi for all S01–S16 (S06 priority) | 10–14 hrs | Page `Wireframes` with key states |
| Design tokens | Light/dark variables + type/space/radius | 4–6 hrs | Page `Components` with Tokens table |
| Component library | Button/form/table/log/chat/SQL viewer | 12–18 hrs | Component sets + variants + usage notes |
| High-fidelity screens | High-fi for MVP screens + 3 error flows | 12–18 hrs | Page `UI` with `Sxx` frames |
| Prototype | Clickable happy path + 1 debug path | 4–6 hrs | Page `Prototype` + flow starting point |
| Handoff package | Naming, export settings, API notes | 3–5 hrs | Page `Handoff` + checklist |

### Handoff Checklist (include in Figma `Handoff` page)

- [ ] All required states present: loading, empty, error, permission denied, long-running, cancelled
- [ ] All components use Figma Variables (no hardcoded colors)
- [ ] Accessibility verified: focus states, keyboard navigation, error messages not color-dependent
- [ ] Verify panel always available for answers that execute queries (trust-by-design)
- [ ] Memory save affordance present with clear personal/global scope labels
- [ ] API integration sticky notes placed on relevant screens
- [ ] Responsive behavior documented for all breakpoints (1440/1280/1024/768)
- [ ] Icon exports: SVG, consistent padding, grid-aligned
- [ ] Microcopy bilingual: Bahasa Indonesia primary + English labels

---

## Success Metrics

- **Time to first insight**: Non-technical users can go from question to verified insight in under 3 minutes
- **Trust verification rate**: >70% of analyst users open the Verify panel at least once per session
- **Clarification success rate**: >80% of clarification prompts result in a more precise follow-up (not user abandonment)
- **Memory utilization**: >50% of correction prompts result in a saved learning within the first month
- **Permission enforcement**: 0 incidents of unauthorized data access (pass-through enforcement verified via audit logs)
- **Self-hosted deployment**: Admin can deploy and configure a working instance within 4 hours using documentation
- **Error recovery rate**: >60% of SQL errors are auto-fixed by the agent on first retry
- **Design handoff quality**: <10% of dev questions require designer clarification (measured by Figma comment threads)

---

## Open Questions

1. **Connector priority**: Which specific 1–2 connectors should ship with MVP? PostgreSQL is assumed; should the second be BigQuery, Snowflake, or Redshift?
2. **SSO provider scope**: Should MVP support both SAML 2.0 and OIDC, or just one? Which is more common in target customer base?
3. **Memory approval flow**: Who approves global memory entries? Workspace admins only, or any user with "Editor" role?
4. **Workflow templates**: Should MVP ship with pre-built templates, or only the template framework for admins to create their own?
5. **Chart rendering**: Should charts be rendered server-side (for consistency) or client-side (for interactivity)? What charting library?
6. **Verify panel default state**: Should the Verify panel default to open (favoring analysts) or collapsed (favoring business users)?
7. **Pass-through implementation**: How exactly does the agent inherit user permissions? Does it use the user's credentials/token to query the warehouse, or does it use a service account with row-level security?
8. **Run cost tracking**: Should MVP display estimated cost per run (tokens + compute), or is this a Phase next feature?
9. **Internationalization framework**: Given bilingual microcopy, should we implement a full i18n framework from the start, or handle it with simple key-value lookups?
10. **Offline / air-gapped deployments**: Since self-hosted, do we need to support deployments without internet access (affecting LLM model hosting)?
11. **Design team split**: How should the 2 designers divide work? Suggested: Designer A owns S06 (Chat) + component library; Designer B owns all other screens + tokens.
