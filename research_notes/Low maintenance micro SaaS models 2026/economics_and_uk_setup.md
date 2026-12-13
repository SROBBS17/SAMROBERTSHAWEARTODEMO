# Micro-SaaS Economics (2025–2026) and UK Side-Project Setup

> Method note (researched 13 Dec 2026): fetching pages was blocked in this session. Every finding below comes from web-search result summaries, not full-page reads. gov.uk, chartmogul.com, indiehackers.com and bigideasdb.com could not be fetched. Many figures come from secondary aggregators or blogs. Primary-source confirmation is flagged as a gap where it matters.

## 1. Pricing, churn, and customers needed for ~$2.5k MRR (£2k/month)

### Takeaway
Micro-SaaS commonly launches at $19–$29/month, and profitable products usually price at $19–$49. Monthly customer churn for small SaaS is about 4.5–5% overall, but it gets much worse below $25 ARPA (6–9%) and better at higher price points. Reaching $2.5k MRR takes roughly 85–130 paying customers at $19–$29, or about 50 at $49. At $9 it takes about 280, and churn at that price makes it very hard to sustain.

### Cited Findings
- Most founders start at $9–$19 because it "feels accessible". The advice is to start at $19–$29 and raise prices after the first 20–30 customers — [SaaSRanger, Micro SaaS pricing](https://saasranger.com/blog/micro-saas-pricing-how-much-to-charge-with-real-data/)
- The most common first price is $29/month. The typical profitable small subscription product charges $19–$49/month (attributed to Freemius data; secondary) — [SaaSRanger](https://saasranger.com/blog/micro-saas-pricing-how-much-to-charge-with-real-data/); see also [Freemius, Micro-SaaS in 2025](https://freemius.com/blog/state-of-micro-saas-2025/)
- At $29/month with 70% left after costs, about 50 customers clear $1,000/month profit. About 35 customers reach $1,000/month in revenue — [SaaSRanger](https://saasranger.com/blog/micro-saas-pricing-how-much-to-charge-with-real-data/)
- Monthly customer churn by ARPA: ChartMogul reports a median of 6.1% for ARPA under $25/month (undated page) — [ChartMogul, good customer churn rate](https://chartmogul.com/blog/good-customer-churn-rate/)
- Gross MRR churn by ARPA (chart data c.2022): 8.9%/month at $0–$10 ARPA, falling to 2.5%/month at ARPA above $500 — [TechCrunch](https://techcrunch.com/?p=2303308)
- Recurly-based roundup: median monthly customer churn is 4.67% for B2B SaaS and 5.06% for B2C SaaS. Voluntary churn is 3.50% for B2B and 4.04% for B2C — [UserJot, SaaS churn benchmarks 2025](https://userjot.com/blog/saas-churn-rate-benchmarks); [Vitally, churn benchmarks 2026](https://www.vitally.io/post/saas-churn-benchmarks)
- Recurly 2025 (via Vitally): B2B churn of about 3.5%, split into 2.6% voluntary and 0.8% involuntary. Note that secondary summaries are inconsistent on whether this is monthly or annual — [Vitally](https://www.vitally.io/post/saas-churn-benchmarks)
- Lighter Capital 2025 startup benchmark: median annual revenue churn of 12.5%, up from 11.34% in 2024 (these are venture-debt-scale firms, not micro-SaaS) — [Vitally](https://www.vitally.io/post/saas-churn-benchmarks)
- Rules of thumb: B2B churn of 3% a month or less is "relatively good", and under 1% a month is excellent — [Churnkey](https://churnkey.co/blog/whats-a-normal-churn-rate-in-saas/); [Paddle churn guide](https://www.paddle.com/recur/all/saas-churn-rate)
- Successful micro-SaaS founders in the reports keep cancellations under 5% a month (this is a target, not a measured median) — [SaaSRanger](https://saasranger.com/blog/micro-saas-pricing-how-much-to-charge-with-real-data/)
- MicroConf surveys: about 70.6% of products that offer trials require a card at signup (via Freemius, secondary). In 2021, only about 1 in 5 founders offered a forever-free plan and nearly two-thirds offered a free trial — [Freemius](https://freemius.com/blog/state-of-micro-saas-2025/); [MicroConf 2021 survey](https://microconf.com/latest/2021-state-of-independent-saas-survey)

### Inferences
- Paying customers needed for $2,500 MRR (my arithmetic, gross of fees and VAT):

  | Price/month | Customers for $2.5k MRR | Plausible monthly churn | New customers needed each month just to stay flat |
  |---|---|---|---|
  | $9 | ~278 | 7–9% | ~20–25 |
  | $19 | ~132 | ~6% | ~8 |
  | $29 | ~86 | ~5–6% | ~4–5 |
  | $49 | ~51 | ~4–5% | ~2–3 |
  | $99 | ~25 | ~3% | ~1 |

  The churn column is my interpolation from the ChartMogul and TechCrunch ARPA bands. It is not a measured figure.
- At 5% monthly churn, MRR plateaus where new MRR equals churned MRR. To hold $2.5k at $29 you need about 4–5 new paying customers a month indefinitely. For a side project with little time for marketing, pricing at $49+ for B2B is the main lever for keeping the required acquisition rate low.
- A UK seller using a merchant of record nets about 90–93% of gross after MoR fees. B2C prices also usually include VAT. So £2k/month in hand needs list MRR of about $2.7–2.9k, not $2.5k.
- Annual plans reduce effective churn and are commonly recommended, but I found no 2025 micro-SaaS-specific data quantifying this.

### Gaps
- No 2025 primary dataset reports monthly churn split by ARPA band and by B2B versus B2C at the same time. The ARPA figures are older (c.2022 / undated).
- The primary Freemius 2025 and MicroConf 2024/2025 reports could not be fetched, so the median price is unverified.

## 2. Time to $1k / $2.5k / $10k MRR and failure rates

### Takeaway
Most indie products never reach $1k MRR. Only about 18–28% of surveyed or active founders get past it. Those that do take roughly 5–9 months to reach $1k MRR. $10k MRR marks roughly the top 15% of active builders, and typically takes 1–3+ years. All of this data is survivorship-biased.

### Cited Findings
- MicroConf 2024 State of Independent SaaS: 28% of independent SaaS companies are under $1,000 MRR, the largest single group in the survey. This is a survey of already-operating companies, so pre-revenue failures are excluded — [MicroConf, 0–10K ARR page](https://microconf.com/founders/0-10k-arr)
- Only 18% of founders reach $1,000/month or more (draws on MicroConf, Freemius 2025 and others; secondary) — [SaaSRanger, revenue reality](https://saasranger.com/blog/micro-saas-revenue-reality-what-1000-founders-actually-earn/)
- About 50% of actively building indie hackers are at $0–$1K MRR. $10K MRR is roughly the top 15%, and fewer than 5% cross $100K (approximate community-survey data) — [mean.ceo, Indie Hacker Business Statistics 2026](https://blog.mean.ceo/indie-hacker-business-statistics/)
- Analysis of 5,079 Stripe-verified startups: only 2.4% of indie products make $100K ARR. This is a snapshot, not a cohort — [Indie Hackers](https://www.indiehackers.com/post/i-analyzed-5-079-stripe-verified-startups-f0f6bd053f); [TechStartups](https://techstartups.com/?p=138900)
- An Indie Hackers analysis of Stripe-verified revenue found it takes 9 months on average to reach $1k MRR. A separate IH post is titled "It takes 5 months to reach $1k in MRR" — [IH 9-month analysis](https://www.indiehackers.com/post/avyLw8L3rPVC0LNtzMYQ); [IH 5-month post](https://www.indiehackers.com/post/it-takes-5-months-to-reach-1k-in-mrr-491742f806)
- Founder poll: about 3 years from $0 to $10k MRR is "just about typical" among founders who share numbers. Some report 6–7 months for a fast product — [Indie Hackers, hit 10k MRR faster](https://www.indiehackers.com/post/heres-how-to-hit-10k-mrr-faster-891549221d)
- RevenueCat (apps, not web SaaS): only 4.6% of newly launched apps reach $10K MRR within their first two years — [RevenueCat, 10k to 100k](https://www.revenuecat.com/blog/growth/10k-to-100k)
- Baremetrics (2019, about 1,000 SaaS companies): the first $10k ARR (about $833 MRR) is the slowest milestone — [Baremetrics](https://baremetrics.com/blog/how-fast-saas-companies-hit-arr-milestones)
- MicroConf 2024: companies with three co-founders grew 2–3x faster than solo founders. There were 30% fewer hires in 2023 — [MicroConf on X](https://x.com/MicroConf/status/1811478998217634242); [Startups For the Rest of Us ep. 721](https://deepcast.fm/episode/episode-721-7-key-takeaways-from-the-2024-state-of-independent-saas-report)

### Inferences
- A reasonable planning range for someone who does reach the milestones:
  - $1k MRR: about 6–12 months after launch.
  - $2.5k MRR: about 12–24 months. This is interpolated from the data, not measured directly.
  - $10k MRR: about 2–4 years.
- On a base-rate view, probably fewer than 1 in 5 launched micro-SaaS products ever reach $1k MRR, and perhaps fewer than 1 in 10 reach $2.5k MRR. The second figure is my estimate, since no source measures $2.5k directly.
- Side-project founders are part-time, so they are likely to sit at the slower end of these ranges.

### Gaps
- No cohort study tracks time to $2.5k MRR specifically.
- No rigorous measure exists of the share of all *launched* products that reach $1k/$10k. Surveys and Stripe-verified listings both exclude products that never earned revenue.
- The Chargebee benchmark on time to $10K MRR could not be read.

## 3. Running costs, payment fees and margins, especially for AI products

### Takeaway
Classic micro-SaaS keeps about 70–90% of revenue as gross margin. For a small product the largest single cost is often payment or merchant-of-record fees, at about 6–8.5% of gross. AI-heavy products report much lower gross margins: AI-native firms run at about 45–65%, versus 80–90% for traditional SaaS. Inference can absorb about 20–25% of revenue unless usage is capped or priced in.

### Cited Findings
- **Paddle:** 5% + 50¢ per transaction. This includes international cards, tax compliance and chargeback protection — [Rework, Paddle vs Lemon Squeezy](https://resources.rework.com/tools/billing-revenue/paddle-vs-lemon-squeezy); [Startupik](https://startupik.com/merchant-of-record-for-saas-startups/)
- **Lemon Squeezy:** 5% + 50¢ base, with surcharges of +1.5% for international transactions, +1.5% for PayPal and +0.5% for subscriptions (per one source) — [Rework](https://resources.rework.com/tools/billing-revenue/paddle-vs-lemon-squeezy)
- **Stripe Managed Payments (Stripe's MoR):**
  - The fee is 3.5% on top of standard processing, about 6.4% + 30¢ in total for domestic cards. It is charged on the full amount including indirect taxes.
  - It only works with Stripe Checkout and Payment Links. It does not support Connect, Elements, third-party tax integrations or one-off invoices.
  - Sources: [tiun.io, MoR fees 2026](https://tiun.io/blog/merchant-of-record-fees-2026); [fintechspecs](https://fintechspecs.com/blog/stripe-vs-paddle-vs-lemon-squeezy-vs-polar-merchant-of-record-b2b-saas/); [Startupik](https://startupik.com/merchant-of-record-for-saas-startups/)
- **Modelled effective costs (vary by sources' assumptions):**
  - Paddle about 5.91% of gross versus Managed Payments about 8.40%.
  - Another model, per $10,000: Lemon Squeezy about $625, Paddle about $650, Stripe Managed Payments about $775.
  - Sources: [Startupik](https://startupik.com/merchant-of-record-for-saas-startups/); [flaviocopes fee comparison](https://flaviocopes.com/payment-provider-fees/)
- **Traditional SaaS gross margin baseline:** about 70–90%. Bessemer's Feb 2026 playbook is cited at 80–90% — [Digital Applied, AI unit economics](https://www.digitalapplied.com/blog/ai-unit-economics-pricing-margins-services-2026-framework); [Rework, AI vs SaaS margins](https://resources.rework.com/libraries/ai-startup-growth/ai-vs-saas-gross-margins)
- **AI-native gross margins:**
  - About 50–60% (attributed to a16z and Bessemer). Bessemer's State of AI 2025 is cited at about 65% for LLM-native companies.
  - Bessemer's fastest growers ("Supernovas") run at about 25%, "often negative". Steadier "Shooting Stars" run at about 60%.
  - Sources: [Subscription Playbook, AI gross margin](https://www.subscriptionplaybook.com/pricing/ai/gross-margin/); [Offset Partners](https://www.offsetpartners.io/resources/ai-startup-gross-margin-benchmarks)
- **ICONIQ State of AI (2026 report, about 300 execs):**
  - Average AI product gross margin was 45% in 2025, with 53% projected for 2026 and 59% for 2027.
  - Inference runs at about 23% of revenue at scaling AI companies.
  - Sources: [Subscription Playbook](https://www.subscriptionplaybook.com/pricing/ai/gross-margin/); [OpsLyft](https://www.opslyft.com/blog/ai-gross-margin-saas-profitability)
- Traditional SaaS that adds AI features typically loses 10–17 points of gross margin (secondary claim) — [udit.co](https://udit.co/blog/saas-gross-margin-ai-era)
- Acquire.com listed SaaS averages about a 71% margin, which is used to convert its profit multiple to about 2.8x revenue (third-party derivation) — [MoveMRR](https://movemrr.com/blog/saas-valuation-multiples/); [Acquire.com blog](https://blog.acquire.com/saas-valuation-multiples/)

### Inferences
- Illustrative monthly P&L for a non-AI micro-SaaS at $2.5k MRR:
  - MoR fees of about $150–210.
  - Hosting, database, email and domain probably tens of dollars a month on modern serverless/PaaS tiers. This is not sourced; see Gaps.
  - Tools/subscriptions of perhaps $50–150.
  - Net margin before the founder's time is likely about 80–90%.
- An AI micro-SaaS that passes LLM costs through at flat pricing could see 20–40% of revenue go to inference. Usage caps, credit-based pricing and cheaper or smaller models are the main protections. At micro scale, a handful of heavy users can wipe out a month's margin.
- For B2B buyers who need VAT invoices and use Stripe Invoicing, the Managed Payments restrictions (no one-off invoices, no Elements) may matter.

### Gaps
- I found no 2025–2026 sourced benchmark for typical micro-SaaS hosting or tool spend in £/$ per month, so the figures above are unsourced estimates.
- Stripe standard UK card rates could not be confirmed from a fetched Stripe page. Check stripe.com/gb/pricing.
- All AI-margin figures come from VC-scale companies. No micro-SaaS-specific AI margin data was found.

## 4. Exit multiples (2025–2026) and value drivers

### Takeaway
Small SaaS typically sells for about 3–4x annual profit (SDE), or about 2–3x revenue. The best-documented figure is Acquire.com's median of 3.9x profit for both 2024 and 2025. Higher multiples come from low churn, growth, high margins, clean financials and low owner dependence.

### Cited Findings
- **Acquire.com, Biannual Acquisition Multiples Report (Jan 2026):**
  - Median SaaS profit multiple of 3.9x in both 2024 and 2025. Average confirmed multiples were in the low-to-mid 4x range. The 2023 median was 4.3x.
  - The 2025 sample is about 129–136 confirmed deals, with sources differing.
  - Sources: [Acquire.com Jan 2026 report](https://blog.acquire.com/acquire-com-biannual-acquisition-multiples-report-jan-2026/); [Acquire.com, SaaS valuation multiples 2026](https://blog.acquire.com/saas-valuation-multiples/)
- **Acquire.com by size (2025):**
  - Under $100K annual net income: average 3.7x.
  - $100K–$1M: 3.9x.
  - Average time on market is about 81 days. Another source gives a median of about 90 days.
  - Sources: [Acquire.com](https://blog.acquire.com/saas-valuation-multiples/); [Dealstonic](https://dealstonic.com/saas-valuation-multiples/)
- Acquire.com is a marketplace with an interest in SaaS transactions, so its data does not cover the whole M&A market — [Dealstonic](https://dealstonic.com/saas-valuation-multiples/)
- Paddle's summary of Acquire's 2025 report: corporate M&A accelerated, and deals are changing hands at higher earnings multiples — [Paddle](https://paddle.com/news/industry/acquire-market-report-2025-saas-m-and-a)
- **Flippa:** SaaS averaged about 2.7x profit in 2025, with the top quartile at 5.8x (secondary summary) — [Flippa, SaaS multiples 2025](https://flippa.com/blog/saas-multiples-2025/); [Flippa valuation multiples](https://flippa.com/blog/digital-business-valuation-multiples/)
- **Empire Flippers:**
  - Closed 161 deals in 2025 at an average of 23.93x monthly profit (about 2.0x annual), down from 26.60x. Buyers paid about 17% below the average ask of about 28.7x.
  - A third-party count of 55 sold SaaS listings gives a median of 3.3x profit (interquartile range 2.5–4.0x) and a median of 2.2x revenue.
  - Source: [Vangal, marketplace sale prices](https://vangal.com/guides/saas-valuation-multiples/saas-marketplace-sale-prices)
- **FE International (larger SaaS):**
  - $1M–$5M ARR sells at about 4–6x ARR. $5M–$10M ARR at 3.5–5.5x. Above $20M at 5–7x, or 8x+ with Rule of 40 and NRR above 120%.
  - Buyers discount revenue once gross margin falls below 70%.
  - Focused work on retention, margins, contract terms and owner dependency raises a multiple by about 1–2x over 12–18 months.
  - Sources: [FE International, SaaS valuation multiples](https://www.feinternational.com/blog/saas-valuation-multiples); [Founderpath](https://founderpath.com/blog/saas-multiples)
- **Within-band drivers:** churn, growth rate, and how well the reporting holds up under a buyer's quality-of-earnings review — [Founderpath](https://founderpath.com/blog/saas-multiples); [Vangal](https://vangal.com/guides/saas-valuation-multiples/saas-marketplace-sale-prices)
- **Micro-SaaS rule of thumb:** 3.0–4.5x SDE is "strong" below $500K ARR (blog guidance) — [Microns.io](https://www.microns.io/blog/micro-saas-valuations-key-metrics); [Livmo](https://livmo.com/blog/micro-saas-valuation/)

### Inferences
- A micro-SaaS at $2.5k MRR with about 85% margin makes roughly $25k a year in profit. At 3–4x SDE that implies a sale price of about $75k–$100k, or roughly $50k–$65k at Flippa or Empire Flippers-style 2–2.7x.
- The sub-$100k-profit band sells slightly below the median (3.7x). An AI product with thin margins and dependence on third-party APIs would likely be discounted further.
- Drivers worth building in from day one:
  - B2B customers and annual plans, to lower churn.
  - Stripe/MoR data that is clean and separated from personal finances.
  - Documented, low-touch operations, to reduce owner dependence.
  - Recurring rather than usage-spiky revenue.

### Gaps
- Primary Empire Flippers and FE International 2025/2026 reports were not accessed. Their figures are second-hand and some secondary pages look like SEO content with inconsistent numbers.
- There is no data specifically on multiples for AI-wrapper micro-SaaS.

## 5. UK setup: structure, tax, VAT, merchant of record, GDPR and employment

### Takeaway
For a side micro-SaaS, a sole trader under Self Assessment is usually simplest:
- No registration is needed while gross income stays at or below £1,000, thanks to the trading allowance.
- Above that, register by 5 October after the tax year.
- MTD for income tax only bites at qualifying income over £50k (2026), £30k (2027) or £20k (2028).

A limited company mainly helps if profits will be retained. Since dividend tax rose in April 2026, many calculators show sole trader as cheaper when all profit is drawn out.

On VAT, a UK seller with its own billing owes EU VAT on B2C digital sales from the first sale (via Non-Union OSS). A merchant of record such as Paddle, Lemon Squeezy or Stripe Managed Payments takes on that consumer-facing VAT collection.

The founder also needs to:
- Pay the ICO fee (£52 at Tier 1).
- Check the employment contract's outside-work, IP and confidentiality clauses. Copyright in code is the main IP risk.

### Cited Findings

**Self Assessment and the trading allowance**
- Gross trading income of £1,000 or less in a tax year is covered by the trading allowance, so generally no registration or reporting is needed. The test is on **gross** income, not profit — [Tradehand](https://tradehand.com/blog/trading-allowance-side-jobs-tax-return); [Greg Ciupek](https://gregciupek.com/trading-allowance/); [Orbit Commerce](https://orbitcommerce.net/blog/register-business-to-sell-online-uk)
- Above £1,000 gross, register for Self Assessment by 5 October after the end of the tax year in which the threshold was passed. For 2025–26 that was 5 Oct 2026. Late registration can bring penalties — [Holloway Davies](https://www.hollowaydavies.co.uk/blog/sole-trader-and-self-employment/how-to-register-as-self-employed-uk); [Accounting Journal](https://www.accountingjournal.uk/p/registering-late-for-self-employment-df7)
- MTD for Income Tax applies where qualifying self-employment plus property income exceeds £50,000 from April 2026, £30,000 from April 2027 and £20,000 from April 2028. It requires compatible software and quarterly updates — [Wikipedia, Making Tax Digital](https://en.wikipedia.org/wiki/Making_Tax_Digital); [Ilura](https://iluratechnology.com/keel/uk-self-assessment-self-employed/)
- Reported future change: individuals with trading income of £1,000–£3,000 may no longer need a full SA return solely for that income (expected by about 2029). This was unconfirmed in other sources — [Fair Accountants](https://fairaccountants.co.uk/blog/register-as-self-employed-uk/)

**Sole trader versus limited company**
- From 6 April 2026, the dividend basic rate rose from 8.75% to 10.75% and the higher rate from 33.75% to 35.75%. The additional rate is unchanged at 39.35%. The dividend allowance is £500. Corporation tax is 19% on profits up to £50,000 — [Smartfiling](https://smartfiling.co.uk/sole-trader-vs-limited-company-2026/); [Salarytax](https://salarytax.uk/guides/sole-trader-vs-limited-company-2026-27); [Sleek](https://sleek.com/uk/resources/sole-trader-vs-limited-company-tax/)
- Sources disagree on which structure is cheaper:
  - One calculator finds the sole trader pays less tax at every modelled profit level when all profit is drawn — [yourincomecalculator](https://yourincomecalculator.com/gb/calculators/sole-trader-vs-ltd)
  - Another finds a company is clearly better mainly when profits are retained — [Paytoolkit](https://paytoolkit.co.uk/sole-trader-vs-limited-company-calculator/)
  - A third shows a company ahead in some salary-plus-dividend scenarios — [Smartfiling](https://smartfiling.co.uk/sole-trader-vs-limited-company-2026/)

**VAT and merchant of record**
- For digital services sold to consumers, the place of supply is where the consumer is located. A UK business supplying outside the UK must check the customer country's rules and may need to register there — [gov.uk, VAT rules for digital services to consumers](https://www.gov.uk/guidance/the-vat-rules-if-you-supply-digital-services-to-private-consumers); [HMRC VATPOSS13050](https://www.gov.uk/hmrc-internal-manuals/vat-place-of-supply-services/vatposs13050); [HMRC Notice 741A](https://www.gov.uk/guidance/vat-place-of-supply-of-services-notice-741a)
- Digital services to customers outside the UK are not liable to UK VAT (commentary) — [Tipalti](https://tipalti.com/en-uk/blog/vat-on-digital-services/)
- The UK VAT registration threshold of £90,000 applies only to UK registration. For EU B2C digital sales, a UK (non-EU) seller has a **€0 threshold**, so EU VAT is due from the first sale, usually via the **Non-Union OSS** with quarterly returns and one Member State of Identification. The €10,000 Union OSS threshold applies only to EU-established sellers. Late registration brings backdated liability — [GoodVAT, Non-Union OSS](https://goodvat.com/guides/uk-vat/non-union-oss-digital-services/); [Plain VAT](https://plainvat.com/guides/digital-services-vat/); [Commenda](https://www.commenda.io/uk/vat-one-stop-shop-oss)
- If you supply digital services through a third-party platform or marketplace, the platform accounts for VAT on the supply. This is the principle behind merchant-of-record models — [Tipalti](https://tipalti.com/en-uk/blog/vat-on-digital-services/)
- **What MoR fees cover:**
  - Paddle's 5% + 50¢ includes tax compliance.
  - Stripe Managed Payments' 3.5% is charged on amounts including indirect tax and excludes third-party tax integrations.
  - Sources: [Rework](https://resources.rework.com/tools/billing-revenue/paddle-vs-lemon-squeezy); [tiun.io](https://tiun.io/blog/merchant-of-record-fees-2026)

**UK GDPR and the ICO fee**
- ICO data protection fee since 17 Feb 2025: Tier 1 (micro, up to 10 staff or turnover up to £632k) £52, Tier 2 £78, Tier 3 £3,763. Direct debit takes £5 off. Fixed penalties for non-payment run up to £400 at Tier 1. Sole traders processing personal data generally must pay — [Acuity Law](https://acuitylaw.com/rise-in-ico-fees-data-protection-fees-february/); [Stephenson Harwood, Feb 2025](https://www.stephensonharwood.com/insights/data-protection-update-february-2025/); [Dulycore](https://www.dulycore.com/ico-registration-fee)
- The Data (Use and Access) Act 2025 amends UK GDPR and the DPA 2018. It creates an Information Commission to replace the ICO, but that transfer of functions was not yet in force per sources. The fee was unchanged in 2026 — [Wikipedia, DUA Act 2025](https://en.wikipedia.org/wiki/Data_(Use_and_Access)_Act_2025); [Bevan Brittan, May 2025](https://www.bevanbrittan.com/insights/articles/2025/data-matters-may-2025/); [ICO fee explainer](https://ico.opencourtdata.uk/do-i-need-to-register-with-the-ico)

**Employment contract: IP**
- **Patents.** Patents Act 1977 s.39: an employee's invention belongs to the employer only if it was made in the course of normal or specifically assigned duties, or under a special obligation to further the employer's interests. Otherwise the employee owns it. Section 42 makes contract terms that diminish the employee's rights in such inventions unenforceable against them — [Bird & Bird, UK employee invention laws (Oct 2025)](https://www.twobirds.com/-/media/new-website-content/microsites/patent-hub/country-comparison-tool/employee-invention-laws-country-comparator/uk---employee-invention-laws.pdf); [ApexCounsel](https://apexcounsel.co.uk/ip-ownership-employment-uk/)
- **Copyright.** Copyright (including software) follows CDPA 1988 s.11(2): the employer is first owner of works made by an employee in the course of employment, subject to agreement. Section 42-style protection does not apply, so over-broad clauses ("all IP created during employment, whether or not related") are a real risk for code. The usual negotiation is a carve-out for unrelated personal IP made without company resources — [ApexCounsel](https://apexcounsel.co.uk/ip-ownership-employment-uk/); [Entrepreneur Plus](https://entrepreneurplus.co.uk/non-compete-and-ip-assignment-clauses-what-uk-startup-contracts-need/); [Salarytax, contract red flags](https://salarytax.uk/uk-employment-contract-red-flags-2026-27-guide)

**Employment contract: outside work and conflicts**
- **No default ban.** Nothing in law stops an employee holding a second job or business. Restrictions come from express contract terms and implied duties (fidelity, trust and confidence, not competing, not misusing confidential information) — [Gateley](https://gateleyplc.com/insight/article/employees-working-a-second-job-what-you-need-to-know/); [Real Employment Law Advice](https://realemploymentlawadvice.co.uk/2022/05/06/employees-and-second-jobs-what-employers-need-to-know/)
- **Express clauses.** Typical wording is "You shall not work for anyone else while you are employed by the company without our prior written approval". Junior staff are often only required to seek permission — [Paris Smith](https://parissmith.co.uk/blog/second-jobs-practical-considerations-for-employers/)
- **Risk factors.** A competing activity is the main risk. Refusing to give up a conflicting second role could support dismissal for "some other substantial reason". Fairness depends on following the Acas Code, and dismissal may be disproportionate where there is no adverse effect on the business — [Gateley](https://gateleyplc.com/insight/article/employees-working-a-second-job-what-you-need-to-know/); [Deen & Co](https://deenandco.co.uk/insights/moonlighting-uk-second-jobs-legal-guide); [Davidson Morris](https://www.davidsonmorris.com/legal-implications-of-working-two-jobs/)
- **Case example.** In Perry v Imperial College Healthcare (EAT), an employee dismissed partly for a second job during sick leave succeeded on that point: she was fit for it, it was a different employer and there was no overlap of hours — [Deen & Co](https://deenandco.co.uk/insights/moonlighting-uk-second-jobs-legal-guide)
- **Zero-hours contracts.** Exclusivity clauses in these contracts are void (Small Business, Enterprise and Employment Act 2015) — [Real Employment Law Advice](https://realemploymentlawadvice.co.uk/2022/05/06/employees-and-second-jobs-what-employers-need-to-know/)

### Inferences
- **Practical sequence for a UK employee:**
  1. Read the contract for outside-work, IP/inventions and confidentiality clauses. Get written consent or an IP carve-out if they are broad.
  2. Build only on personal equipment, accounts and time, in a non-competing niche.
  3. Start as a sole trader, use the £1,000 allowance while revenue is tiny, then register for SA.
  4. Use an MoR so that you do not have to register for EU OSS or US sales tax.
  5. Pay the £52 ICO fee and publish a privacy policy and DPA terms suitable for B2B customers.
  6. Consider a limited company once profit is meaningful and would be retained, or for liability separation or a cleaner sale (a share sale versus an asset sale).
- Higher-rate taxpayers with a full-time salary pay 40% income tax on sole-trader profit, plus Class 4 NIC. Retaining profit in a company at 19% is the main reason to incorporate early. That is an inference from the rates above, not a sourced recommendation.
- **UK VAT under an MoR.** Under an MoR the founder's own supply is to the MoR, not to end consumers. If the MoR is UK-established (Paddle's main entity is UK-based, to my knowledge, but unverified here), that B2B supply may count toward the founder's UK £90k VAT threshold. This needs an adviser's confirmation.
- **Selling direct with plain Stripe.** UK B2C sales count toward the £90k UK threshold. B2B sales to EU/US businesses are generally outside the scope of UK VAT, with reverse charge in the EU. EU B2C sales need Non-Union OSS from the first sale. US state sales tax on SaaS may apply in some states. The US point is unsourced here.

### Gaps
- gov.uk and HMRC pages (trading allowance, Notice 741A, digital services) could not be fetched. Legal and tax points rely on search summaries of gov.uk and accountancy blogs, so verify them on gov.uk before acting.
- I found no Paddle, Lemon Squeezy or Stripe documentation describing the precise UK VAT treatment of the payouts they make to a UK seller.
- Acas guidance on second jobs and exclusivity clauses was seen only second-hand.
- Lemon Squeezy's position after its 2024 Stripe acquisition (whether it is being folded into Stripe Managed Payments) was not checked.
- No source was found on US sales-tax nexus for UK SaaS sellers.
