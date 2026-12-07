![agh3 Technology Partners: Selected Work](assets/selected-work.png)

# Systems I build, and run my own business on

**Andrew G. Hargreave III · agh3 Technology Partners**
Fractional CTO for Midwest businesses deciding what AI should and should not do.

Everything on this page is in daily use. Some of it runs a Midwest manufacturer. The rest runs my own practice, because I put AI to work on my own business before I recommend it for yours.

**Three rules on every build**
- AI in production, not in slides
- Sensitive data stays on local models, in your building
- No AI change reaches production without a human approval

*Client names omitted; references available when appropriate.*

---

## The agh3 agent platform: AI that runs my practice every day

The agent setup that runs agh3 day to day. Each piece is also a pattern I deploy for clients, with the guardrails already proven.

### ⭐ The Software Factory: a ticket in, a reviewed pull request out

Label a request "ready for agent" and walk away. A team of AI agents decides whether the request is clear enough to build, writes a testable spec, builds it, runs the real test suite, and sends the change through independent security, code quality and data safety reviews, scaled to the risk of the change. The result is a pull request with a live preview and a one-click deploy. Nothing merges until a person says so.

```
Request → Intake and risk rating → Spec → Build → Test gate → Review lenses → Approval → Human merge and deploy
```

**Result:** a small team gets a supervised developer that works through the backlog overnight. Every change is tested, reviewed and auditable, without hiring ahead of revenue. In production for my practice and deployed for a manufacturing client.

### ⭐ Hermes and Claude: an AI team that runs the business and builds its software

| Hermes operates | Claude builds | One shared brain |
|---|---|---|
| A self-hosted agent team that is always on. It handles operations, scheduling, follow-ups and back-office work through Slack, on desktop or phone. | Claude Code and the Claude-powered Software Factory handle the engineering: specs, code, reviews and pull requests. | Both follow the same version-controlled rulebook and share one memory, so what one learns the other knows. Releases pass the same approval gate. |

A chief-of-staff agent routes work to specialist desks for systems administration, development, IT services, finance, marketing, each venture, and a personal assistant. Each desk has its own role, tools and Slack channel. Desks hand work to each other as cards on a shared board and run scheduled jobs such as a weekday morning brief and meeting analysis.

**Run like production infrastructure**
- Starts on its own at boot, before anyone logs in, and reports in only after it confirms the agent is answering
- An external watchdog checks every few minutes and restarts anything stuck
- Slack health checks catch a gateway that says "healthy" while its connection is dead
- Updates run in a maintenance window, with checks after each one

**Secure and accountable**
- Secrets come from a self-hosted password vault and are never stored in config
- It answers to one owner; nobody else can command it
- One version-controlled file defines every desk, channel and permission, and a script verifies it
- Every failure I have hit has a written runbook

**Result:** a back office that works around the clock and a development team that delivers overnight, with each tool doing the work it does best. Also running on a client's on-site AI server.

### More of the platform

| System | What it does | Result |
|---|---|---|
| **AI operating system** | One version-controlled rulebook and knowledge base that every AI tool follows, with a shared memory every agent can recall from on any machine. | AI tools stop contradicting each other, and the know-how outlives any one vendor or chat window. |
| **Release gate** | The only path to production. A change ships only when it carries evidence, meaning tests, the exact version and rollout steps, and the owner approves it in one word. Agents can propose. They can never approve. | AI speed with human change control and a full audit trail. |
| **Finance routing gate** | Every request is classified by sensitivity before any model sees it. Financial and personal data can reach only approved local models. Anything unclassified is treated as most sensitive, and if the audit record cannot be written, the call does not happen. | AI on the books without sending the books to a public model. |
| **Meeting intelligence and a SaaS exit** | Recordings, notes and email land in one store, and a local model pulls out decisions, actions and open questions. The whole knowledge base moved off a SaaS workspace into notes I own. | Nothing said in a meeting gets lost, confidential transcripts stay in the building, and a rising subscription is gone. |
| **Agent dashboard** | One board for agent work: tasks, an approvals queue and notifications. A scoped view of it gives each client their own project board. | I can see what every agent is doing and what is waiting on a person. |
| **Private cloud and local AI** | Self-hosted source control, password vault, workflow automation, storage, firewall and a local model server. The small-business private cloud everything above runs on. | Predictable cost, data ownership, and no per-seat SaaS creep. |

---

## Client case study: extending a 30-year-old ERP instead of replacing it

