Welcome to the sc-publisher-sub-exp-tool wiki!
# [PriceForge - Smallcase Subscription Pricing Experimentation Tool for Publishers](https://siddhant-sarkar-902.github.io/sc-publisher-sub-exp-tool/)
### Product Requirements Document
**Platform:** smallcase Publisher Platform | **PM Layer:** PM2 Publisher Team
**Version:** 1.0 | **Date:** March 2026

---

## 1. Brief

The product is named **PriceForge** — a self-serve pricing configuration and experimentation layer inside the Publisher Platform that lets SEBI-registered RAs and RIAs run free trials, introductory offers, and A/B price tests on their subscriber-facing smallcase subscriptions — entirely without ops-team intervention. No regulatory dependency is required; this is a pure billing-logic and config-layer addition on top of the existing subscription infrastructure.

---

## 2. Problem Statement

**Product must let publishers configure and run time-limited pricing experiments — trials, intro offers, and A/B price tests — so that first-time subscribers face a lower-commitment entry point and trial-to-paid conversion rate improves.**

### 3.1 Customer / User Signals

Discovery interviews with active publishers and prospective subscribers would surface three converging frustrations:

- **Publishers cannot de-risk a new subscriber's first payment.** A publisher launching a ₹4,999/year smallcase can only present it at full price. There is no mechanism to offer a 14-day free trial, a ₹499 introductory first-month, or even a limited-time 30% launch-week discount — all patterns that are standard in every SaaS product they use personally (Zerodha, Groww, Streak, etc.).
- **First-time subscribers describe the decision as binary and high-stakes.** Reddit threads consistently document users spending 3–6 weeks watching a smallcase before committing to pay, and many abandon entirely. The cognitive cost of paying full price without trial is cited as the primary hesitation — not the absolute amount.
- **Publishers who have tried workarounds (offering free access manually via DMs, collecting bank transfers for intro pricing outside the platform) are violating SEBI compliance terms and creating AML risk** — precisely because the platform gives them no legitimate self-serve alternative.

### 3.2 Internal Data Signals

The following analytics would confirm the problem at scale:

- **Subscriber funnel drop-off rate at the pricing page:** The proportion of users who view a fee-based smallcase's landing page and exit without subscribing is the critical metric. Even a conservative assumption — that 60–65% of interested users don't subscribe because there is no trial option — would translate to thousands of unconverted sessions daily across 100+ active publishers.
- **Subscription cohort churn at Month 1:** Subscribers who joined without a trial or intro period are more likely to be "impulsive regretters" — they churned in Month 1 not because the product failed, but because they never meaningfully experienced it before paying. Subscription event logs would confirm this cohort disproportionately non-renews.
- **Publisher pricing change frequency:** How often do publishers change their subscription price today? Low frequency (most never change it) signals that publishers would experiment more if the tooling existed — static pricing is a proxy for friction, not preference.
- **Support ticket categorisation:** A share of subscriber-initiated support tickets likely requests "is there a trial?" or disputes a first charge. These are a direct tax on ops caused by absent pricing flexibility.

### 3.3 Why This Matters Now

Three external and internal forces converge to make this the right Q1–Q2 2026 initiative:

1. **smallcase crossed ₹106 Cr in FY25 revenue (57% YoY growth).** The business is now large enough that conversion rate improvements compound significantly — a 5% lift in trial-to-paid conversion across the publisher ecosystem represents a meaningful ARPU improvement without any change in CAC.
2. **SEBI's regulatory tightening is reducing publisher supply.** With some RAs and RIAs exiting post-advertising-code circular, subscriber acquisition per remaining publisher must improve to protect aggregate platform GMV. PriceForge is a supply-side moat: publishers who can run trials retain subscribers better and are harder to displace.
3. **Competing platforms (Zerodha Coin, INDmoney, Dezerv) do not offer advisory-layer pricing tools.** Building a native experimentation tool creates a Publisher Platform capability gap that incumbents cannot easily replicate, given their lack of RA/RIA B2B infrastructure.

---

