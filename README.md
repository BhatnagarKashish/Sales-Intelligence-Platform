<p><a href="https://github.com/BhatnagarKashish">← Back to profile</a></p>

# Sales Intelligence Platform

**Capstone project** · A prototype that brings leads into one view and suggests what to do next

> **In one line:** Founder-led sales teams lose deals not from a lack of leads but from a lack of memory. This prototype brings leads from email, meeting notes and CRM data into one view and flags which ones need follow-up.

**[Open the live dashboard](https://code-basics-capstone-project.vercel.app/)**

---

## At a glance

| | |
|---|---|
| **Product** | AtliQ Sales Intelligence, an internal sales dashboard |
| **Type** | Codebasics capstone: PRD and working prototype |
| **Primary user** | Founder or CEO who closes most deals personally |
| **Secondary user** | Salesperson picking up a conversation when the founder is away |
| **Methods** | Persona, empathy map, 5 Whys, PRD, prototype |

## Problem

AtliQ Technologies, the company in the capstone brief, is a software services business where two founders and the CEO close most deals, supported by one salesperson. Leads arrive through email, LinkedIn, WhatsApp, calls and meetings. Many never reach the CRM, and those that do arrive late with the context missing.

| Problem | Priority |
|---|---|
| Interactions are scattered, with no single view | High |
| CRM entry is manual, late and incomplete | High |
| Nobody is reminded about the next step | High |
| Sales knowledge lives in the founder's head | Medium |
| New leads are handled without learning from past deals | Medium |

**Root cause:** there is no system that works the way founders work: across channels, on the move and with no time for upkeep.

## The solution

~~~mermaid
flowchart LR
    A[Email] --> D[Capture]
    B[Meeting notes] --> D
    C[CRM] --> D
    D --> E[Match and de-duplicate leads]
    E --> F[Suggest next step]
    F --> G[Notify the owner]
~~~

- **One lead view:** every active lead with its source, stage, owner and last contact.
- **Next-step notifications:** flags overdue follow-ups and unanswered proposals.
- **Off-CRM gaps:** surfaces leads found in email or notes that never reached the CRM.
- **Lead correlation:** links new leads to related past conversations.
- **Duplicate detection:** highlights possible repeat CRM entries.
- **Clear empty states:** says when a source has no data instead of showing a blank screen.

## What the prototype shows

On the sample dataset, the dashboard brings together 45 active leads, finds 5 that were missing from the CRM and flags 28 that need action today.

## Key product decisions

- **Capture before intelligence.** Suggestions are only useful if the underlying lead data is complete.
- **Rules before a model.** The prototype uses a deterministic rule engine in place of an AI model, which let me test the experience before choosing a provider.
- **Built for handover.** Anyone on the team should be able to continue a conversation without a briefing.

## Current scope and next steps

| Today | Next |
|---|---|
| Email, meeting notes and CRM data | WhatsApp, LinkedIn and cold calls |
| Rule-based suggestions | AI-generated summaries and next steps |
| Notes saved in the browser | Shared backend for the whole team |

## Documents & Resources

| Document | Format | Link |
|---|---|---|
| Live dashboard | Web | [Open](https://code-basics-capstone-project.vercel.app/) |
| Dashboard source | HTML | [View](dashboard.html) |

---

<sub>Capstone project built on sample data. Companies, contacts and leads shown are not real customers.</sub>