A Midwest manufacturer of fluid-power components runs EVO~ERP, a system staff had learned to work around. A full ERP replacement was planned, then shelved as too costly and too disruptive. As fractional CTO, I kept the ERP as the system of record and built around it: fast read-only tools, private AI on site, and everything delivered through the Software Factory.

| System | Status | What it does | Result |
|---|---|---|---|
| **ERP insight portal** | ✅ In production | A live dashboard of bookings, open orders, late lines and shortages, plus the lookups and reports the ERP never gave staff, from build-ability out of stock to reorder, aging and sales growth. | Answers in seconds instead of a stack of ERP screens, with nothing written back to the ERP. |
| **Pricing integrity audit** | ✅ In production | A weekly automated report of customers whose shipping records carry different discounts or ship methods than their billing records, a mismatch that silently misprices orders at entry. | Surfaced a large, previously invisible backlog of mispriced accounts and keeps new ones from slipping through. |
| **Product catalog rebuilt by vision AI** | ✅ In production | The catalog's design files were lost and only a PDF survived. A local vision model read it back into a product database, checked against the ERP. Staff edit parts and photos in a web app, and the print-ready book regenerates in minutes. | A document that could only be retyped is now one source of data for print, web and the ERP. |
| **Product photo station** | ✅ In production | Shoot a part on a phone or camera, tag it with its part number, and the system removes the background and saves print, web and transparent versions, with review and re-shoot tracking. | No more hand cropping, resizing and renaming in Photoshop. |
| **On-site AI server** | 🟢 Built, rolling out to staff | One on-premises AI server running local models, a staff chat portal with company knowledge bases, and private web search. | Approved, safe AI for every employee instead of quiet use of public chatbots, with company data never leaving the building. |
| **Online ordering with ERP sync** | 🟡 Launching Q1 2027 | A rebuilt storefront fed by the new catalog database, with price and stock synced from the ERP, card checkout and live shipping rates. Web orders arrive in the ERP's own field order, ready to paste. | A current, self-serve catalog for customers and an end to retyping web orders. |
| **Bank reconciliation** | 🟡 In design | Upload the month's bank statement and the system matches deposits to ERP cash receipts, flags anything on only one side, and records the month's sign-off. | Month-end close becomes a review of exceptions instead of a manual tick-and-tie. |
| **Client project board** | ✅ In production | The owner sees every project and task on a simple board and can file a new request from a card. It flows straight into the Software Factory, with no developer tools or accounts needed. | Full visibility into the work, and a direct line from idea to delivery. |
| **Monitoring and runbooks** | ✅ In production | Uptime and server monitoring with push and email alerts, written documentation and recovery runbooks for every server, the firewall and backups, and a sandbox copy of the ERP for safe testing. | Problems get seen before staff report them, and the IT setup no longer lives in one person's head. |

---

## Small-business operations apps: purpose-built tools where off-the-shelf did not fit

| System | What it does | Result |
|---|---|---|
| **Short-term rental operations tracker** | Reservations synced from the booking platform, a turnover calendar, a cleaner roster with payout totals, guest mailing lists and printable schedules, plus a feed into the owner's morning brief. | One screen for running a rental property instead of spreadsheets and texts. |
| **Prospect pipeline with an email security check** | Researched prospects load into a self-hosted CRM and are checked as they are saved. A built-in review of each prospect's email security DNS records gives every first call something useful to offer. | Targeted outreach that opens with value, on a CRM the business owns. |

---

## How I build: five rules behind every system on this page

1. **Extend before you replace.** Get value from the systems you already own first.
2. **Read-only first.** New tools look before they touch. Writes come later, behind tests.
3. **Private by default.** Sensitive data goes to local models or nowhere.
4. **A human approves.** AI proposes. People decide what ships.
5. **You own it.** Your code, your data, your servers, documented.

## Toolbox

`Python` · `FastAPI` · `Node.js` · `Next.js` · `Vue` · `Claude Code` · `Hermes agent` · `MCP` · `Ollama` · `LiteLLM` · `Open WebUI` · `n8n` · `Docker` · `Proxmox` · `TrueNAS` · `Actian PSQL` · `SQLite` · `WooCommerce` · `Stripe` · `Forgejo CI`

---

### Have a system everyone works around?

A 30-minute discovery call costs nothing. You will leave with a clearer read on what to build, what to keep, and where AI belongs in your business.

**[Book a discovery call](https://zoom.agh3.com)** · [agh3.com](https://agh3.com) · [LinkedIn](https://www.linkedin.com/in/ahargreave)

<sub>© 2026 agh3 IT Services LLC d/b/a agh3 Technology Partners · Serving clients remotely, primary presence in the Chicago area.</sub>
