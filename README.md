# Muratbek Osmonov

**Solo Developer · Former Lawyer · Belgium**

I build B2B and B2C SaaS products for the Belgian market — multi-tenant architecture, regulatory compliance (GDPR, PEPPOL, Belgian CT), and small-business workflows. Trained as a lawyer in Kyrgyzstan, transitioned to software development. The combination shapes how I approach contracts, audit trails, and compliance-sensitive products.

Currently open to: **LegalTech / Compliance SaaS roles, B2B SaaS technical co-founder or first engineer positions, Belgian-market product partnerships, fractional / contract engagements.**

| | |
|---|---|
| **Email** | m.aitmamatovich@gmail.com |
| **Phone** | +32 470 84 83 55 |
| **Location** | Walhain, Brabant wallon, Belgium |
| **Languages** | English (professional) · French (B1) · Russian / Kyrgyz (native) |
| **Stack** | TypeScript · Next.js · React · Node · Prisma · PostgreSQL · Supabase · Firebase · Stripe · Vercel |
| **Methodology** | AI-augmented development (Claude Opus as architectural partner, Copilot for execution) · multi-pass security audits · ESLint-enforced domain invariants |

---

## Featured Projects

### Garage for All / Vehicle OS — [garageforall.be](https://garageforall.be) (live)

Multi-tenant SaaS for independent auto repair garages in Belgium. Vehicle-centric architecture: the vehicle is the core entity; garages, owners, insurers, and buyers are actors around it. Both B2B (garage CRM) and B2C (owner vehicle passport) flows.

**Stack:** Next.js 16 · Prisma · PostgreSQL (Neon) · NextAuth · Stripe · Vercel · Resend

**Highlights:**
- Multi-tenant routing via middleware rewrite — subdomain (`slug.garageforall.be`) and custom domain support
- **Devis-gate enforcement**: legal contract workflow with append-only audit events. Quote creation, owner approval via secure single-use token, work-start gate. Designed under Belgian law constraints (devis = contractual document)
- **Vehicle Identity Resolution**: prevents duplicate vehicle aggregates across booking flows (anonymous, owner-onboarding, garage-admin). 4-point gate for anonymous attach (plate + ownership + email + verified). ESLint-enforced to keep invariants permanent
- **Belgian regulatory automation**: CT (contrôle technique) reminders by vehicle age, insurance renewal, taxe de circulation, monthly valuation refresh
- **Architecture discipline**: use case layer for all multi-step domain writes; ESLint blocks direct Prisma writes to Vehicle / Ownership / Booking outside use cases
- 186 unit tests, CI green, 0 TypeScript errors, security-audited (multiple Codex passes)

**Status:** Deployed; currently in customer discovery phase with Belgian garages.

---

### BEBY.BE — Handyman Marketplace (deploy-ready)

P2P marketplace for handymen in Belgium with escrow payments, dispute handling, and full GDPR compliance.

**Stack:** Next.js 16 · TypeScript · Supabase (Postgres + Auth + Storage + Realtime) · Stripe Connect · SendGrid + AWS SES fallback · Twilio · Leaflet

**Highlights:**
- **Stripe Connect escrow** with 85/15 split, 7-day hold, and `charge.dispute.created` webhook handling (auto-freezes payouts on chargebacks)
- **AES-256-GCM IBAN encryption** at rest; transparent encrypt-on-write / decrypt-on-read
- **GDPR-compliant data deletion** including Supabase Storage objects, search history, notifications
- **Security hardening**: IDOR fixes across bookings/payments/refunds, SQL injection cleanup in `.or()` filters, Open Redirect whitelist
- **Distributed cron locks** via Postgres table — prevents double-payouts when jobs overlap
- **Email reliability**: automatic SendGrid → AWS SES fallback; PII masked in logs
- N+1 query elimination via RPCs (`get_services_with_handyman_count`, `get_platform_revenue_stats`)

**Status:** Deploy-ready; awaiting launch decision (legal status prerequisite).

---

### BookPeasy — Salon & Barbershop Booking SaaS (deploy-ready)

Multi-tenant booking platform for Belgian hair salons and barbershops. Includes PEPPOL e-invoicing (mandatory in Belgium from 2026) — a regulatory differentiator vs international competitors (Fresha, Booksy, Treatwell).

**Stack:** Next.js 14 · TypeScript · Firebase (Firestore + Auth + Functions) · Stripe (€29-149/mo tiers) · Resend · Twilio · TailwindCSS

