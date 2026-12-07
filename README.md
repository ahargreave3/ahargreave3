![agh3 Technology Partners — Selected Work](assets/selected-work.png)

# agh3 Technology Partners

**Fractional CTO for Midwest businesses deciding what AI should and should not do.**

I design, build and operate practical software and AI for small and mid-sized companies — especially manufacturers and distributors running on systems everyone has learned to work around. Everything below is in daily use: some of it runs a Midwest manufacturer, the rest runs my own business.

- **AI in production, not in slides.** Agents ship real code, reports and documents every day.
- **Private by default.** Sensitive data stays on local models, in your building.
- **A human signs off.** No AI change reaches production without an approval.

---

## 01 · The agh3 Agent Platform

*I run AI on my own business before I recommend it to anyone else.* Each piece is also a pattern I deploy for clients, with the guardrails already proven.

### ⭐ Software Factory — a ticket in, a reviewed pull request out
Label an issue "ready for agent" and walk away. A team of AI agents decides whether the request is clear enough to build, writes a testable spec, builds it, runs the real test suite, and sends the change through independent security, code-quality and data-safety reviews scaled to its risk. The output is a pull request with a live preview and a one-click deploy. Nothing merges until a person says so.

```
Issue → Intake & risk rating → Spec → Build → Test gate → Review lenses → Approval → Human merge & deploy
```

**Impact:** a small team gets a supervised developer that works the backlog overnight, with every change tested, reviewed and auditable — without hiring ahead of revenue. *In production, and deployed for a manufacturing client.*

### ⭐ Hermes + Claude — an AI team that runs the business and builds its software

| Hermes · operates | Claude · builds | Shared · one brain |
|---|---|---|
| A self-hosted agent team that is always on. It handles operations, scheduling, follow-ups and back-office work through Slack. | Claude Code and the Claude-powered Software Factory handle the engineering: specs, code, reviews and pull requests. | Both follow the same version-controlled rulebook and share one memory, so what one learns the other knows. Releases pass the same approval gate. |

A chief-of-staff agent routes work to specialist desks: systems admin, development, IT services, finance, marketing, product-venture ops, property ops and a personal assistant. Each desk has its own role, tools and Slack channel. Desks hand work to each other as cards on a shared board and run scheduled jobs such as the weekday morning brief and meeting analysis.

**Run like production infrastructure:**
- Starts on its own at boot, before anyone logs in. A boot beacon posts to Slack only after it confirms the agent is actually answering.
- An external watchdog checks every few minutes and restarts anything stuck.
- Slack health checks catch the case where the gateway says "healthy" but the connection is dead.
- Updates run in a maintenance window, followed by checks after each update.
- Secrets come from a self-hosted vault through a custom plugin and are never stored in config.
- It answers to one owner: only the owner's identity can command it.
- One version-controlled team file defines every desk, channel and permission, and a script verifies it.
- Every failure we have hit has a runbook.

**Impact:** a back office that works around the clock and a development team that delivers overnight, with each tool used for the work it does best. *In production, and also running on a client's on-site AI server.*

| System | What it does | Business impact |
|---|---|---|
| **AI Operating System** | One version-controlled rulebook and knowledge base that every AI tool (Claude, Codex, a Slack agent, desktop assistants) follows. | AI tools stop contradicting each other; know-how outlives any vendor or chat window. |
| **Release Gate** | The only path to production: a change ships only with evidence attached and a one-word human approval. Agents can propose, never approve. | Human-in-the-loop change control with a full audit trail. |
| **Finance Routing Gate** | Classifies every request by sensitivity before a model sees it. Financial and personal data can only reach approved local models; no audit record, no call. | Use AI on the books without sending them to a public cloud model. |
| **Meeting Intelligence & SaaS Exit** | Recordings, notes and email land in one store; a local model extracts decisions, actions and open questions. Knowledge moved off a SaaS workspace into owned, Git-backed notes. | Nothing said in a meeting gets lost, transcripts stay private, and a rising subscription is gone. |
| **Shared Agent Memory** | A self-hosted memory service shared by every agent on every machine; the repo stays the source of truth. | No re-explaining the business to each new AI session. |
| **Agent OS Dashboard** | Tasks, an approvals queue and notifications for all agent work; a scoped view becomes a client project board. | See what every agent is doing and what is waiting on a human. |
| **Private Cloud & Local AI** | Self-hosted Git, password vault, workflow automation, storage, firewall and a local model server. | Predictable cost, data ownership, no per-seat SaaS creep. |