## 3. Problem Validation

| Persona | Role | Volume | Frequency | Behavior | Pain | Why This Priority |
|---|---|---|---|---|---|---|
| **The Growth-Hungry RA** | SEBI-registered Research Analyst, 200–500 subscriber base, 2–5 years on platform | ~40 publishers | Daily active, weekly rebalance | Actively markets on Twitter/YouTube, tracks subscriber count, would A/B test pricing if available | Can't run a launch-week discount without manual workarounds; misses subscriber spikes after viral content | Highest ROI: this persona has existing distribution and would immediately use the tool; every converted trial is a net-new paying subscriber |
| **The New Publisher** | RA/RIA onboarding in last 6 months, <50 subscribers | ~40–50 publishers | Weekly | Uncertain about correct price point; setting prices by guessing at market norms | Has no signal on willingness-to-pay; afraid to price too high; leaves ARPU on the table | Second priority: intro offers + trial help new publishers build initial subscriber base — the most critical bottleneck in the first 90 days |
| **The Fence-Sitting Subscriber** | Retail investor who viewed 1–3 fee-based smallcases, did not subscribe | Unknown (estimated tens of thousands monthly) | Monthly intent visit | Bookmarks smallcases, waits for "a reason to try," compares manager returns without subscribing | No trial mechanism to experience the product before committing full-year fee | This is the direct conversion target — converting even 10–15% of passive viewers with a well-designed trial offering has immediate subscription revenue impact |
| **The Price-Confused Subscriber** | Existing subscriber evaluating renewal; saw a discount advertised elsewhere | ~15–20% of renewal cohort | Pre-renewal | Reads Reddit, compares prices across platforms; sometimes lets subscription lapse hoping for a "deal" | No mechanism for publisher to offer loyal-subscriber discounts or win-back offers | Medium priority: retention through targeted offers is the second conversion motion after acquisition |
| **The Platform Operations Team** | smallcase internal team managing publisher relationships and revenue | Internal | Weekly | Manually assists publishers who want to run promotions; high ops overhead | Every pricing change requires team involvement; no self-serve | Internal efficiency gain: enabling self-serve directly reduces ops overhead and time-to-go-live for publisher pricing changes |

**Primary Target Segment:** The Growth-Hungry RA and the Fence-Sitting Subscriber form the dual-sided beachhead. Publishers in this cohort have existing audiences and would immediately deploy pricing experiments. Their subscriber acquisition success creates a compounding ARPU effect that benefits both the publisher (more revenue) and smallcase (higher rake from subscription fees). They are also the most vocal advocates inside the publisher community — successful tooling adoption here will pull the New Publisher cohort as a natural second wave.

---

## 4. Solution (P0 → P2 Sequence)

| Priority | Solution | What It Does | Why Prioritised Here |
|---|---|---|---|
| **P0** | **Trial Period Configuration** | Publisher can configure a time-limited free trial (7-day or 14-day) that gates subscription access after the trial without requiring full payment upfront; trial-to-subscription conversion is automated at trial end via eNACH mandate capture at trial start | Smallest shippable unit; delivers core value (lowering the first-subscription barrier) with no dependency on A/B infrastructure; uses existing eNACH mandate flow |
| **P1** | **Introductory Pricing Module** | Publisher can set a discounted first-period price (e.g., ₹99 for Month 1, then ₹499/month thereafter) with a configurable duration and auto-escalation to standard price; intro offer visible on the subscriber's pricing card with countdown | Depends on P0's mandate-capture flow; adds the "low-entry price" conversion lever for publishers who prefer a paid trial over a free trial |
| **P2** | **A/B Price Test Runner** | Publisher configures two price variants (e.g., ₹2,999/year vs. ₹3,999/year), sets traffic split (50/50 default), and views a live dashboard showing conversion rate, ARPU, and statistical significance per variant; winning variant can be promoted with one click | Depends on P0+P1 infrastructure being stable; requires sample size logic and statistical significance engine — moderately more complex than P0/P1, but entirely internal |

---

