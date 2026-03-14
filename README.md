# Contract IQ — PM Portfolio Project

A fully interactive B2B fintech product prototype for NBA salary cap intelligence. Built as a PM portfolio piece to showcase user segmentation, jobs-to-be-done framework, competitive analysis, and end-to-end B2B product design.

**Live Demo:** [your-username.github.io/contract-iq](https://your-username.github.io/contract-iq)

---

## The Idea

The NBA is a $10B industry where every roster decision is fundamentally a financial engineering problem. Teams, agents, and sports analysts currently piece together contract data from Spotrac, Basketball Reference, Spotrac, and Twitter threads. The data exists — but it's fragmented, static, and requires deep domain expertise to interpret in real time.

**Contract IQ** is a B2B SaaS platform that aggregates cap data, contract structures, trade exceptions, and salary timelines into a single intelligent dashboard — with a natural language query layer that lets any front office analyst, agent, or sports journalist ask "what happens to the Lakers' cap if LeBron opts out?" and get an immediate, structured answer.

The core insight: NBA cap management is financial planning for sports franchises, and the tools used to do it are embarrassingly primitive compared to what's available in traditional finance. Bloomberg Terminal exists for equities. Nothing equivalent exists for the salary cap.

---

## PM Framework: How I Got Here

### 1. User Segmentation

Rather than designing for everyone who follows the NBA, I identified three professional segments with fundamentally different needs and willingness to pay:

| Segment | % of Market | Core Behavior | Current Pain |
|---|---|---|---|
| **Front Office Analysts** | ~20% | Daily cap modelling, trade scenario planning, free agency preparation | Cobbling data from 4+ sources; no single tool handles both data and scenario modelling |
| **Player Agents & Advisors** | ~30% | Contract benchmarking, extension timing, opt-out analysis | No tool surfaces comparable contracts or models opt-out implications in real time |
| **Sports Media & Journalists** | ~50% | Real-time cap context for breaking stories, trade deadline analysis | Forced to manually calculate matching rules mid-deadline; no queryable cap database |

**Primary target: Front Office Analysts + Agents** — highest willingness to pay, clearest ROI, and the segment whose workflows are most broken. Media is a strong secondary market for a freemium tier.

### 2. Jobs-to-be-Done

**Front Office Analysts:**
> *"When I'm modelling a trade scenario at the deadline, I want to instantly see if the salaries match and what our cap position looks like after, so I can give the GM a decision in minutes not hours."*
>
> Current workaround: Open Spotrac, open Basketball Reference, open a spreadsheet, manually calculate the 125%+$100K matching rule, cross-reference with exception availability.

**Player Agents:**
> *"When my client has a player option coming up, I want to model every scenario — opt in, opt out, extend, sign-and-trade — against live cap data, so I can give concrete advice rather than estimates."*
>
> Current workaround: Hire a dedicated cap analyst or rely on publicly available data that's often 24+ hours stale.

**Sports Journalists:**
> *"When a trade breaks on deadline day, I want to instantly verify if it's legal and understand the cap implications for both teams, so I can report accurately under deadline pressure."*
>
> Current workaround: Tweet at cap experts, wait for a response, or do the math manually and risk errors in a live story.

### 3. Solutions Mapped to Segments

| Feature | Target Segment | Key Metric |
|---|---|---|
| **Cap Dashboard** — live payroll, threshold position, cap commitments by year | All segments | Daily active sessions per licensed user |
| **Trade Simulator** — real-time salary matching with legality check | Front Office + Agents | Trades modelled per user per week |
| **Natural Language Query (Cap IQ)** — ask cap questions in plain English | All segments | Queries per session; % answered without human follow-up |
| **Roster Intelligence** — sortable contracts, options, expiry dates | Front Office + Agents | Time-to-answer on standard cap questions (vs. baseline) |
| **Player Profiles** — stat radar, game log, contract breakdown | Media + Agents | Profile views; embeds in published articles |

### 4. Competitive Differentiation

| Dimension | Spotrac | Basketball Reference | ESPN Cap | **Contract IQ** |
|---|---|---|---|---|
| Real-time cap modelling | ✗ | ✗ | ✗ | **✓** |
| Trade legality checker | Basic | ✗ | ✗ | **✓ with detail** |
| Natural language queries | ✗ | ✗ | ✗ | **✓** |
| Scenario planning | ✗ | ✗ | ✗ | **✓** |
| Player profiles + stats | Partial | ✓ | Partial | **✓ integrated** |
| API access | ✗ | Limited | ✗ | **✓ (Pro tier)** |
| B2B licensing | ✗ | ✗ | ✗ | **✓ primary motion** |

The key insight: Spotrac and Basketball Reference are *reference tools* — you look things up. Contract IQ is a *decision support tool* — it models outcomes. That's a fundamentally different product category with a much higher willingness to pay.

### 5. Prioritization (RICE)

| Feature | Reach | Impact | Confidence | Effort | Score | Phase |
|---|---|---|---|---|---|---|
| Cap Dashboard with threshold visualisation | High | High | Very High | Low | **9.4** | 1 — MVP |
| Roster table with sort/filter | High | High | Very High | Low | **9.1** | 1 — MVP |
| Trade Simulator with matching rule | Medium | Very High | High | Medium | **8.3** | 1 — MVP |
| Natural Language Cap Query | High | Very High | Medium | High | **7.8** | 1 — MVP |
| Player profiles with stat radar | Medium | High | High | Medium | **7.2** | 2 |
| API access for B2B embedding | Low | Very High | Medium | High | **6.5** | 2 |
| Real-time data sync (live season) | High | Very High | Low | Very High | **5.8** | 3 |
| Slack / Notion integration | Low | High | Medium | Medium | **5.2** | 3 |

**Why Cap Dashboard first:** It's the product's front door. A user who can't instantly understand a team's cap position in under 30 seconds won't trust the trade simulator or the query layer. The dashboard earns the right to sell the deeper features.

---

## Features Built in This Prototype

### Dashboard (Bento Grid)
An asymmetric 12-column bento grid layout with 7 live cards: animated gradient-border hero card with payroll total and threshold bar, donut ring chart breaking down salary by contract type, league rank card, top earner spotlight, salary bars showing years remaining per player, SVG area timeline of cap commitments across 6 seasons, and a contract type stacked bar. Live scrolling ticker with league-wide news. Cursor-following spotlight effect.

### Roster
Full salary table for all 5 teams — sortable by any column (salary, position, name, years), filterable by contract type (Max, Options, Expiring, Rookies). Contract type badges, option pills, year-remaining dot indicators. Switches live when team is changed.

### Trade Simulator
Select any two teams, click players to include in a trade, hit execute. Runs the actual NBA 125%+$100K salary matching rule and returns a legal/illegal verdict with detailed reasoning — new payroll for each team, tax implications, what filler contracts are needed to make an illegal trade work.

### Cap IQ (Natural Language)
A query bar that understands NBA cap questions in plain English. Pre-loaded with 7 deep responses: LeBron opt-out scenarios, Tatum vs. Giannis trade legality, top-paid players league-wide, second apron teams, luxury tax calculations, Warriors cap without Curry, expiring contracts. Suggestion chips for quick exploration.

### Players
Per-player profile pages with team-coloured hero panel, quick stats strip, SVG radar chart across 5 dimensions (PPG/RPG/APG/FG%/turnovers), bio grid (height, weight, age, country, experience, accolades), and a recent game log with W/L badges and colour-coded FG%. Pill picker cycles through every player on the selected team.

---

## Success Metrics I'd Track

| Metric | Target | Why |
|---|---|---|
| **Queries answered without escalation** | North Star: >80% | If Cap IQ can answer 80% of questions without a human, the product has real leverage |
| Daily Active Sessions per licensed seat | >3 sessions/day | Proxy for whether analysts actually use it vs. fall back to Spotrac |
| Trade scenarios modelled per user/week | >10 | Validates the trade sim as a workflow tool, not a novelty |
| Time-to-answer on cap questions | <90 seconds vs. baseline ~15 min | The core efficiency claim; this is the ROI story for enterprise sales |
| Contract renewal rate (annual) | >85% | B2B SaaS health metric; high renewal = product is embedded in workflow |
| NPS (analyst segment) | ≥55 | Analysts talk to each other; NPS drives referral in a small, tight-knit industry |

---

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| NBA data licensing is expensive and complex | Launch with publicly available data; negotiate official data partnership at Series A with demonstrated user base |
| Spotrac or ESPN builds a comparable product | Speed and specialisation are the moat — a media company won't build a B2B decision tool; their incentives are traffic, not workflow efficiency |
| Natural language query hallucinations damage trust | Cap IQ is rules-based for the MVP, not LLM-driven — deterministic answers for known query patterns, fallback to structured data display for unknowns |
| Small addressable market (30 NBA teams) | Adjacent markets are large: G-League, international leagues (EuroLeague, NBL), college NIL deals, and the media/fantasy layer is mass market |
| Data staleness erodes trust | Clear timestamps on all data; "last updated" visible on every card; push notifications when data affecting a licensed team changes |

---

## Why NBA Cap Management Specifically

The NBA salary cap is one of the most complex financial systems in professional sports:
- **Soft cap with hard exceptions** — unlike the NFL's hard cap, the NBA allows teams to exceed the cap via numerous exception types (MLE, BAE, TPE, Bird Rights), creating genuine complexity that rewards expertise
- **High stakes decisions on short timelines** — the trade deadline creates 24 hours of maximum-urgency cap modelling across all 30 teams simultaneously
- **Public data, private insight** — all salary data is publicly available, but the expertise to model scenarios in real time is scarce and expensive to hire
- **Growing analytics culture** — every NBA front office now employs data analysts; they're the natural power users and internal champions for a tool like this

---

## Tech Stack (Prototype)
Single-file HTML/CSS/JS — no dependencies, no build step required. Designed to be portfolio-ready and instantly runnable.

**If built for real:**

| Layer | Stack |
|---|---|
| Frontend | React + TypeScript |
| Data Layer | PostgreSQL (contracts, rosters) + Redis (query cache) |
| NL Query | Fine-tuned LLM on NBA cap rules + deterministic rules engine for known patterns |
| Cap Rules Engine | Node.js — encodes NBA CBA matching rules, exception logic, apron restrictions |
| Real-time Data | Official NBA Stats API + Spotrac data partnership |
| Auth | Auth0 with SSO for enterprise accounts |
| API | GraphQL for B2B embedding and third-party integrations |
| Hosting | AWS with multi-region for low-latency deadline-day traffic spikes |

---

*Everything was created by Rahul Adusumalli.*
