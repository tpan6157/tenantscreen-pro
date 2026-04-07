# TenantScreen Pro

> AI-powered tenant screening and lead management for mid-term rental landlords.

[![Live App](https://img.shields.io/badge/Live%20App-tenantscreen.lovable.app-blue?style=flat-square)](https://tenantscreen.lovable.app)
[![Built with Lovable](https://img.shields.io/badge/Built%20with-Lovable-ff6b35?style=flat-square)](https://lovable.dev)
[![Powered by Supabase](https://img.shields.io/badge/Database-Supabase-3ECF8E?style=flat-square)](https://supabase.com)

---

## What It Does

TenantScreen Pro streamlines the intake and screening process for short- and mid-term rental landlords. Prospective tenants submit a standardized inquiry through a public form. Each submission lands on a private landlord dashboard as a structured lead card — complete with an AI-generated compatibility score (1–10) and a plain-language screening summary matched against the landlord's custom criteria.

No more wading through unstructured emails or DMs. Every inquiry arrives formatted, scored, and ready to act on.

---

## The Problem It Solves

Mid-term rental landlords (30–180 day stays) typically receive dozens of unstructured inquiries per listing across email, text, and social media — with no consistent format and no easy way to compare applicants. Manual screening wastes hours and introduces inconsistency.

TenantScreen Pro creates a repeatable, AI-assisted screening pipeline that:

- **Standardizes** every inquiry into a structured lead card with consistent fields
- **Scores** applicants 1–10 against landlord-defined criteria using GPT
- **Prioritizes** best-fit tenants so landlords can respond faster
- **Automates** email notifications on new submissions and status changes via Make.com + Gmail API

---

## Key Features

| Feature | Description |
|---|---|
| 📋 **Public Inquiry Form** | Branded tenant-facing form: name, contact, budget, move-in date, stay length, relocation reason, employer, occupants, pets |
| 🏠 **Landlord Dashboard** | Centralized lead management with status badges — New, Interested, Follow Up, Not a Fit |
| 🤖 **AI Screening Score** | GPT-powered 1–10 compatibility score with bullet-point rationale per applicant |
| ⚙️ **Custom Criteria Engine** | Set minimum budget, max occupants, pet policy, preferred relocation reasons, and custom screening notes |
| 📅 **Move-in Date Scheduling** | Tenants specify desired move-in date; landlords track availability at a glance |
| 📧 **Email Automations** | Make.com workflows trigger Gmail notifications on new submissions and lead status changes |

---

## Screenshots

### Public Tenant Inquiry Form
The branded public form tenants fill out to express interest in a property.

![Tenant Inquiry Form](screenshots/01-inquiry-form.png)

### Landlord Dashboard
Centralized view of all inquiries with property management and lead cards.

![Landlord Dashboard](screenshots/02-dashboard.png)

### AI Screening Summary
GPT scores each applicant 1–10 with a detailed rationale and criteria breakdown.

![AI Screening Summary](screenshots/03-ai-summary.png)

### Screening Criteria
Landlords configure custom screening rules per property.

![Screening Criteria](screenshots/04-screening-criteria.png)

### Move-in Date Scheduler
Tenants select their desired move-in date as part of the inquiry form.

![Move-in Date Scheduler](screenshots/05-calendar.png)

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend & Backend** | [Lovable](https://lovable.dev) — full-stack visual development platform (React + Vite) |
| **Database** | [Supabase](https://supabase.com) — PostgreSQL with real-time subscriptions and Row Level Security |
| **AI Screening** | OpenAI GPT via Supabase Edge Functions |
| **Automation** | [Make.com](https://make.com) — webhook triggers and scenario orchestration |
| **Email** | Gmail API — transactional notifications to landlords and tenants |

---

## How It Works

```
Tenant fills out form
      ↓
Supabase stores lead → triggers Make.com webhook
      ↓
Make.com sends Gmail notification to landlord
      ↓
Landlord opens dashboard → reviews lead card
      ↓
Landlord clicks "Generate AI Summary"
      ↓
GPT scores applicant against saved criteria (1–10)
      ↓
Landlord marks lead: Interested / Follow Up / Not a Fit
      ↓
Automated email notifies tenant of status
```

---

## Live App

| Route | Description |
|---|---|
| [tenantscreen.lovable.app](https://tenantscreen.lovable.app) | Public tenant inquiry form |
| [tenantscreen.lovable.app/login](https://tenantscreen.lovable.app/login) | Landlord portal login |
| [tenantscreen.lovable.app/dashboard](https://tenantscreen.lovable.app/dashboard) | Landlord dashboard (authenticated) |

---

*Built by [Tony Panov](https://github.com/tpan6157)*