## 5. Detailed Product Requirements — User Stories

| Bucket | User Story | Remarks |
|---|---|---|
| **BE: Trial Configuration Engine** | As a publisher, I want to enable a free trial of 7 or 14 days for my smallcase subscription so that prospective subscribers can experience the product before committing payment | eNACH mandate must be captured at trial start; mandate activated automatically at trial-end if user doesn't cancel; SEBI MITC disclosure must be shown at trial enrollment confirming auto-conversion terms |
| **BE: Trial Configuration Engine** | As a publisher, I want to set a trial eligibility rule (e.g., first-time subscribers only, not applicable to re-subscribers) so that existing or lapsed subscribers cannot exploit the trial mechanism | Rule engine: check subscriber history table against demat/PAN identifier before surfacing trial CTA; edge case — user with same PAN on different broker account should be blocked |
| **BE: Intro Pricing Engine** | As a publisher, I want to configure an introductory price for the first billing cycle (e.g., ₹99 for Month 1) with auto-escalation to my standard price so that price-sensitive subscribers have a low-commitment entry point | Two-phase billing logic: Phase 1 charge at intro price; Phase 2 auto-transition to standard price without user action required; user must be notified 3 days before Phase 2 triggers |
| **BE: Intro Pricing Engine** | As a publisher, I want to set an expiry date on my intro offer (e.g., valid until 31 March 2026) so that I can run time-bound campaigns | Expiry enforced server-side; if subscriber lands after expiry, standard price is shown; in-flight subscriptions already on intro pricing are not retroactively affected |
| **BE: A/B Test Runner** | As a publisher, I want to configure two price variants and assign a traffic split percentage so that I can test conversion rates across different price points | Traffic split must be cookie/session-consistent (same user always sees same variant); variant assignment stored server-side keyed to user session token, not browser cookie, to prevent manipulation |
| **BE: A/B Test Runner** | As a publisher, I want the system to automatically calculate statistical significance of conversion rate differences between my two price variants so that I know when a winner is conclusive | Use two-proportion z-test at 95% confidence interval; minimum sample size guidance displayed before test launch (e.g., "You need ~400 visitors per variant to detect a 2% conversion lift") |
| **BE: Billing/Subscription Config Layer** | As the platform, I want all pricing experiment configurations to version-stamp every subscriber's price-at-enrollment so that billing reconciliation is accurate across mixed pricing cohorts | Subscription record schema: add `enrolled_price`, `pricing_experiment_id`, `variant_id` fields; these must never be retroactively modified by future price changes |
| **FE: Publisher Config UI** | As a publisher, I want a Pricing Experiments tab inside the Publisher Dashboard where I can create, activate, pause, and end trials, intro offers, and A/B tests without any support team intervention | UI states: Draft → Active → Paused → Ended; only one experiment type can be active per smallcase at a time; conflict guard prevents launching a trial and intro offer simultaneously on the same smallcase |
| **FE: Publisher Config UI** | As a publisher, I want to preview how my pricing card will appear to subscribers before activating an experiment so that I can validate the messaging before going live | Preview mode renders the subscriber-facing pricing card exactly as it will appear; includes countdown timer for time-limited offers, "Free Trial" CTA styling, and MITC disclosure placement |
| **FE: Subscriber-Facing Pricing Card** | As a prospective subscriber, I want to clearly see when a trial or introductory offer is available and understand the post-trial/intro pricing so that I can make an informed decision without hidden charges | Subscriber pricing card must show: (a) trial/offer badge, (b) post-trial standard price prominently, (c) "No charge today" or "₹99 today, then ₹499/month" copy as appropriate; SEBI disclosure text required inline |
| **FE: A/B Results Dashboard** | As a publisher, I want to see a live dashboard showing conversion rates, ARPU, and statistical significance per variant so that I can make a data-informed decision on which price to standardise on | Chart: conversion rate time-series per variant; table: total sessions, subscriptions, ARPU, revenue per variant; significance meter: visual progress bar toward 95% confidence; "Promote Winner" CTA locked until significance reached |
| **Notifications / Auth** | As a publisher, I want to receive an email and in-app notification when my A/B test has reached statistical significance so that I don't need to check the dashboard daily | Notification trigger: significance crossed; content: variant winner, conversion rate delta, recommended action; notification preference configurable (email, in-app, both) |
| **Notifications / Auth** | As a subscriber enrolled in a trial, I want a reminder 24 hours before my trial ends and before my first full-price charge so that I'm not surprised | Push notification + email 24h before trial expiry; explicit opt-in/opt-out button in the notification; cancellation flow accessible directly from notification CTA |
| **Analytics / Feedback Loop** | As the Publisher Team PM, I want platform-level analytics on experiment adoption, trial-to-paid conversion rate by publisher cohort, and ARPU delta for intro-pricing subscribers vs. control | Internal analytics dashboard (not publisher-facing); metrics: # active experiments by type, aggregate trial conversion rate, intro pricing ARPU vs. standard ARPU, % of publishers who have run ≥1 experiment |

