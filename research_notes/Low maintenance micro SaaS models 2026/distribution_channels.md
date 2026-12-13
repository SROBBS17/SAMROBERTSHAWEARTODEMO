# Distribution / Customer Acquisition Channels for Solo Micro-SaaS (2025–2026)

Research context: reader is UK-based, strong cold-sales (SDR) skills, limited time, full-time at monday.com (so the monday.com marketplace and monday customers are off-limits as a channel; that conflict is noted wherever it matters). Research date: Dec 2026. Note: atlassian.com could not be fetched from this session (network restriction), so Atlassian figures come from search snippets of official pages and are flagged.

---

## 1. How effective are app marketplaces as built-in distribution?

### Takeaway
Marketplaces are the strongest "low-ongoing-effort" channel for a solo founder because the platform supplies buyer intent (people searching inside Shopify, Chrome, WordPress, Atlassian, Figma for a solution). Fees are now low for small developers (Shopify 0% on first $1M lifetime; Atlassian 0% on first $1M Forge revenue for qualifying "Runs on Atlassian" apps; Figma flat 15%). The catch: ranking is driven by reviews/installs, so the first ~10–50 installs must be won by hand (direct outreach), after which the store algorithm and reviews compound. Platform-risk (policy/fee changes, a platform cloning your feature) is the main downside.

### Cited Findings

