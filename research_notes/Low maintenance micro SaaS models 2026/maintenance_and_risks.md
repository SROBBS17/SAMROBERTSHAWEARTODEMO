# What makes a micro-SaaS genuinely low-maintenance (or not) for a solo founder, 2025–2026

Method note: these notes come from web search result summaries. Direct page fetches failed for several primary sources because their domains are blocked in this research environment: tylertringas.com, escape.tech, lemonsqueezy.com and freemius.com. Where a figure comes from a secondary write-up and I could not open the primary page, the note says so. Most "hours per week" evidence is founder anecdote or blog estimate, not survey data.

## 1. Hours per week once stable, and what the time goes on

### Takeaway
The most-cited planning range for a mature micro-SaaS is about 5–15 hours a week, with sub-5-hour businesses existing but uncommon. The work is mainly support, small updates and marketing. Time tends to rise with MRR and spikes during incidents, platform changes and launches. For about £2k/month (~$2.5k MRR), anecdotes and the one benchmark table suggest roughly 5–10 hours a week, but none of these figures are rigorous.

### Cited Findings
- A guide says a mature micro-SaaS "can run on 5–15 hours/week — primarily support tickets, occasional updates, and marketing". Its benchmark table gives 5–10 h/week at $3k MRR, 10–20 at $8k and 15–30 at $15k. The table cites no source, so treat it as an estimate. — [Freemius: Lean Micro-SaaS Tech Stack 2026 (via search summary)](https://freemius.com/blog/?p=26127)
- One founder keeps support to 2–3 h/week by handling customer contact personally. Another advises publishing support hours so replies can be batched. — [Indie Hackers: solo SaaS founders don't need more hours](https://www.indiehackers.com/post/solo-saas-founders-don-t-need-more-hours-they-need-this-b63b00bb9d)
- The same set of sources estimates that self-hosting to save about $50/month adds 5–20 hours a month of maintenance for a solo founder. — [Freemius (via search summary)](https://freemius.com/blog/?p=26127)
- One developer capped micro-SaaS work at 15–20 hours a month alongside other commitments and suggested about 15 h/week as a manageable ceiling for founders with jobs. — [DEV: Solo Founder Playbook](https://dev.to/truongpx396/the-solo-founder-playbook-zero-hero-3j7d)
- Evidence from listings: newsletter digests of Acquire.com-style listings report owner time of about 24 h/week (a $990k asking price), about 10 h/week (a Shopify-app business) and 2–3 h/week (a competitor-tracking SaaS). — [The Business Inquirer #053](https://thebusinessinquirer.substack.com/p/the-business-inquirer-053); [#100](https://thebusinessinquirer.substack.com/p/the-business-inquirer-100); [#058](https://thebusinessinquirer.substack.com/p/the-business-inquirer-058)
- Buyer and seller guides say most micro-SaaS products need under 20 h/week of owner time. Buyers look for businesses needing under 5 h/week, and such businesses (run by one technical operator in under 10 h/week) sell for roughly 2.5–4.2x annual profit. — [Exitbid: sell micro SaaS side project](https://exitbid.io/blog/sell-micro-saas-side-project); [DEV: how to buy a micro-SaaS](https://dev.to/alexcloudstar/how-to-buy-a-micro-saas-a-practical-acquisition-guide-43b4)
- A Blind poster's B2C mobile app makes about $750 MRR on under $100/month of AWS. It took about 20 h/week for 1–2 months to build and now needs "a few hours a week". — [Blind: anyone making with a side gig](https://www.teamblind.com/post/anyone-making-with-a-side-gig-7x1bwtba)
- One blog argues that 20 h/week on top of a 40-hour job leads to burnout in about 3 months, and recommends dropping to 5–10 h/week once established. It also says "$2,000 MRR maintained at 5 hours/week is infinitely better than one at $3,500 MRR that you abandon because you're burned out." This is opinion, not data. — [Invisible Exit: 20 hours a week](https://invisibleexit.com/hours/20-hours-per-week)
- An Indie Hackers post describes about 6 h/week for roughly $70k/yr, but the business is a paid membership community, not a typical SaaS. — [Indie Hackers: lifestyle-first approach to passive income](https://www.indiehackers.com/post/a-lifestyle-first-approach-to-passive-income-61493c8c14)
- A vendor-written dev.to article claims $50k/yr from about 2 h/week. It is promotional and unverified. — [DEV/Teamcamp](https://dev.to/teamcamp/the-side-project-formula-how-2-hours-weekly-built-my-50k-passive-income-stream-3gho)

### Inferences
- Plan for about 5 h/week of baseline maintenance at £2k/month, with occasional 10–20-hour weeks for incidents, migrations or platform changes. Truly "2 hours a week" claims are mostly outliers or promotional.
- Being able to batch work matters a lot to someone with a full-time job. Products whose problems can wait 24 hours (async, non-critical, B2B office-hours customers) fit; products with real-time or uptime-critical expectations do not.
- Low-hours businesses carry a sale premium, so designing for low maintenance also raises exit value.

### Gaps
- I found no survey data (for example MicroConf State of Independent SaaS or Indie Hackers polls) breaking hours down by category (support, bugs, infrastructure, billing, marketing, platform changes). The breakdown above is qualitative.
- I found no reliable numbers on support tickets per 100 customers for micro-SaaS. The 2–3 h/week support figure is anecdote.
- Reddit threads (r/SaaS, r/microsaas) did not surface in search results, and Tyler Tringas's "long, slow SaaS grind" chapter could not be fetched (blocked domain).

## 2. Product characteristics: low-maintenance vs high-maintenance

### Takeaway
B2B, higher price points, self-serve onboarding, few fragile integrations and no per-use variable costs make for the lowest maintenance. B2C, low prices, platform-hosted distribution (Shopify, Chrome) and AI inference-heavy products bring more churn, more support per pound of revenue and more externally imposed work.

### Cited Findings
- Rob Walling said MicroConf "probably wouldn't fund a B2C business", calling B2C a "catastrophic decision" because of bad economics, high churn, low achievable prices and high support. — [Indie Hackers: Rob Walling interview](https://indiehackers.com/post/rob-walling-on-the-small-steps-he-took-to-get-from-side-hustler-to-indie-hacking-legend-yLYxcgaSAaseqwu8R7ry)
- MicroConf says B2C SaaS customers are more price-sensitive, pay much less and churn much more than B2B customers. — [MicroConf: B2B vs B2C SaaS](https://microconf.com/latest/b2b-saas)
- A summary of a Walling talk says consumers rarely pay more than $10–15/month. Reaching $8k MRR takes about 100 B2B customers at $80 versus about 1,000 B2C customers at $8, which means 10x the customer count to support. — [gist.ly summary of MicroConf video](https://gist.ly/youtube-summarizer/b2b-vs-b2c-saas-which-model-is-more-profitable)
- Walling has softened somewhat. A podcast episode discusses a B2C "step two" product with about 6% monthly churn at $6/month. — [Startups for the Rest of Us ep. 841](https://www.startupsfortherestofus.com/episodes/episode-841-one-time-payments-growing-a-step-2-business-positioning-and-more-listener-questions-rob-solo); [MicroConf Tactics: Why to Avoid B2C SaaS](https://www.audible.co.uk/podcast/MicroConf-Tactics-Why-to-Avoid-B2C-SaaS-at-All-Costs/B0FSDML812)
- Shopify releases a new API version every quarter and recommends upgrading every quarter. Deprecations are applied retroactively, and apps still using unsupported resources after the deadline are delisted from the App Store. Some surfaces (Ajax API, App Bridge, Catalog API) are unversioned and "may change at any time". — [Shopify API versioning docs](https://shopify.dev/docs/api/usage/versioning)
- Flat-fee AI products carry per-request cost, so "one viral user can wipe out the profit margins of a flat-fee wrapper". — [Indie Hackers: uncomfortable truth about AI tool pricing in 2026](https://www.indiehackers.com/post/the-uncomfortable-truth-about-ai-tool-pricing-in-2026-92944b6a4d)
- An Indie Hackers founder at $211 MRR found through a customer complaint that they were losing money on every scan. — [Indie Hackers post](https://www.indiehackers.com/post/211-mrr-a-customer-complaint-exposed-that-i-was-losing-money-on-every-scan-876a611474)

### Inferences
- Low-maintenance profile: B2B or prosumer at £20–100+/month, so £2k/month needs only about 20–100 customers. It also has self-serve signup and Stripe/MoR checkout, a simple CRUD or scheduled-job core with no real-time or collaboration features, no user-generated public content (which brings moderation, abuse and takedown requests), one or zero third-party API dependencies on stable, versioned APIs, and either low data sensitivity or no stored PII beyond email.
- High-maintenance profile: B2C at under £10/month (so hundreds of customers, and support and churn scale with headcount), marketplace-distributed apps (Shopify quarterly API upgrades and review, Chrome Web Store policy), scraping or unofficial APIs, real-time or uptime-critical workflows, UGC, health or finance data, and unbounded per-use AI inference on flat pricing.
- Customer count is the hidden lever. Support load scales roughly with the number of customers, not revenue, so pricing higher cuts maintenance directly. This is an inference from Walling's arithmetic, not measured data.

### Gaps
- I found no quantitative comparison of B2B versus B2C support tickets per customer.
- I found no data on how much time Shopify app developers spend on quarterly API upgrades.

## 3. Risks that turn "passive" SaaS into a time sink

### Takeaway
The biggest risks are externally imposed: platform policy and API changes (Chrome Web Store removals, Shopify delisting, OpenAI API sunsets), payment-provider churn (Lemon Squeezy being folded into Stripe Managed Payments), failed payments (roughly 20–40% of churn), AI cost abuse, and UK GDPR obligations. Each can arrive with a deadline you do not control, which is the opposite of passive.

### Cited Findings
**Platform dependency**
- Chrome Web Store, May 2026: developers report extensions pulled for "Spam policy" without clear explanation, including one with about 30,000 users, 150+ reviews and 2 years in the store. — [Chromium Extensions group](https://groups.google.com/a/chromium.org/g/chromium-extensions/c/m9V8BJOgTEg)
- Extensions using the AppBox monetisation service were removed over about a month (violation "Yellow Nickel"). — [Chromium Extensions group thread](https://groups.google.com/a/chromium.org/g/chromium-extensions/c/onqRiZqGvy0)
- An October 2025 removal letter gave a countdown to publish a compliant version or be removed. — [Chromium Extensions group thread](https://groups.google.com/a/chromium.org/g/chromium-extensions/c/Vpo4Jsx7grA)
- A screenshot extension with about 4M users was removed, then restored after the developer worked with Chrome staff (the developer's own account). — [Indie Hackers](https://www.indiehackers.com/post/google-removed-our-4m-user-chrome-extension-this-is-what-happened-and-how-we-fixed-it-851c785b10)
- Manifest V3 policy prohibits remotely hosted code. — [Chrome Web Store troubleshooting](https://developer.chrome.com/docs/webstore/troubleshooting)
- OpenAI gave notice on 26 August 2025 and shut the Assistants API down on 26 August 2026, forcing migration to the Responses API. A third-party write-up also lists 30 November 2026 for reusable prompt objects (unverified). Azure OpenAI retired Assistants on the same date. — [OpenAI Assistants migration guide](https://developers.openai.com/api/docs/assistants/migration); [OpenAI community thread](https://community.openai.com/t/assistants-api-beta-deprecation-august-26-2026-sunset/1354666); [DEV migration plan](https://dev.to/mr_manushukla/openai-assistants-api-shuts-down-26-august-2026-a-3-week-migration-sprint-plan-596b)
- Shopify delists apps that miss deprecation deadlines (see Section 2). — [Shopify versioning docs](https://shopify.dev/docs/api/usage/versioning)

**Payment provider churn (merchant of record)**
- Stripe bought Lemon Squeezy in 2024. — [PYMNTS](https://www.pymnts.com/acquisitions/2024/stripe-purchases-payments-processor-lemon-squeezy/)
- Stripe Managed Payments is provided by Stripe's affiliate Lemon Squeezy LLC, which acts as merchant of record. The terms page is still labelled "Preview". — [Stripe Managed Payments terms](https://stripe.com/nz/legal/managed-payments)
- Stripe announced it in May 2025 as a private preview. — [Michael Tsai blog](https://mjtsai.com/blog/2025/05/20/stripe-managed-payments/)
- Lemon Squeezy's January 2026 update says it aims to help users migrate to Stripe Managed Payments (per search summary; page not fetchable). — [Lemon Squeezy 2026 update](https://www.lemonsqueezy.com/blog/2026-update)
- A competitor's blog reports that migrating merchants get a 1.5% Managed Payments fee until 1 December 2027, and that Lemon Squeezy payments end on 31 March 2027. This is unverified against Stripe and needs checking. — [Freemius: Lemon Squeezy alternative](https://freemius.com/lemon-squeezy-alternative/)
- Standard Managed Payments pricing is about 3.5% on top of processing fees. — [DEV fee comparison 2026](https://dev.to/jettfu/stripe-vs-paddle-vs-lemon-squeezy-fee-comparison-2026-2c77)

**Failed payments / involuntary churn**
- Involuntary churn is attributed as 20–26% of B2B SaaS churn (citing a Recurly 2025 benchmark, which I could not verify), and 20–40% elsewhere. — [Antom merchant playbook](https://www.antom.com/merchant-playbook/involuntary-churn); [Chargebee glossary](https://www.chargebee.com/resources/glossaries/what-is-involuntary-churn/index.html)
- Subscription companies lose around 9% of MRR on average to involuntary churn. — [Baremetrics](https://baremetrics.com/blog/involuntary-churn)
- Another vendor puts the loss at 5–9%. — [Freemius: reduce failed payments](https://freemius.com/blog/reduce-saas-failed-payments/)
- Smart retries are reported to recover 68% of failed payments versus 23% with a single retry. This is Recurly-attributed via secondary sources and unverified. — [DEV: how to recover failed payments 2026](https://dev.to/tahseen_rahman/how-to-recover-failed-payments-and-reduce-saas-churn-2026-guide-3mi8)
- Expired cards are said to cause 42% of failures (Recurly 2025, secondary). — [Kaplan: 55 SaaS payment statistics 2025](https://www.kaplancollectionagency.com/news/subscription-facts-55-saas-and-b2b-payment-statistics-for-2025/)

**AI inference costs and fraud**
- Stripe research reported by Fortune (September 2026) found that more than 1 in 6 sign-ups at AI companies are linked to multi-account abuse. — [Fortune: AI unit economics, token theft](https://fortune.com/2026/09/28/ai-unit-economics-token-theft-stripe/)
- Rate limits cap request counts, not cost. One free user uploading a long document produced an $18 cost in a week. Recommended fixes are a provider-side spend cap, per-user token budgets and tight free tiers. — [Freemius: AI API cost protection](https://freemius.com/blog/ai-api-cost-protection)
- Indie hackers report $1,000+ surprise AI bills, and one founder writes that per-day request limits alone were "a path to bankruptcy". — [Indie Hackers: safety-first LLM gateway](https://www.indiehackers.com/post/i-saw-indie-hackers-getting-1-000-ai-bills-so-i-built-a-safety-first-llm-gateway-and-you-can-steal-the-patterns-f290cb4c10); [Indie Hackers: Cotel](https://www.indiehackers.com/post/i-thought-limiting-users-to-n-requests-per-day-was-enough-for-cotel-turns-out-it-s-a-path-to-bankruptcy-63d3502470)
- Bring-your-own-key (BYOK) models are used to remove inference cost exposure. — [DEV: BYOK SaaS engine](https://dev.to/blyxxa/why-i-built-a-bring-your-own-key-saas-engine-on-wordpress-100-margins-5c3)

**UK data protection**
- The ICO data protection fee rose in February 2025. Tier 1 (micro: turnover up to £632k or no more than 10 staff) went from £40 to £52/year, Tier 2 to £78 and Tier 3 to £3,763, with a £5 direct debit discount. Changes require legislation. — [GOV.UK consultation outcome](https://gov.uk/government/consultations/data-protection-fee-regime-proposed-changes/outcome/data-protection-fee-regime-government-response); [Lewis Silkin](https://www.lewissilkin.com/insights/2025/02/06/fee-payable-to-the-ico-to-increase-in-february-102jzb9)
- Sole traders processing personal data must pay unless exempt. — [GOV.UK: how much it costs](https://www.gov.uk/data-protection-register-notify-ico-personal-data/how-much-it-costs); [ICO fee guidance](https://ico.org.uk/for-organisations/advice-for-small-organisations/getting-started-with-gdpr/data-protection-fee-what-you-need-to-do/)
- One guide states a £400 Tier 1 fixed penalty for non-payment. I could not confirm this from an official source. — [Briffa](https://www.briffa.com/blog/ico-fees-and-gdpr-fines-for-small-businesses-and-sole-traders/)

### Inferences
- Every external dependency (marketplace, LLM provider, payment provider) carries a recurring, deadline-driven migration cost of several days every 12–24 months, judging by the 2025–2026 examples: OpenAI Assistants with 12 months' notice, Lemon Squeezy to Stripe Managed Payments, and Shopify quarterly. For someone with a full-time job, these forced migrations are the main threat to "low maintenance".
- Chrome extensions carry abrupt, poorly explained removal risk that cannot be scheduled around, which makes them a poor primary revenue base for a low-attention founder.
- For £2k/month, involuntary churn of around 5–9% of MRR (about £100–180/month) is significant. Turning on automated dunning (Stripe Smart Retries or MoR equivalents) is a one-off setup that removes a recurring task.
- An AI feature on flat pricing should have hard spend caps, per-user budgets and signup fraud checks from day one, or use BYOK.

### Gaps
- I found no verified data on chargeback or fraud rates for small SaaS specifically.
- I found no UK-specific data on GDPR subject access request volumes or time costs for micro-SaaS. The UK Data (Use and Access) Act 2025 changes were not researched here.
- I could not verify the Lemon Squeezy shutdown date and migration fee terms from primary sources.
- Anthropic API deprecation history was not researched.

## 4. Tooling and stacks to minimise ops (2025–2026)

### Takeaway
The common pattern is managed hosting, a merchant of record for payments and tax (Paddle, Lemon Squeezy, or now Stripe Managed Payments), automated dunning, and AI first-line support priced per resolution or flat. I found little hard data on stacks; most sources are vendor blogs.

### Cited Findings
- A merchant of record handles global VAT and sales tax on the seller's behalf. Lemon Squeezy was the indie favourite from 2021, but commentators see a shift toward enterprise sellers since the Stripe acquisition. — [Airwallex: Lemon Squeezy vs Stripe](https://www.airwallex.com/uk/blog/lemon-squeezy-vs-stripe-comparison); [Payhip: Lemon Squeezy alternatives](https://payhip.com/blog/lemon-squeezy-alternatives/)
- Fees: Stripe Managed Payments is about 3.5% on top of Stripe processing. A 2026 comparison of Stripe, Paddle and Lemon Squeezy is available. — [DEV fee comparison 2026](https://dev.to/jettfu/stripe-vs-paddle-vs-lemon-squeezy-fee-comparison-2026-2c77)
- Intercom Fin costs $0.99 per outcome with a minimum commitment (about 50 outcomes, roughly $49.50/month) and no seat cost when used standalone. On Intercom seat plans it is charged on top of $29+/seat. — [Intercom pricing](https://www.intercom.com/pricing?re=true); [Featurebase: Fin AI pricing 2026](https://www.featurebase.app/blog/fin-ai-pricing.md)
- AI resolutions run about $0.99–1.50 versus about $10–15 for a human-handled case. — [Featurebase](https://www.featurebase.app/blog/fin-ai-pricing.md)
- Gleap (a competitor, so biased) offers a $149/month flat plan plus about $0.02 per AI response. — [Gleap](https://www.gleap.io/blog/intercom-fin-ai-pricing-2026)
- Self-hosting to save about $50/month costs 5–20 h/month of maintenance (estimate). — [Freemius stack article (search summary)](https://freemius.com/blog/?p=26127)

### Inferences
- At around 50 customers, per-resolution AI support at a $49.50/month minimum is probably overkill. A docs page plus a cheap LLM-based help widget or simply email, batched twice a week, is likely enough. Revisit above about 200 customers.
- A UK solo founder with a job benefits most from a merchant of record: no VAT/OSS or US sales tax registrations, and the MoR handles refunds and chargebacks. The trade-off is roughly 3.5–5% fees and the platform churn risk noted in Section 3.

### Gaps
- I found no survey of which hosting, monitoring or error-tracking tools solo founders actually use in 2025–2026. The Freemius stack article was blocked, so its specific tool list could not be extracted.
- I found no measured data on how much AI support agents reduce founder hours for micro-SaaS.

## 5. Maintenance risks specific to AI-coded products

### Takeaway
Independent 2025–2026 studies consistently find that AI-generated apps ship with security gaps, especially missing authorisation, CSRF and row-level security, plus exposed secrets and SSRF. A Tenzai test found Claude Code produced the most critical flaws of five agents. Repeated AI iteration can make security worse, so an AI-built SaaS needs deliberate security review and tests, or it becomes a liability rather than a low-maintenance asset.

### Cited Findings
- Tenzai (testing in December 2025, published January 2026) had Claude Code, Codex, Cursor, Replit and Devin each build the same 3 apps (15 apps in total) and found 69 vulnerabilities. Only Claude Code (4), Devin (1) and Codex (1) produced critical-rated flaws. Every agent introduced SSRF in the relevant test. "All the coding agents, across every test we performed, failed miserably when it came to security controls." Agents lack business-logic "common sense". — [InfoWorld](https://www.infoworld.com/article/4116937/output-from-vibe-coding-tools-prone-to-critical-security-flaws-study-finds-2.html); [SecurityWeek](https://www.securityweek.com/vibe-coding-tested-ai-agents-nail-sqli-but-fail-miserably-on-security-controls/)
- @IT reports exploitable-vulnerability totals of 16 for Claude Code and 13 each for Codex, Cursor and Replit. — [@IT (Japanese)](https://atmarkit.itmedia.co.jp/ait/articles/2602/09/news029.html)
- A secondary write-up says the SaaS-style prompt included registration, login and Stripe subscriptions, and zero apps implemented CSRF protection. — [DEV: 69 vulnerabilities](https://dev.to/hari_prakash_b0a882ec9225/vibe-coding-security-69-vulnerabilities-found-in-ai-generated-apps-is-yours-safe-5hcn)
- Escape.tech (October 2025) scanned more than 5,600 public vibe-coded apps and found 2,000+ high-impact vulnerabilities, 400+ exposed secrets (API keys, tokens) and 175 instances of exposed PII, including medical records and IBANs. — [Escape.tech methodology](https://escape.tech/blog/methodology-how-we-discovered-vulnerabilities-apps-built-with-vibe-coding/); [VentureBeat](https://venturebeat.com/security/vibe-coded-apps-shadow-ai-s3-bucket-crisis-ciso-audit-framework)
- CVE-2025-48757 (May 2025): Lovable-generated apps that did not implement Supabase Row Level Security. — [DEV: vibe coding is shipping CVEs](https://dev.to/precogs_ai/vibe-coding-is-shipping-cves-the-security-crisis-no-one-is-talking-about-loudly-enough-33k5)
- Veracode's 2025 GenAI Code Security Report found that 45% of AI-generated code samples failed security tests (over 70% for Java). This is reported secondarily. — [Kaspersky](https://www.kaspersky.com/blog/vibe-coding-2025-risks/54584/)
- A 2025 study found 37% more critical vulnerabilities after five rounds of AI iteration (secondary report). — [Kaspersky](https://www.kaspersky.com/blog/vibe-coding-2025-risks/54584/); [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-generated-code-vulnerability-surge-2026/)
- Georgia Tech's "Vibe Security Radar" (from May 2025) tracks CVEs attributable to AI coding tools, and its researchers describe the count as a floor. — [Georgia Tech](https://www.cc.gatech.edu/external-news/security-researchers-sound-alarm-vulnerabilities-ai-generated-code)
- An academic paper on vibe coding in practice discusses technical debt and guidelines for sustainable use. — [arXiv 2512.11922](https://arxiv.org/pdf/2512.11922)
- Prompt-injection attacks on agentic coding editors are a further risk to the developer's own machine and secrets. — [arXiv 2509.22040](https://arxiv.org/html/2509.22040v1)

### Inferences
- For a Claude Code-built SaaS, the main maintenance risk is latent security debt in authentication, authorisation and multi-tenancy, plus leaked keys, surfacing later as an incident. An incident is the most time-expensive event a solo founder can face, with UK GDPR breach-reporting obligations on top.
- Mitigations that keep maintenance low: use a managed auth and billing provider rather than AI-written auth, enforce database row-level security, keep secrets server-side and scan for them, give the agent explicit security requirements (CSRF, SSRF allow-lists, authorisation checks) in project instructions, keep a test suite so later AI edits do not regress, and run a periodic security review pass.
- Iteration degrades security, so long "keep prompting until it works" sessions are a risk. Smaller, reviewed changes are safer.

### Gaps
- I found no longitudinal data on maintainability or bug rates of AI-built SaaS after 12+ months in production.
- The Veracode and "37% after five iterations" figures come from secondary sources. I could not open the primary reports.