---

## 6. Success Metrics

### 7.1 Primary Outcome Metrics — Did the Problem Get Solved?

| Metric | What It Measures | Why Leadership Cares | How to Measure | Target |
|---|---|---|---|---|
| **Trial-to-Paid Conversion Rate** | % of subscribers who complete a free trial and auto-convert to a paying subscription | Direct proof that PriceForge reduces the first-subscription friction and grows subscription revenue | Trial end events / trial start events, by publisher cohort | ≥45% within 90 days of GA (industry SaaS benchmark: 15–40%; wealthtech users are higher-intent) |
| **ARPU Uplift for Intro-Pricing Subscribers** | Average 12-month revenue per subscriber enrolled via intro pricing vs. control (direct-to-full-price) | Proves intro pricing acquires subscribers who are retained at equivalent LTV — not just bargain hunters who churn | 12-month revenue tracked per subscriber cohort by enrollment type | No statistically significant ARPU degradation vs. control cohort at 6-month mark |
| **Publisher Experiment Adoption Rate** | % of active publishers who have launched ≥1 experiment within 60 days of GA | Validates the tool is discoverable and usable without training intervention | # publishers with ≥1 experiment / total active publishers | ≥30% of active publishers within 60 days of GA |

### 7.2 Adoption & Behaviour Metrics

| Metric | What It Measures | Why Leadership Cares | How to Measure | Target |
|---|---|---|---|---|
| **Subscriber View-to-Enroll Rate (Trial vs. No Trial)** | % of pricing page views that result in a subscription, split by trial-enabled vs. standard | Isolates PriceForge's direct impact on top-of-funnel conversion | Subscription start events / pricing page view events, by experiment flag | +8–12 percentage point lift vs. no-trial baseline |
| **Trial Cancellation Rate** | % of trial subscribers who cancel before conversion | If too high (>60%), trial is attracting wrong segment or product value isn't being demonstrated | Cancel events during trial / trial start events | <40% cancellation rate at steady state |
| **A/B Test Completion Rate** | % of A/B tests started that reach statistical significance before being manually ended | Tells us whether publishers are running tests correctly or aborting prematurely | Tests reaching significance / tests started | ≥50% of tests reach significance |

### 7.3 Product Health Metrics

| Metric | What It Measures | Why Leadership Cares | How to Measure | Target |
|---|---|---|---|---|
| **Trial-to-Charge Error Rate** | % of trial end events where eNACH charge fails or fires incorrectly (double charge, missed charge) | Billing errors in a financial product create regulatory and trust risk | Payment failure events / trial-end events | <0.1% error rate |
| **Experiment Config UI Drop-Off Rate** | % of publishers who start configuring an experiment but don't publish it | If >40%, the UI has usability friction that needs iteration | Publish events / experiment-draft-started events | <30% drop-off from draft to publish |
| **p99 Pricing Card Load Time** | 99th percentile load time for the subscriber-facing pricing card with experiment logic | Experiment config must not degrade checkout conversion due to latency | Synthetic monitoring on pricing card endpoint | <400ms p99 |