**Fees / revenue shares (current)**
- Shopify: developers who earned < $20M via the App Store in the prior year and have < $100M gross company revenue pay 0% on the first $1M of *lifetime* App Store revenue, 15% above that; revenue earned before 1 Jan 2025 doesn't count toward the $1M; eligibility reassessed annually; earnings aggregated at partner level. Developers above the thresholds pay 15% on all app revenue. — [Shopify dev docs: Revenue share](https://shopify.dev/docs/apps/launch/distribution/revenue-share); [Shopify changelog](https://shopify.dev/changelog/update-to-shopifys-app-developer-revenue-share)
- Shopify change: the $1M threshold used to reset annually (2021 policy, as reported by TechCrunch); it is now lifetime and does not reset — older articles are out of date. — [Business Insider](https://www.businessinsider.nl/shopify-rolled-back-a-lifeline-it-extended-to-app-developers-during-the-pandemic); [TechCrunch (original 2021 coverage)](https://techcrunch.com/?p=2171395)
- Atlassian Marketplace: historical baseline was partners keep 85% for cloud apps, 75% Data Center/server. Atlassian announced revenue-share rate increases originally scheduled for 1 Jan 2026, pushed to 1 Apr 2026; listed Forge rate steps were 15%→16% (1 Apr 2026) and 16%→17% (1 Oct 2026) — i.e. publisher keeps ~83% after Oct 2026 if those are Atlassian's cut (snippet ambiguous; could not fetch page to verify). Qualifying "Runs on Atlassian" (Forge) apps can keep 100% of earnings up to $1M lifetime Forge revenue, calculated per partner company. — [Atlassian: extended timelines for Marketplace revenue share changes](https://www.atlassian.com/blog/development/extended-timelines-for-marketplace-revenue-share-changes); [Atlassian: Marketplace revenue share updates](https://www.atlassian.com/blog/developers/marketplace-revenue-share-updates); [Atlassian developer community thread](https://community.developer.atlassian.com/t/marketplace-revenue-share-updates-2026/91727/34)
- Figma Community: Figma takes a flat 15% fee on Community sales (covers transaction/operational costs). Plugins can be sold one-time or by subscription, minimum price $2; subscriptions include a 7-day free trial by default. Per Figma staff forum replies (2026, not official docs), selling plugins is open to anyone with a Stripe account in a supported country; "approved seller" restriction applies to paid files. Multiple 2025–26 forum threads show sellers struggling to get the price field enabled. — [Figma Help: About selling Community resources](https://help.figma.com/hc/en-us/articles/12067637274519-About-selling-Community-resources); [Fast Company 2021](https://www.fastcompany.com/90859042/figma-just-launched-an-app-store-for-designers); [Figma forum](https://forum.figma.com/ask-the-community-7/how-do-i-become-an-approved-seller-for-paid-plugins-56625)
- HubSpot App Marketplace: no fee to become a partner or list an app ("alongside 2,000+ apps"). Certification can be applied for after 6 months listed and ≥60 active installs, plus a technical review. Whether HubSpot takes a cut of paid apps was not answered in sources found (billing is handled by the developer via Stripe/PayPal). — [HubSpot app partner page](https://hubspot.com/partners/app); [HubSpot community thread](https://community.hubspot.com/t/app-listing-application-form/56348)
- Google Workspace Marketplace: requires each add-on to have its own website on a domain the creator owns; pricing category is set in the Cloud Console; monetisation is typically via the developer's own Stripe billing (e.g. Mailmeteor). — [Google Marketplace help](https://support.google.com/a/answer/172391?hl=en); [Dev.to: How to monetize your Google Workspace add-on](https://dev.to/frenchcooc/how-to-monetize-your-google-workspace-add-on-1k0a)
- WordPress.org plugin directory: does not process payments — paid tiers are sold off-directory (own site or licensing platform such as Freemius); "trialware" (crippled core features) is not allowed; WordPress.org is called "the cheapest distribution in the entire WordPress economy" but has 38,000+ plugins, so standing out is hard. — [Freemius: How WordPress plugin developers make money (2026)](https://freemius.com/blog/how-wordpress-plugin-developers-make-money/); [Easy Digital Downloads: Selling WordPress plugins](https://easydigitaldownloads.com/blog/selling-wordpress-plugins/)
- Chrome Web Store: payments handled by third parties such as ExtensionPay (flat per-transaction fee on top of Stripe's 2.9% + 30¢); one developer notes the checkout page shows "extensionpay.com", which users may not recognise. — [Dev.to: freemium Chrome extension monetisation, 7 paid extensions](https://dev.to/ktg0215/monetizing-chrome-extensions-with-freemium-real-numbers-from-7-paid-extensions-5cj)

**Discovery / ranking dynamics**
- Chrome Web Store "Featured" badge: manually evaluated by Chrome team; based on technical best practices and UX/design quality; cannot be paid for; nomination via One Stop Support form. Badge holders "may receive higher rankings in search and filtering" and appear in promotions. Separate "Established Publisher" badge requires verified identity and good policy track record. — [Google blog: new Chrome Web Store badges](https://blog.google/products/chrome/find-great-extensions-new-chrome-web-store-badges/); [Chrome docs: discovery](https://developer.chrome.com/docs/webstore/discovery)
- Shopify — review velocity drives ranking: WideBundle founder asked existing users to leave reviews; "because there were many reviews in a short time, the app made it to the first page quickly", and Shopify then featured it on the homepage; reached ~$25k MRR in under a year. — [Indie Hackers: WideBundle $25k/mo in <1 year](https://www.indiehackers.com/post/how-we-validated-grew-a-shopify-app-to-25k-mo-in-less-than-a-year-159f82699c)
- Shopify — cold start: solo developers in 2026 report the first installs "come from you reaching out personally, not from the app store. Once you have a few reviews, the algorithm starts helping you automatically." — [Shopify Community: first 10 organic installs in 2026](https://community.shopify.com/t/how-did-you-get-your-first-10-organic-app-installations-in-2026/643974)
- Kaching Appz (Shopify): ~15k installs/month; ~50% from branded search/word of mouth, ~40% from other organic App Store keywords, ~10% affiliates and ads. — [Indie Hackers: $100k+ MRR Shopify app portfolio](https://www.indiehackers.com/post/qdReVAgLjz6EpW4OrJSI)

**Solo founder examples via marketplaces (self-reported)**
- Zigpoll (solo, Jason Zigelbaum): ~$125k MRR; Shopify App Store is the largest single source, ~1/3 of new signups. — [Indie Hackers](https://www.indiehackers.com/post/hitting-125k-mrr-as-a-solo-founder-by-doubling-down-on-the-right-segment-c4o2Tfs6mjdpip5yZhaO)
- Shopify app bootstrapped to CA$78k MRR in 3 years — [Indie Hackers AMA](https://www.indiehackers.com/post/i-bootstrapped-a-shopify-app-to-78k-cad-mrr-in-3-years-ask-me-anything-5fbbc2b886)
- Shopify micro-SaaS to $25k MRR and 20k users in 14 months — [Indie Hackers](https://www.indiehackers.com/post/how-i-grew-my-shopify-micro-saas-to-25k-mrr-and-20k-users-in-14-months-01c5ce798c)
- "One app to $4k MRR without marketing" (two other apps failed) — useful as a realistic small-scale marketplace example and reminder of hit rate. — [Indie Hackers](https://www.indiehackers.com/post/one-app-to-4k-mrr-without-marketing-two-other-apps-failed-f0d6e46b6f)
- SuperLemon (WhatsApp chat button for Shopify): $25,000 MRR milestone — [Indie Hackers product page](https://www.indiehackers.com/product/whatsapp-chat-button/25-000-mrr--MBOpbU8jmM4hu0Nqgm2)
- Bjorn Forsberg reportedly ~$100k/month from 4 Shopify apps, 3 of them one-time payment; a commenter called it an extreme outlier. — [Indie Hackers](https://www.indiehackers.com/post/100k-mo-from-4-shopify-apps-solo-not-me-9ab6034f5c)
- Chrome: Superpower ChatGPT (solo, Saeed Ezzati) — weekend build, 5-figure MRR (earlier reported ~$20–30k MRR). AI Toolbox (2 cofounders) — launched Sept 2024, 35,000+ users, 5-figure MRR within <2 years. — [Indie Hackers: free Chrome extension in 3 days → 5-figure MRR](https://www.indiehackers.com/post/building-a-free-chrome-extension-in-3-days-and-turning-it-into-a-5-figure-mrr-ecosystem-3rIbjigZxiFsrgqJjJYp); [Indie Hackers: leveraging a marketplace to 5-figure MRR in two years](https://www.indiehackers.com/post/ltsw3AYvsvslFIYZtYZG)
- Google Sheets extension at ~$1.6k MRR built by a solo dev with a family and full-time job (directly analogous to reader's constraints). — [Indie Hackers](https://www.indiehackers.com/post/how-i-built-a-google-sheets-extension-making-1-6k-mrr-b42d845e6a)
- Sync2Sheets (Notion→Google Sheets add-on): ~$9k/month, 1 founder, no employees. — [Starter Story](https://www.starterstory.com/stories/sync2sheets-give-notion-the-superpowers-of-google-sheets)
- Counter-example: a Google Workspace Marketplace add-on listed on TrustMRR at $53 MRR ($154 total) — most listings stay tiny. — [TrustMRR](https://trustmrr.com/founder/manunapo_)
- Notion-ecosystem micro-SaaS at $8,400 MRR — [Indie Hustle newsletter](https://indiehustle.beehiiv.com/p/a-micro-saas-for-notion-making-8400-mrr)
- WordPress: WP Fusion ~ $776k net revenue in 2024; Barn2 ~ $1.7M plugin revenue (both small teams, built on directory distribution). Claims that "many solo developers make $5k–50k/year from a single plugin" are unverified vendor-style marketing. — [Freemius: How WordPress plugin developers make money](https://freemius.com/blog/how-wordpress-plugin-developers-make-money/); [solodevstack](https://solodevstack.com/blog/how-to-build-wordpress-plugin-solo-developer)
- Freemius 2025 State of Micro-SaaS: integrations, referrals and community-led distribution "more dependable than paid acquisition" for indie teams; recommends treating marketplaces/integration directories as a launchpad. — [Freemius 2025 State of Micro-SaaS](https://freemius.com/blog/state-of-micro-saas-2025/); [Freemius GTM guide](https://freemius.com/blog/saas-go-to-market-strategy/)

### Inferences
- Shopify is the best-documented marketplace for solo founders reaching $2.5k–$25k+ MRR; the fee structure (0% on first $1M lifetime) makes it effectively free at micro-SaaS scale. Merchants are a non-monday.com audience (low conflict).
- Atlassian's Forge "100% up to $1M" incentive makes Jira/Confluence apps economically attractive, BUT Atlassian (Jira) is a direct monday.com competitor in work management; building for Atlassian's ecosystem may be seen as a conflict of interest by an employer — reader should check their employment contract. monday.com marketplace itself is excluded by the brief.
- Review velocity is the lever: an SDR-skilled founder can hand-recruit the first 20–50 users and request reviews, which is exactly what the cold-start posts say unlocks organic ranking. This is the cleanest fit of the reader's skills with a compounding channel.
- Chrome extensions and Google Sheets/Workspace add-ons have fewer native discovery/monetisation advantages (no built-in billing; ExtensionPay/Stripe instead), so they rely more on SEO and Chrome Web Store search.
- Figma plugin selling appears operationally bumpy (forum complaints about enabling payouts); lower price points ($2+ minimum) suggest small ARPU.

### Gaps
- Could not confirm exact revenue shares for Slack Marketplace, Zapier, Notion (integrations/templates marketplace), HubSpot paid apps, Google Workspace Marketplace, or monday.com marketplace — searches returned no official fee pages. (From general knowledge, Slack, Zapier and HubSpot do not handle billing for most apps, but not verified here.)
- Could not directly fetch atlassian.com to confirm whether the 15→17% figures are Atlassian's cut (session network restriction on www.atlassian.com).
- No aggregate data on what % of marketplace apps reach $1k/$2.5k MRR; only survivor-biased case studies.
- No verified evidence on whether Chrome Web Store Payments' deprecation still affects monetisation (no source returned).

---

## 2. How has SEO / content marketing changed with AI search? Do programmatic SEO and free tools still work? What is GEO?

### Takeaway
Classic informational content SEO has been badly hit: AI Overviews correlate with a ~58% lower CTR for the #1 result (Ahrefs, Dec 2025), and Pew found users click a result in 8% of visits with an AI summary vs 15% without. Google's March 2024 "scaled content abuse" policy targets mass-produced programmatic pages. What still works: bottom-of-funnel/comparison content, and interactive free tools (calculators, converters, generators) that an AI summary cannot replace. "Generative engine optimisation" (GEO) means getting cited/recommended in AI answers (ChatGPT, Perplexity, AI Overviews); AI referral traffic is tiny in volume but converts at least as well as organic.

### Cited Findings
- Ahrefs (Dec 2025 update): presence of an AI Overview correlates with 58% lower average CTR for the top-ranking page; position-1 CTR for AIO keywords fell from 0.073 (Dec 2023) to 0.016 (Dec 2025); ~51% drop at position 2, 46% at 3, 19% at 10. Sample 150k AIO keywords vs 150k non-AIO informational keywords via GSC data. Earlier April 2025 study: 34.5% lower CTR. Correlational; Google disputes it. — [Ahrefs: AI Overviews reduce clicks by 58%](https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/); [Ahrefs April 2025 (34.5%)](https://ahrefs.com/it/blog/ai-overviews-reduce-clicks/); [Business Wire via Morningstar, May 2026](https://www.morningstar.com/news/business-wire/20260518322756/new-research-googles-ai-overviews-now-cost-websites-58-of-their-clicks)
- Corroborating studies cited by Ahrefs: Seer Interactive (organic CTR down 49.4%–65.2%), Kevin Indig (>50%), Authoritas (47.5%). — [Ahrefs](https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/)
- Pew Research (July 2025; 900 US adults, March 2025 browsing): users who saw an AI summary clicked a traditional result in 8% of visits vs 15% without; clicked a link inside the summary in 1% of visits; ended their session 26% vs 16%. ~18% of searches produced an AI summary; 60% of queries starting with question words did. — [Pew Research](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/)
- Similarweb: zero-click *news* searches on Google rose from 56% (May 2024) to ~69% (May 2025); separately ~68% of all Google searches end without a click. ChatGPT referrals to news sites grew from <1M (Jan–May 2024) to >25M (2025), ~25x, but not enough to offset search losses. — [Search Engine Roundtable](https://www.seroundtable.com/similarweb-google-zero-click-search-growth-39706.html?re=true); [TechCrunch July 2025](https://techcrunch.com/2025/07/02/chatgpt-referrals-to-news-sites-are-growing-but-not-enough-to-offset-search-declines); [Similarweb AI search trends](https://aisearch.similarweb.com/blog/ai-search-trends/)
- Google March 2024 core update + spam policies: "scaled content abuse" = many pages generated primarily to manipulate rankings, whether by automation, humans or both (direct hit on low-value programmatic SEO); also site reputation abuse and expired domain abuse. Google reported 45% less low-quality, unoriginal content in results after rollout (completed 19 April 2024). — [Google Search Central blog](https://developers.google.com/search/blog/2024/03/core-update-spam-policies); [Google blog](https://blog.google/products-and-platforms/products/search/google-search-update-march-2024/)
- Free tools: Ahrefs argues informational articles are what AIOs/ChatGPT summarise best, but tools (calculators, converters, generators) are harder to replace — an AI answer can't hand over a working interactive tool; warns opportunity may narrow as building tools gets easier. (Vendor blog.) — [Ahrefs: The Free Tools SEO Strategy](https://ahrefs.com/blog/the-free-tools-seo-strategy/)
- NP Digital (Mar 2025, via Neil Patel): free tools drove 339% more leads, lower conversion rates offset by volume (vendor, unverified). — [Neil Patel: free tools](https://neilpatel.com/blog/free-tools/)
- Founderpath: a free tool only counts as a lead magnet if it captures a contact or starts a relationship; reach ≠ leads. — [Founderpath: free tools as a lead magnet](https://founderpath.com/blog/free-tools-as-a-lead-magnet)
- HubSpot on the rise of free SaaS mini-tools as lead magnets. — [HubSpot blog](https://blog.hubspot.com/marketing/free-saas-mini-tool-marketing)
- Freemius: search changes pushed it toward bottom-of-funnel content; calls SEO "the slow route"; cites (unverified) claim that only 1.74% of new pages reach Google top 10 within a year. — [Freemius: alternative SaaS acquisition channels](https://freemius.com/blog/alternative-saas-acquisition-channels/)
- MicroConf (2024 State of Independent SaaS, 469 founders, data late 2023): SEO and word of mouth named as highest-impact marketing channels at early stage; "you don't need an ad budget to grow at this stage". — [MicroConf 0–10k ARR stage page](https://microconf.com/founders/0-10k-arr); [MicroConf 10k–100k ARR](https://microconf.com/founders/10k-100k-arr)
- AI referral conversion (GEO payoff) — estimates vary widely:
  - ChatGPT traffic converted 1.81% vs 1.39% non-branded organic (~31% higher), better in 10 of 12 months. — [Search Engine Land](https://searchengineland.com/chatgpt-vs-non-branded-organic-search-conversions-470321)
  - Seer Interactive single-site case: ChatGPT 16% vs Google organic 1.8%. — [Seer Interactive](https://www.seerinteractive.com/insights/case-study-6-learnings-about-how-traffic-from-chatgpt-converts)
  - WebFX (2.3B sessions): gen-AI only 0.18% of sessions in 2025 (up ~796% in two years); its table shows gen-AI converting 1.14% vs organic 1.18% — internally inconsistent with its own ">50%" claim. — [WebFX](https://webfx.com/blog/seo/gen-ai-search-trends)
  - TripleDart (B2B SaaS agency) study of which page types LLMs cite across 28 B2B SaaS companies; vendor claims of 6–27x higher conversion. — [TripleDart LLM citation study](https://www.tripledart.com/research/which-pages-do-llms-cite); [TripleDart GEO stats](https://www.tripledart.com/ai-seo/geo-statistics-for-b2b-saas)
  - Search Engine Journal: referral data misses where AI shapes buying decisions (people ask ChatGPT, then search the brand directly). — [SEJ](https://searchenginejournal.com/geo-isnt-a-distraction-referral-data-misses-where-ai-shapes-buying-decisions/595730)

### Inferences
- For a time-poor solo founder, "write lots of blog posts" is now a weaker bet than in 2020–2023; top-of-funnel how-to content is being absorbed by AIOs.
- Better bets: (a) a small number of interactive free tools tightly tied to the paid product; (b) comparison/alternative/"best X for Y" and integration pages (bottom-of-funnel); (c) being listed on marketplaces and review/directory sites, which are what LLMs tend to cite (GEO overlap).
- Programmatic SEO still can work only if each page carries unique, useful data (e.g. per-integration or per-template pages with real functionality); thin template-spun pages are squarely the target of the scaled-content-abuse policy.
- GEO volume is small (~0.2% of sessions per WebFX) but intent is high; it's not a standalone channel for reaching $2.5k MRR, more a bonus of good marketplace/listing/brand presence.

### Gaps
- No rigorous 2025–26 study of programmatic SEO page performance specifically under AIOs.
- Ahrefs' 2026 re-run of its CTR study was referenced but not retrieved.
- No reliable SaaS-specific GEO conversion benchmark; all figures are agency/vendor data with differing definitions.

---

## 3. How well do cold outreach, communities, Product Hunt, building in public and paid ads work at $10–$100/month?

### Takeaway
Cold outreach works (avg reply rates ~3–5%, elite >10%) and is the reader's strongest skill, but it's linear effort and economically marginal at $10–$30/mo price points; it is best used to seed the first 10–50 customers/reviews or for $50–$100+/mo B2B niches. Reddit/communities can deliver first customers (anecdotes of 10–60 customers) but are moderation-heavy and time-intensive. Product Hunt is a one-off spike, increasingly dominated by AI tools, mostly makers not buyers. Paid ads are generally uneconomic at low ARPU for bootstrappers (many founders wait 7+ months or can't tell whether ads work). Building in public evidence was not found in this research pass beyond community anecdotes.

### Cited Findings

**Cold outreach**
- Instantly: average cold email reply rate 3.43%; top quartile 5.5%; elite campaigns >10%. — [Instantly benchmark report 2026](https://instantly.ai/cold-email-benchmark-report-2026); [Instantly reply-rate benchmarks](https://instantly.ai/blog/cold-email-reply-rate-benchmarks)
- Woodpecker: median reply rate 1.5% across 56,614 campaigns; lists <50 recipients average 5.8% vs 2.1% for >1,000 recipients (hyper-targeting wins); average reply rates "stuck between 1–8.5%" and haven't improved much. — [Woodpecker cold email benchmarks](https://woodpecker.co/cold-email-benchmark/); [Woodpecker: cold email reply rate](https://woodpecker.co/blog/cold-email-reply-rate/)
- Hunter (31M emails sent in 2025): average sequence reply rate 4.5%. — via [Lemlist: cold email response rate](https://lemlist.com/blog/cold-email-response-rate)
- Shopify app founders say the first installs come from personal outreach, not the store. — [Shopify Community 2026](https://community.shopify.com/t/how-did-you-get-your-first-10-organic-app-installations-in-2026/643974)

**Communities (Reddit, forums)**
- Founder claims: "first 60 customers from Reddit without ads" (60 in 45 days); "47 B2B customers on Reddit without ads or spam"; "first 10 customers hidden in Reddit threads" by searching problem-description threads. Self-reported. — [Indie Hackers: 60 customers](https://www.indiehackers.com/post/how-i-got-my-first-60-customers-from-reddit-without-spending-a-dime-on-ads-3d19b2c47c); [Indie Hackers: 47 B2B customers](https://www.indiehackers.com/post/how-i-found-47-b2b-customers-on-reddit-without-ads-or-spam-987fe0d39f); [Indie Hackers: first 10 customers](https://www.indiehackers.com/post/how-i-found-my-first-10-customers-hidden-in-reddit-threads-594d778f4f)
- Failure pattern: founders report months of link-posting with zero customers and bans ("spent all of December 2024 with exactly zero customers and then got banned, twice"); "almost every subreddit is heavily moderated these days". — [Indie Hackers: 3 months posting links](https://www.indiehackers.com/post/i-spent-3-months-posting-links-on-reddit-before-i-learned-the-platform-doesnt-work-that-way-f86690b224); [Indie Hackers: went viral, got removed](https://www.indiehackers.com/post/spent-2-months-marketing-on-reddit-went-viral-got-removed-heres-what-works-and-what-doesn-t-5f72c507db)
- Freemius calls creator circles like Indie Hackers "main discovery engines for early growth"; on Reddit/forums "helpfulness beats promotion". — [Freemius](https://freemius.com/blog/alternative-saas-acquisition-channels/)

**Product Hunt**
- Outcomes highly variable: #31 with 21 points → 4 plugin installs, 0 paying subscribers ("a checkbox, not a growth engine" for niche B2B with no audience); 3rd place → $543 ("used to be better"); #8 with zero pre-audience attributed to "pure algorithmic luck"; front page now mostly AI tools; votes mostly from other makers. — [Indie Hackers: failed PH launch notes](https://www.indiehackers.com/post/notes-from-a-failed-product-hunt-launch-1332b8cade); [Product Hunt: placed 3rd, earned $543](https://www.producthunt.com/p/indiemerger/we-placed-3rd-on-product-hunt-and-earned-543); [Indie Hackers: #8 luck](https://www.indiehackers.com/post/i-hit-8-on-product-hunt-with-zero-pre-audience-the-honest-truth-it-was-pure-algorithmic-luck-a2292bf27b); [Dev.to: 4 weeks, 3 upvotes postmortem](https://dev.to/ykiki/4-weeks-1-saas-3-upvotes-an-honest-product-hunt-postmortem-53h6); [Indie Hackers: why PH might not be worth it](https://www.indiehackers.com/post/why-launching-on-product-hunt-might-not-be-worth-it-for-you-e78f256ae3)
- "First 50 users from Product Hunt and why the next 500 feel impossible" — spike then slow decline. — [Indie Hackers](https://www.indiehackers.com/post/what-i-learned-getting-my-first-50-users-from-product-hunt-and-why-the-next-500-feel-impossible-73eac1a6b8)

**Paid ads**
- MicroConf survey (cited by Freemius): many founders who ran ads waited 7+ months to see returns or couldn't tell whether ads worked. — [Freemius 2025 State of Micro-SaaS](https://freemius.com/blog/state-of-micro-saas-2025/)
- Shopify example: Kaching Appz only ~10% of installs from affiliates + ads. — [Indie Hackers](https://www.indiehackers.com/post/qdReVAgLjz6EpW4OrJSI)

**Price point matters**
- MicroConf 2024: companies with $1,000+/mo entry plans added ~$1,073 new MRR monthly vs ~$316 for $1–9 plans. — [MicroConf 10k–100k ARR](https://microconf.com/founders/10k-100k-arr)

### Inferences
- With strong SDR skills, the highest-ROI use of cold outreach is (a) validating demand before building and (b) hand-recruiting the first 20–50 users of a marketplace app to seed reviews — then letting the marketplace take over. Ongoing cold outreach as the primary channel at $20/mo is hard to justify (each customer is worth ~$240/yr).
- At a $50–$100/mo B2B price point, small hyper-targeted cold campaigns (<50 recipients, ~5.8% reply) can realistically get 25–50 customers, i.e. $2.5k MRR — but it's continuous effort conflicting with a full-time job.
- UK-specific: UK cold B2B email is governed by PECR/UK GDPR (legitimate interest for corporate subscribers); not researched here — flag for the writer.
- Paid ads: avoid until LTV is proven; at $10–$30/mo typical B2B CPCs make payback slow.
- Product Hunt: treat as a one-day backlink/visibility event, not a channel.

### Gaps
- No quantitative 2025 data found on building in public (X/LinkedIn) effectiveness for micro-SaaS.
- No 2025 aggregate Product Hunt conversion data (a "1,000-launch analysis" was referenced but not opened).
- No reliable CAC/CPC data for low-ARPU micro-SaaS paid ads in 2025.
- Facebook groups / niche forums: no specific data found.
- UK legal constraints (PECR) on cold email not verified in this pass.

---

## 4. Which channels compound over time vs require constant effort?

### Takeaway
Compounding / low-ongoing-effort: marketplaces (reviews and install counts feed ranking), free tools and bottom-of-funnel SEO pages (once ranking), integration directory listings, word of mouth/referrals. Linear / constant-effort: cold outreach, Reddit/community participation, building in public, paid ads (stop spending = stop customers), Product Hunt (one-off).

### Cited Findings
- Shopify: review velocity → first page → Shopify homepage featuring (WideBundle); "once you have a few reviews, the algorithm starts helping you automatically". — [Indie Hackers WideBundle](https://www.indiehackers.com/post/how-we-validated-grew-a-shopify-app-to-25k-mo-in-less-than-a-year-159f82699c); [Shopify Community](https://community.shopify.com/t/how-did-you-get-your-first-10-organic-app-installations-in-2026/643974)
- Kaching Appz: ~50% branded search/word of mouth + ~40% organic App Store keywords = ~90% of installs from compounding sources. — [Indie Hackers](https://www.indiehackers.com/post/qdReVAgLjz6EpW4OrJSI)
- "One app to $4k MRR without marketing" — marketplace demand alone. — [Indie Hackers](https://www.indiehackers.com/post/one-app-to-4k-mrr-without-marketing-two-other-apps-failed-f0d6e46b6f)
- Freemius: integrations, referrals and community-led distribution more dependable than paid; SEO is "the slow route". — [Freemius 2025](https://freemius.com/blog/state-of-micro-saas-2025/); [Freemius alt channels](https://freemius.com/blog/alternative-saas-acquisition-channels/)
- MicroConf: SEO + word of mouth = highest-impact early channels. — [MicroConf](https://microconf.com/founders/0-10k-arr)
- Free tools resistant to AI summarisation (compounding asset) — [Ahrefs](https://ahrefs.com/blog/the-free-tools-seo-strategy/)
- Product Hunt: slow four-month decline in users after launch spike. — [Indie Hackers](https://www.indiehackers.com/post/what-i-learned-getting-my-first-50-users-from-product-hunt-and-why-the-next-500-feel-impossible-73eac1a6b8)
- Paid ads: 7+ months to returns or unclear attribution. — [Freemius citing MicroConf](https://freemius.com/blog/state-of-micro-saas-2025/)

### Inferences
- Suggested channel ranking for this reader (compounding × fit × time): 1) marketplace app on a non-monday.com, non-competing platform (Shopify, Chrome, Google Workspace, WordPress, Figma) seeded by personal outreach for reviews; 2) one or two free tools + integration/comparison pages for SEO/GEO; 3) targeted cold outreach only for validation and seeding; 4) Reddit/community as research and occasional helpful answers; 5) skip paid ads and treat Product Hunt as optional.
- Note even "compounding" marketplace apps carry ongoing support load (reviews depend on good support — one founder named great support as the key to maintaining rating) and platform API changes. — [Indie Hackers: Shopify SaaS in 6 weeks](https://www.indiehackers.com/post/i-built-a-shopify-saas-app-within-6-weeks-launched-3-days-ago-heres-my-honest-report-9744e9e0b1)

### Gaps
- No quantitative longitudinal data comparing channel decay/compounding curves for micro-SaaS.

---

## 5. Realistic time and customer count to reach ~$2.5k MRR per channel

### Takeaway
Customer count is pure arithmetic: $2.5k MRR = 250 customers at $10/mo, 100 at $25, 50 at $50, 25 at $100. Timelines in case studies range from under a year (Shopify apps with good review velocity) to 2–3 years (most), and survivor bias is severe — many apps never pass a few hundred dollars MRR.

### Cited Findings (timelines from case studies)
- Shopify: WideBundle $25k MRR in <1 year; Shopify micro-SaaS $25k MRR/20k users in 14 months; CA$78k MRR in 3 years. — [WideBundle](https://www.indiehackers.com/post/how-we-validated-grew-a-shopify-app-to-25k-mo-in-less-than-a-year-159f82699c); [14 months](https://www.indiehackers.com/post/how-i-grew-my-shopify-micro-saas-to-25k-mrr-and-20k-users-in-14-months-01c5ce798c); [3 years](https://www.indiehackers.com/post/i-bootstrapped-a-shopify-app-to-78k-cad-mrr-in-3-years-ask-me-anything-5fbbc2b886)
- Solo dev, $0→$1k MRR in 8 months (Habit Pixel). — [Indie Hackers](https://www.indiehackers.com/post/from-0-to-1k-mrr-in-8-months-bootstrapping-habit-pixel-as-a-solo-dev-684b6c056d)
- Chrome: AI Toolbox 5-figure MRR within <2 years of Sept 2024 launch (2 founders). — [Indie Hackers](https://www.indiehackers.com/post/ltsw3AYvsvslFIYZtYZG)
- Google Sheets extension, part-time solo dev with full-time job: ~$1.6k MRR. — [Indie Hackers](https://www.indiehackers.com/post/how-i-built-a-google-sheets-extension-making-1-6k-mrr-b42d845e6a)
- Reddit: 60 customers in 45 days (self-reported, one founder). — [Indie Hackers](https://www.indiehackers.com/post/how-i-got-my-first-60-customers-from-reddit-without-spending-a-dime-on-ads-3d19b2c47c)
- Product Hunt: typical outcomes from $0 to ~$543 from a top-3 finish. — [Product Hunt](https://www.producthunt.com/p/indiemerger/we-placed-3rd-on-product-hunt-and-earned-543)
- Low price points grow slowly: $1–9 entry plans add ~$316 new MRR/month on average vs ~$1,073 for $1,000+ plans (MicroConf 2024). — [MicroConf](https://microconf.com/founders/10k-100k-arr)
- Paid ads: 7+ months to see returns for many founders. — [Freemius](https://freemius.com/blog/state-of-micro-saas-2025/)
- Cold email math: at ~3.4% average reply rate (Instantly) — [Instantly](https://instantly.ai/blog/cold-email-reply-rate-benchmarks).

### Inferences (estimates, not sourced figures)
- Marketplace (Shopify/Chrome/Workspace) at $15–$30/mo: ~85–170 paying customers; plausibly 6–18 months if the niche has search demand and the founder seeds ~20–50 reviews early; many apps stall well below this.
- Cold outreach at $50–$100/mo: 25–50 customers. Assuming ~3–5% reply and maybe 10–20% of positive replies converting, roughly 2,500–10,000 targeted emails — feasible in 3–9 months but each customer requires continued effort; churn replacement keeps it linear.
- SEO/free tools: typically 6–12+ months before meaningful organic signups; slow start but compounding; AIOs shrink the ceiling for informational content.
- Reddit/communities: can produce the first 10–60 customers within weeks for the right niche, but hard to sustain to 100–250 customers without daily participation.
- Product Hunt / paid ads: unlikely to reach $2.5k MRR on their own at these price points.
- Reasonable plan for this reader: price at $29–$49/mo (50–85 customers needed), distribute via a non-competing marketplace, use SDR skills to get the first 20–50 customers/reviews manually, add 1–2 free tools for SEO/GEO, then let marketplace ranking compound.

### Gaps
- No credible aggregate dataset on median time-to-$2.5k MRR by channel (MicroConf State of Independent SaaS full report not retrievable in this pass; stateofindiesaas.com is the place to check).
- Conversion rates from marketplace install → paid for micro-SaaS were not found as aggregate benchmarks.
- Churn rates by channel not researched.
