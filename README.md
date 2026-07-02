# Internal QA & Operations Automation Platform — Case Study

*A generalized case study. Company names, customer data, internal URLs, and internal metrics have been removed or replaced with illustrative placeholders. No proprietary source code is included.*

## Project Overview

An internal operations platform for a company running outbound lead-generation campaigns through multiple third-party voice and SMS carriers. The platform replaced manual, spreadsheet-driven testing and reporting with a structured web application: a guided QA workflow, multi-carrier SMS deliverability analytics, a compliance (do-not-contact) management flow, and role-based admin tooling — all backed by a Flask API and a React dashboard.

I designed, built, and iteratively extended this platform solo over several months, moving it from a command-line tool used by one operator to an authenticated, multi-user web platform in active daily use.

## Problem Statement

The operations team needed to regularly verify that outbound call and SMS campaigns were functioning correctly across several third-party carrier integrations — confirming that calls connected, leads were delivered, and messages weren't being silently blocked. Before this platform existed, that verification was manual and inconsistent: testers ran ad hoc calls, tracked results in spreadsheets, and had no systematic way to investigate *why* a batch of messages had a low delivery rate or which specific contacts were affected by a carrier-side block. There was also no compliance safety net — no fast, low-friction way to add a number to a suppression list the moment a request came in.

## Architecture

```
┌───────────────────────────────┐
│   React + TypeScript SPA      │   Interactive dashboards: QA runs,
│   (Vite, TanStack Query)      │   deliverability review, compliance actions
└───────────────┬────────────────┘
                │ REST (JSON)
┌───────────────▼────────────────┐
│      Flask API (modular         │   Authenticated, role-gated blueprints:
│      blueprint architecture)    │   QA orchestration, carrier analytics,
│                                 │   compliance, admin, validation
└───────────────┬────────────────┘
                │
   ┌────────────┼─────────────────┐
   ▼            ▼                 ▼
Provider     Analytics DB     Chat-ops layer
integration   (per-domain      (outbound reports +
 modules      SQLite stores)   inbound compliance bot)
```

- **Frontend:** React 18, TypeScript, Vite, TailwindCSS, Radix UI primitives, TanStack Query for server state.
- **Backend:** Python, Flask, a modular blueprint-per-feature structure, raw parameterized SQL over SQLite (one database per functional domain, chosen deliberately over a single shared schema).
- **Integrations:** REST calls to multiple third-party carrier APIs behind one shared provider interface; a chat-ops bot for two-way Slack-style messaging integration (outbound reports, inbound reaction-triggered actions).
- **Auth:** Session-based login with role-based access control (four tiers, per-page permission grants).

## Technologies

Python · Flask · SQLite · React · TypeScript · Vite · TailwindCSS · TanStack Query · Radix UI · REST API integration · Chat-ops (event-driven bot) integration · GitHub Actions (scheduled automation)

## Challenges

- **Reconciling three carriers with fundamentally different data shapes.** One carrier reported per-message records, another reported pre-aggregated daily rollups, and a third reported per-transaction status codes — each with a different concept of "delivery failure." Building one coherent analytics layer across all three meant designing shared report logic without forcing a lossy common schema onto data that wasn't structurally the same.
- **Matching free-form uploaded data against canonical records.** A compliance/investigation feature needed to cross-reference user-uploaded CSV exports against known block records. Real-world CSVs turned out to have multiple plausible "phone number" columns (sender vs. recipient), inconsistent formatting, and spreadsheet-software export artifacts (numbers silently converted to floats) — all of which had to be resolved automatically and correctly, without asking the user to hand-map columns.
- **Balancing automation with accountability.** The QA workflow needed to automate everything *except* the judgment call itself — the platform triggers calls, captures results, and formats reports automatically, but a human always makes the final pass/fail decision, by design.
- **Retrofitting authentication onto a live tool.** Role-based access control was added after the platform was already in daily use by a trusted small team, which meant auditing every existing feature for the right permission boundary without disrupting the workflow people already depended on.

## Solutions

- Gave each carrier integration its own dedicated data store and purpose-built query functions, rather than forcing a one-size-fits-all schema — while keeping the *presentation* layer (dashboards, KPI cards, action recommendations) consistent across all three so the operator experience stayed uniform.
- Built a column-scoring resolution strategy for CSV ingestion: rather than picking the first or last plausible column, candidate columns are scored against context-appropriate preference/exclusion terms (e.g., a feature that cares about the sending number down-ranks columns that look recipient-related, and vice versa), and a shared normalization utility handles formatting and spreadsheet-export quirks centrally so every integration benefits from one hardened implementation.
- Made the automation boundary explicit in both the code and the internal documentation: every workflow step is labeled as "always automatic" or "always human," so the platform's scope never quietly drifts toward auto-deciding things a human should own.
- Shipped every new capability as an additive change — new routes, new templates, new functions alongside the old ones — so a live operational tool never had a "big bang" cutover risk.

## Results

- Replaced an unstructured, spreadsheet-based manual QA process with a repeatable, checklist-driven workflow covering 20+ verification items across multiple sections, with full run history retained for later review.
- Consolidated deliverability visibility across three previously-siloed carrier data exports into one consistent analytics experience.
- Cut the time to investigate a "why are messages failing" question from a manual, ad hoc data pull to a self-service upload-and-cross-reference feature usable by non-technical operators.
- Gave the compliance workflow a near-real-time path (chat-triggered) alongside the manual UI path, closing a gap where suppression requests could previously sit unactioned.
- Delivered a role-gated multi-user platform from what had originally been a single-operator local script, without a rewrite — every capability was layered onto the same core architecture.

## Lessons Learned

- Verify assumptions about third-party data against the real thing before designing around them — "I know what this vendor's report looks like" is not the same claim as "I know what this vendor's underlying data looks like," and conflating the two led to a redesign mid-project.
- Never trust a free-text or CSV field as a boolean via plain truthiness — a value like `"No"` is truthy in most languages' naive checks, and this exact bug shipped once before being caught in testing against realistic sample data.
- Make "zero results" states diagnostic, not just informative — showing a sample from both sides of a failed match turns a multi-round support conversation into a single self-service fix.
- When two features care about opposite ends of the same relationship (sender vs. recipient, request vs. response), expect their resolution logic to need inverted preferences, not shared logic behind a flag.
- State explicitly, in both code and documentation, which steps in an automated workflow remain human-decided — it prevents scope drift and keeps trust in the tool high.

*See the full generalized lessons-learned writeup for more detail.*