**Highlights:**
- Public booking widget per tenant (`bookpeasy.be/marie`) — service → employee → date/time → confirmation flow
- **Slot locking** at write time prevents double-booking under concurrent requests
- **PEPPOL integration** for legal e-invoicing
- **Security cleanups**: cron auth bypass closed, GET-on-cron removed, captcha pass-through in production hardened, Stripe webhook update try-catch
- **Performance**: N+1 elimination via batch `findByIds` in BaseRepository, integer bounds validation in booking API (rejects `25:99` etc.)
- 0 TypeScript errors

**Status:** Deploy-ready; pending environment configuration.

---

### Wolves Namur — Combat Sports Club — [wolvesnamur.be](https://wolvesnamur.be) (live)

Combat sports club website with self-service admin panel for schedule, gallery, and event management. Built for non-technical operators.

**Stack:** Vanilla HTML/CSS/JS · Netlify Functions · Netlify Blobs

**Highlights:**
- Custom admin panel — sessionStorage password persistence, server-side validation
- Auto-save gallery and events to Netlify Blobs (no manual deploy on content updates)
- Schedule management: weekly view, all weekdays including Sunday, multi-discipline support (judo, lutte, boxe, kickboxing, pilates, ladies)
- French-localized, no framework overhead

**Status:** Deployed; iterated based on coach feedback.

---

## Other Projects

- **PetitPas** — Childcare communication SaaS for Belgian crèches. Augmentation play (teacher↔parent daily reports), not admin replacement. Next.js + Supabase. In early customer discovery.
- **Beby Nanny** — Trilingual NL/FR/EN nanny marketplace with custom OKLCH-based design system. Vanilla JS + Firebase. Deploy-ready.
- **RentIt** — P2P item rental marketplace. Next.js + TypeScript. Code-complete.
- **BOLT** — BlaBlaCar-style rideshare. Next.js. Code-complete.
- **TasteTrail** — Gastronomy quest platform for Belgian cities. Code-complete, awaiting environment config.

---

## What I Bring

**Legal + technical perspective.** Trained as a lawyer; codes daily. Useful for products with regulatory exposure (GDPR, PEPPOL, contract workflows, audit trails, compliance SaaS, LegalTech, fintech).

**Belgian-market depth.** Multiple Belgian-targeted projects with awareness of local specifics: PEPPOL e-invoicing, contrôle technique rules, mentions légales requirements, SMart.coop ecosystem, language considerations (FR/NL/EN/RU).

**Solo delivery, end-to-end.** Designed, built, deployed, and iterated SaaS, marketplaces, and content sites alone. Comfortable across frontend, backend, database design, infrastructure, security review, and customer discovery.

**Architecture discipline.** Use case layers, append-only audit events, ESLint-enforced invariants, multi-pass code audits. Prefer building correctly once over patching forever.

**Honest about trade-offs.** I will tell you when an existing tool beats building, when validation is missing, or when scope creep is showing up. I have killed projects that no longer made sense rather than ship them as zombies.

---

## How I Work

I use AI as a strategic thinking partner, not a substitute for judgment.

- **Claude (Opus)** — architectural reviewer, code critic, multi-pass security auditor. Surfaces blind spots in design decisions, challenges scope creep, runs counter-perspective reviews. Used heavily on the Garage SaaS Devis-gate enforcement layer and vehicle identity resolution.
- **GitHub Copilot CLI** — mechanical execution: large refactors, boilerplate generation, repetitive cleanups. Token-efficient for work that doesn't require strategic context.
- **Me** — product decisions, architectural choices, customer conversations, what to build, what to kill, what to ship.

This is **deliberate orchestration**: each tool plays the role it does best. AI accelerates exploration and reduces blind spots; the design, accountability, and final code are mine. The architectural rigor visible in Garage SaaS — ESLint-enforced domain invariants, append-only audit events, two-pass Codex audits before deploy — comes from this workflow, not despite it.

For solo development at meaningful pace and quality, AI-augmented workflow is no longer optional. The differentiator is **how you orchestrate it**, not whether you use it.

---

## Open To

- **Full-time roles** — LegalTech, Compliance SaaS, B2B vertical SaaS, particularly with Belgian or EU regulatory dimensions
- **Technical co-founder / first engineer** — early-stage SaaS, especially where legal/regulatory complexity is a moat
- **Fractional / contract** — multi-tenant architecture, GDPR compliance, Belgian market entry, security review
- **Partnerships** — Belgian-market products, LegalTech tooling, compliance automation

Comfortable working remote, in-office (Brabant wallon / Brussels region), or hybrid.

---

**Get in touch:** [m.aitmamatovich@gmail.com](mailto:m.aitmamatovich@gmail.com) · +32 470 84 83 55 · LinkedIn: *coming soon*

*Reach out in English, French, or Russian.*
