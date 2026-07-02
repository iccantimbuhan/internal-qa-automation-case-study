# Internal QA & Operations Automation Platform — Case Study

> A generalized case study on designing and scaling an internal operations platform for QA workflows, SMS analytics, compliance automation, and multi-provider integrations.

![System Architecture](./diagrams/system-architecture.png)

**Tech Stack**

Python • Flask • React • TypeScript • Vite • TailwindCSS • SQLite • TanStack Query • REST APIs • GitHub Actions

---

> **Disclaimer**
>
> Company names, customer data, internal URLs, phone numbers, credentials, and proprietary source code have been removed or replaced with illustrative examples. This repository focuses exclusively on engineering decisions, architectural patterns, and lessons learned.

---

# Project Overview

An internal operations platform built to support outbound voice and SMS campaigns across multiple third-party providers.

The platform replaced manual, spreadsheet-driven testing and reporting with a structured web application that provided:

- Guided QA workflows
- Multi-carrier SMS deliverability analytics
- Compliance (do-not-contact) management
- Validation and investigation tooling
- Role-based administration
- Automated operational reporting

The project evolved from a single-user command-line utility into an authenticated, multi-user web platform used as part of daily operational processes.

---

# Problem Statement

Operations teams needed a reliable method to verify that outbound campaigns were functioning correctly across multiple carrier integrations.

Before the platform existed:

- QA testing was performed manually.
- Results were tracked in spreadsheets.
- SMS failures required manual investigation.
- Compliance actions were slow and fragmented.
- Operators lacked a unified view of system health.

The objective was to build a centralized platform capable of:

- Standardizing QA procedures.
- Automating repetitive reporting tasks.
- Consolidating analytics across multiple providers.
- Improving investigation workflows.
- Enforcing compliance processes consistently.

---

# Architecture

```text
┌───────────────────────────────┐
│   React + TypeScript SPA      │
│   (Vite, TanStack Query)      │
└───────────────┬────────────────┘
                │ REST (JSON)
┌───────────────▼────────────────┐
│      Flask API                 │
│   Modular Blueprint Structure │
└───────────────┬────────────────┘
                │
   ┌────────────┼─────────────────┐
   ▼            ▼                 ▼
Provider     Analytics DB     Team Chat
Integration   (SQLite)         Automation
 Modules
```

### Frontend

- React 18
- TypeScript
- Vite
- TailwindCSS
- Radix UI primitives
- TanStack Query

### Backend

- Python
- Flask
- Blueprint-per-feature architecture
- Parameterized SQL
- SQLite persistence

### Integrations

- Multiple third-party provider APIs
- Event-driven team-chat workflows
- Scheduled automation tasks
- CSV ingestion and analysis pipelines

### Security

- Session-based authentication
- Role-based access control
- Per-page permissions
- Multi-user administration

---

# Key Features

## QA Automation

- Checklist-driven verification workflows
- Structured reporting outputs
- Historical execution records
- Guided operational testing

## SMS Deliverability Analytics

- Cross-provider KPI dashboards
- Failure-code investigations
- CSV upload and normalization
- Root-cause recommendations

## Compliance Operations

- Do-not-contact management tools
- Near-real-time suppression workflows
- Audit trails
- Manual and automated actions

## Validation Tooling

- Scenario-based testing
- API validation workflows
- Operational troubleshooting tools

## Administration

- Role-based access control
- Page-level permissions
- Multi-user support
- Operational configuration management

---

# Technologies

**Frontend**

- React
- TypeScript
- Vite
- TailwindCSS
- TanStack Query
- Radix UI

**Backend**

- Python
- Flask
- SQLite
- REST APIs

**Integrations**

- Team-chat automation
- CSV processing pipelines
- Provider adapters
- Scheduled workflows

**Development Tools**

- Git
- GitHub
- GitHub Actions
- Docker
- VS Code

---

# Challenges

## Supporting Multiple Provider Models

Each provider exposed fundamentally different data structures and reporting models.

One returned per-message records, another aggregated daily summaries, while another relied on transaction-level status codes.

Creating one analytics experience without forcing an artificial shared schema required a modular architecture and provider-specific data strategies.

---

## Processing Real-World CSV Data

CSV exports frequently contained:

- Multiple phone-number columns
- Inconsistent formatting
- Spreadsheet conversion artifacts
- Ambiguous field naming

The system needed to automatically determine intent and normalize data without requiring user intervention.

---

## Maintaining Human Accountability

Automation was intentionally limited to execution and reporting.

Critical pass/fail decisions remained human-controlled to preserve operational trust and accountability.

---

## Introducing RBAC into Existing Workflows

Authentication and permission systems were introduced after the platform had already entered active usage.

The challenge was preserving existing workflows while establishing clear permission boundaries.

---

# Solutions

## Provider-Specific Data Models

Rather than enforcing a single schema, each integration retained its own optimized storage and reporting logic while sharing a unified presentation layer.

---

## Context-Aware CSV Processing

A column-scoring strategy was introduced to determine the most likely source fields automatically.

Normalization utilities centralized formatting rules so improvements benefited every workflow.

---

## Explicit Automation Boundaries

Every process was categorized as either:

- Always automatic
- Always human-driven

This prevented scope drift and maintained operator confidence.

---

## Incremental Delivery

New functionality was delivered as additive enhancements rather than disruptive rewrites, reducing operational risk.

---

# Results

- Replaced spreadsheet-based QA processes with structured workflows covering 20+ verification steps.
- Unified analytics across multiple carrier providers.
- Reduced investigation time for delivery failures through self-service tooling.
- Improved compliance responsiveness through integrated suppression workflows.
- Successfully evolved a local script into a multi-user web application without architectural rewrites.

---

# Lessons Learned

## Validate Assumptions Against Real Data

Provider documentation rarely reflects every edge case encountered in production.

Design decisions should be grounded in actual datasets whenever possible.

---

## Never Trust Free-Text Booleans

Values like `"No"` or `"False"` often remain truthy when treated naively.

Explicit parsing rules are essential.

---

## Make Empty States Actionable

Diagnostic empty states dramatically reduce support overhead and improve operator self-sufficiency.

---

## Opposite Workflows Need Opposite Logic

Sender-focused and recipient-focused processes frequently require inverted assumptions rather than shared implementations.

---

## Document Human Ownership Explicitly

Automation succeeds when operators clearly understand where human judgment remains necessary.

---

# Future Improvements

Potential future enhancements include:

- Progressive Web App (PWA) support
- Mobile-first redesign initiatives
- White-label deployments
- Advanced RBAC policies
- AI-assisted QA recommendations
- Visual workflow builders
- Docker deployment templates
- Generic provider plugin systems
- Enhanced analytics dashboards
- Self-service operational automation tools

---

# Portfolio Note

This repository exists to demonstrate:

- System design thinking
- Architecture decisions
- Operational automation patterns
- Engineering trade-offs
- Lessons learned from building production tooling

No proprietary source code, customer information, or confidential assets are included.