---

## 02 · Case study: extending a decades-old ERP instead of replacing it

**Client:** US industrial manufacturer (fluid-power components, Midwest) · **Role:** Fractional CTO — strategy, architecture, build and operations

The client ran a legacy EVO~ERP that staff worked around every day. A full ERP replacement was planned, then shelved as too costly and disruptive. Instead: keep the ERP as the system of record, build fast read-only tools around it, add private AI on site, and deliver it all through the Software Factory.

| System | Status | What it does | Business impact |
|---|---|---|---|
| **ERP Insight Portal** | ✅ Production | Read-only web app with a live dashboard of bookings, open orders, late lines and shortages, plus the lookups and reports the ERP never offered — build-ability from stock, reorder, aging, sales growth — all exportable to Excel. | Answers in seconds instead of a stack of ERP screens, with zero risk to ERP data. |
| **Pricing Integrity Audit** | ✅ Production | Weekly automated report of customers whose shipping records carry different discounts or ship methods than their billing records. | Surfaced a large, invisible backlog of mispriced accounts and stops new ones. |
| **Catalog Rebuilt by Vision AI** | ✅ Production | The catalog's design files were lost; a local vision model read the surviving PDF back into a product database, cross-checked against the ERP. Staff edit in a web app; the print-ready book regenerates in minutes. | A document that could only be retyped is now living data for print, web and ERP. |
| **Product Photo Station** | ✅ Production | Shoot on a phone or DSLR, tag the part number, and get background-removed print, web and transparent images automatically. | Ends hand cropping, resizing and renaming in Photoshop. |
| **On-Site AI Server** | 🟢 Staff rollout | On-premises AI workstation with local models, a staff chat portal with company knowledge bases, and private web search. | Sanctioned AI for every employee; company data never leaves the building. |
| **Online Ordering with ERP Sync** | 🟡 Launching Q1 2027 | New storefront fed by the catalog database, price and stock synced from the ERP, card checkout and live shipping rates; orders formatted for paste into the ERP. | A current self-serve catalog and an end to re-keying web orders. |
| **Bank Reconciliation** | 🟡 In design | Upload the bank statement; deposits match to ERP cash receipts, exceptions are flagged, and the month is signed off. | Month-end close becomes exception review instead of tick-and-tie. |
| **Client Project Board** | ✅ Production | The owner sees every project and files new requests from a card, straight into the Software Factory. | Full transparency and a direct line from idea to delivery. |
| **Monitoring & Runbooks** | ✅ Production | Uptime and server monitoring with alerts, as-built docs and recovery runbooks, and a sandbox ERP copy for safe testing. | Problems seen before staff report them; IT no longer lives in one person's head. |

---

## 03 · Small-business operations apps

| System | What it does | Business impact |
|---|---|---|
| **Short-Term Rental Operations Tracker** | Reservations synced from the booking platform, turnover calendar, cleaner roster with payouts, guest lists and printable schedules. | One screen to run a rental property instead of spreadsheets and texts. |
| **Prospect Pipeline & Email-Security Check** | Researched prospects load into a self-hosted CRM, verified on write, with an email-security DNS check for each. | Targeted outreach that opens with something useful, on a CRM the business owns. |

---

## How I build

1. **Extend before you replace.** Get value from the systems you already own first.
2. **Read-only first.** New tools look before they touch; writes come later, behind tests.
3. **Private by default.** Sensitive data goes to local models or nowhere.
4. **A human approves.** AI proposes; people decide what ships.
5. **You own it.** Your code, your data, your servers — documented.

## Toolbox

`Python` · `FastAPI` · `Node.js` · `Next.js` · `Vue` · `Claude & Codex agents` · `MCP` · `Ollama` · `LiteLLM` · `Open WebUI` · `n8n` · `Docker` · `Proxmox` · `TrueNAS` · `Actian PSQL` · `SQLite` · `WooCommerce` · `Stripe` · `Forgejo CI`

---

**Have a system everyone works around?** Let's talk about what AI should — and should not — do in your business.
[Book a conversation](https://zoom.agh3.com) · [agh3.com](https://agh3.com) · [LinkedIn](https://www.linkedin.com/in/ahargreave)

<sub>Client work is shown anonymized. Most code is private to clients; walkthroughs available on request.<br>© 2026 agh3 IT Services LLC d/b/a agh3 Technology Partners</sub>