---

## 7. Release Strategy

| Phase | Name | Scope | Goals | Exit Criteria |
|---|---|---|---|---|
| **Phase 1** | Internal Alpha | 5 hand-selected publishers (Growth-Hungry RAs with 200+ subscribers) + smallcase internal team | Validate trial flow end-to-end: eNACH capture, trial-end auto-conversion, MITC disclosure; catch billing edge cases | Zero billing errors in 100+ trial events; publisher config completes without ops intervention; subscriber receives correct trial-end notification |
| **Phase 2** | Design-Partner Beta | 20–30 publishers across trial, intro pricing, and A/B test types; beta invite-only | Measure trial-to-paid conversion lift vs. matched control group of non-beta publishers; validate A/B significance engine accuracy | Trial-to-paid conversion ≥40% in beta cohort; statistical significance engine validated against manual z-test calculation; no SEBI compliance flags raised on MITC disclosure language |
| **Phase 3** | GA (Gated Rollout) | All 100+ active publishers with phased enablement (10% → 50% → 100% over 3 weeks) | Full adoption at scale; platform-level analytics operational; publisher support documentation live | ≥25% of publishers have launched ≥1 experiment; trial-to-paid conversion uplift statistically significant vs. pre-GA baseline; p99 pricing card load time <400ms at full traffic |
| **Phase 4** | Default-On | New publishers auto-enrolled with a recommended trial template on onboarding | Reduce time-to-first-experiment for new publishers; establish trials as the standard go-to-market motion | ≥70% of new publishers activate the pre-configured trial template within 14 days of onboarding |

---

```

**Key Architectural Decisions:**

- **Experiment configuration is versioned and immutable post-activation.** Once a subscriber enrolls in a trial or intro offer, the configuration that governed their enrollment is frozen. This is a billing integrity requirement — any changes to the experiment (e.g., publisher switches from 14-day to 7-day trial) only affect future enrollees, never in-flight subscribers.
- **Variant assignment in A/B tests is server-side, session-keyed, not cookie-based.** Cookie-based assignment can be manipulated (clearing cookies to cycle between variants) and would contaminate experiment results. Server-side keying to authenticated user session ensures variant consistency and audit-trail integrity.
- **Pricing Resolution Service sits between the Publisher Config and the subscriber-facing Pricing Card.** This ensures the pricing card always reflects the live experiment state correctly — no stale pricing due to client-side caching — which is critical for limited-time countdown offers.
- **Statistical significance uses two-proportion z-test computed server-side, not client-side.** Browser-based significance calculations are susceptible to peeking bias (publishers checking early and acting on non-significant results). Server-side computation with a minimum sample size gate and a "significance lock" prevents premature winner promotion.
- **Billing schema addition is additive, not destructive.** `enrolled_price`, `pricing_experiment_id`, and `variant_id` are new nullable fields on the existing subscription record. Existing subscriptions (no experiment) have null values in these fields — no migration required, no existing billing logic disrupted.

---

## 9. Future Scope

Once P0–P2 are live and publisher adoption has stabilised, the following extensions become viable:

- **Cohort-triggered offers:** Automatically surface a win-back trial to subscribers who lapsed within the last 30 days — triggered by the subscription expiry event in the existing event bus, no new infrastructure required.
- **Publisher-to-publisher benchmarking:** Aggregate (anonymised) trial conversion rate data across publishers by smallcase category, so publishers can benchmark their conversion rate against peers. Transforms PriceForge from a configuration tool into a growth intelligence surface.
- **Coupon / referral code engine:** Extend the intro pricing module to support publisher-generated coupon codes that can be shared in newsletters, social media, or influencer campaigns — creating a viral subscriber acquisition loop without any CAC increase.
- **Programmatic SEBI MITC disclosure templates:** Pre-built, SEBI-compliant disclosure language for each experiment type (trials, intro pricing, A/B tests) that publishers select from, removing the compliance burden of writing their own disclosure language — and reducing smallcase's legal review overhead.

---




