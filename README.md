# Keino Chichester

**Software engineer in Brooklyn — 8 years of healthcare-finance domain expertise, now shipping production AI-native web apps.**

[![Portfolio](https://img.shields.io/badge/portfolio-keino.dev-1a1a2e?style=flat-square&logo=vercel&logoColor=white)](https://keino.dev)
[![Next.js 15](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=next.js)](https://nextjs.org)
[![AI-native](https://img.shields.io/badge/AI--native-Anthropic%20%2B%20Vercel%20AI%20SDK-7c3aed?style=flat-square)](https://sdk.vercel.ai)
[![Multi-tenant SaaS](https://img.shields.io/badge/multi--tenant-SaaS-0ea5e9?style=flat-square)](https://keino.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)

---

## The arc

I spent eight years as a financial analyst at NYU Langone, VNSNY, Pager Inc., and Hospital for Special Surgery — building models for hospital budgets, KPI dashboards, and revenue forecasts that real departments ran on. I learned how finance actually works inside healthcare organizations: variance analysis, burn tracking, payroll pre-validation.

Then I transitioned to engineering. The difference it makes: I don't build technically-correct-but-context-blind software. When I designed the schema for Forge BI, I named the tables the way analysts name them (`variance`, `runway`, `burn`) so the AI reasons in the user's vocabulary. When I built LHBK's payroll integration, I added a pre-validation layer before submission because I knew from the finance side that exceptions caught early are infinitely cheaper than exceptions caught in payroll.

Domain-informed engineering means the schema, the AI prompts, and the product decisions all reflect what the user's problem *actually is*.

---

## What I'm working on

```mermaid
flowchart LR
    subgraph Personal["Personal Products"]
        ForgeBi["Forge BI\nAI business intelligence"]
        Chicknz["Chicknz\nFamily management SaaS"]
        Cantrip["Cantrip\nAI Dungeon Master platform"]
        Zairoo["Zairoo\nTTRPG system + Discord bot"]
    end
    subgraph Client["Client Work"]
        GoodCall["Good Call\n24/7 attorney routing"]
        HiTide["HiTide Capital\nUnderwriting platform"]
        LHBK["LHBK Web\nNon-profit ops platform"]
    end
    subgraph Shared["Shared patterns"]
        MT["Multi-tenant\n by query layer"]
        AI["AI-as-orchestrator\nnot chatbot"]
        PS["Prisma +\nNext.js 15"]
    end
    ForgeBi --> AI
    Chicknz --> MT
    Chicknz --> AI
    Cantrip --> MT
    Cantrip --> AI
    GoodCall --> PS
    HiTide --> PS
    LHBK --> PS
    MT --> Shared
    AI --> Shared

    style Shared fill:#0f172a,stroke:#334155,color:#94a3b8
    style Personal fill:#0d0d0d,stroke:#27272a,color:#e4e4e7
    style Client fill:#0d0d0d,stroke:#27272a,color:#e4e4e7
```

### Forge BI — AI business intelligence for startups
Ask financial questions in plain language, get charts and variance analysis back. Plaid bank sync + Vercel AI SDK orchestration over a domain-specific financial schema.
[forge.keino.dev](https://forge.keino.dev) · [case study](https://keino.dev/work/forge-bi)

**Decision / Tradeoff / Why:** Named the Prisma schema in analyst language (`variance`, `runway`, `burn`) rather than generic BI terms. Tradeoff: the schema is less portable. Why: the AI reasons in the schema's vocabulary — domain-specific naming halved the prompt scaffolding needed to get useful analysis.

---

### Chicknz — Multi-tenant family management
One codebase, four age-adaptive UI tiers (4–16). Multi-tenancy enforced at the query layer so a missed `familyId` scope is a type error, not a security incident.
[chicknz.vercel.app](https://chicknz.vercel.app) · [case study](https://keino.dev/work/chicknz)

**Decision / Tradeoff / Why:** Multi-tenancy at the Prisma extension layer rather than middleware checks. Tradeoff: every query must pass through the extension — can't opt out. Why: opt-out is how data leaks happen; making it structurally impossible was worth the constraint.

---

### Cantrip — AI Dungeon Master platform
Publishers ship rulesets; players run sessions with an AI DM bound to the active ruleset's grammar. Same multi-tenant primitives as Chicknz, different domain.
[cantrip.vercel.app](https://cantrip.vercel.app) · [case study](https://keino.dev/work/cantrip)

**Decision / Tradeoff / Why:** AI tools defined per-ruleset via Vercel AI SDK structured tool calls rather than free-form prompting. Tradeoff: each ruleset requires explicit tool definitions. Why: unbound prompting lets the DM hallucinate mechanics that don't exist — typed tools keep it in-system.

---

### LHBK Web — Brooklyn non-profit operations platform
5 SaaS tools (HRIS, CRM, forms, maps, CMS) consolidated into one Next.js platform a small ops team can maintain. Paychex payroll integration with pre-validation before submission.
[lhbk.org](https://lhbk.org) · [case study](https://keino.dev/work/lhbk-web)

---

### Good Call Technologies — 24/7 attorney routing
Twilio TwiML voice routing connecting people in custody with attorneys from precinct phones. Queue management, live operator dashboard, SSE-driven call controls.
[goodcall.org](https://goodcall.org) · [case study](https://keino.dev/work/good-call-technologies)

---

## Currently exploring

Durable workflow patterns for long-running AI agents (Inngest, Temporal) — the gap between "fire an AI call" and "run a multi-step job that survives server restarts" is where the interesting problems are right now.

---

## Reach me

[keino.dev](https://keino.dev) · [keino@keino.dev](mailto:keino@keino.dev) · [LinkedIn](https://linkedin.com/in/keinoc) · [Resume PDF](https://keino.dev/resume.pdf)

Currently exploring full-time software engineering roles. Also open to freelance and contract work.
