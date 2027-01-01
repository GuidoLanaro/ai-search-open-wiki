---
title: Measurement and impact
parent: Topics
nav_order: 3
topic_id: "3"
---

# Measurement and impact

*How visibility and traffic from answer engines are measured, and what the data says about click loss and user behaviour.*

## State of the art

**First-party measurement**
- As of June 2026, according to Google's official announcement, Search Console has Search Generative AI performance reports showing impressions of a site's URLs in AI Overviews, AI Mode and Discover, by page, country and date (device for Search only); impressions were the only metric at launch (clicks and CTR followed in December, below), and the reports reached all sites worldwide as of 31 August 2026. [Google Search Central Blog](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports), [documentation](https://developers.google.com/search/docs/appearance/ai-features) [single source]
- As of November 2026, OpenAI offers a Business Hub (beta from 10 November) with mentions, clicks, CTR and top topics over 7 or 28 days. According to a vendor review by Peec AI, it does not show prompts, fan-out queries, competitors or recommendations, and CTR was below 1% for nearly every brand it checked. [OpenAI](https://openai.com/index/introducing-businesses-chatgpt), [Peec AI](https://peec.ai/blog/chatgpt-business-hub) [single source]

- As of December 2026, according to Google's announcement, Search Console now adds clicks and average CTR to the generative AI reports for Search and Discover, which previously showed impressions only; an Insights card groups similar queries with impression share ranges, and platform properties (Instagram, TikTok, X, YouTube) and property groups are rolling out gradually. [Google Search Central Blog](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights) [single source]
- As of December 2026, the Search Console API returns generative AI clicks, impressions and CTR, with history back to 18 May 2026, but no average position or query-level breakdown. [Google Search Central Blog](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms) [single source]
- As of December 2026, iPullRank, an agency, cautions that the new AI CTR blends AI Overviews and AI Mode, counts impressions for links users may never see and omits unlinked mentions, so it is an early signal rather than a KPI. [iPullRank](https://ipullrank.com/search-console-ai-clicks) [single source]
- As of November 2026, Semrush, a vendor, launched a modeled "AI-influenced traffic" metric covering visits after an AI mention, including direct and branded-search visits within 24 hours, with US and UK data first; Semrush says each figure is an estimate. [Semrush](https://www.semrush.com/blog/ai-influenced-traffic-metric) [single source]
- As of November 2026, in HubSpot data analysed by Kevin Indig (about 210M prompt runs on ChatGPT, Gemini and Perplexity), citations and modeled referrals correlated negatively on all three engines (-0.36 to -0.58) and citations and mentions diverged, so engine-wide totals can distort brand metrics. Aggregate data, sponsored issue. [Growth Memo](https://www.growth-memo.com/p/denominaitor) [single source]
- As of November 2026, according to SearchPilot, a vendor, AI impressions moved in 17 of 115 tests while 10 of those 17 had no clear organic traffic effect, so impressions and traffic should be tracked separately. [Search Engine Journal](https://www.searchenginejournal.com/google-ai-impressions-no-clear-traffic-change-searchpilot/599461) [single source]

**Reliability of visibility metrics**
- As of December 2026, a vendor-linked preprint testing one tracker on Claude found that with 20 questions a brand's visibility must move about 18 points to be a real change (about 31 if the question list changes), and that adding questions helps more than repeating them. [Kumar and Kumari](https://arxiv.org/abs/2612.20318) [single source]
- As of December 2026, a study of Google AI Mode and Perplexity found brand mention status changed in 13.1% of consecutive US answers; brands with an own-site link were more often named the following week, which does not show cause. Only the abstract was read. [Castells](https://doi.org/10.1344/bid2026.57.08) [single source]
- As of December 2026, in HubSpot data analysed by Kevin Indig (sponsored issue), citation counts swung far more than brand mentions; he advises tracking total citations, citations per answer and citation share together. [Growth Memo](https://www.growth-memo.com/p/citation-churn) [single source]
- As of December 2026, according to Peec AI, a vendor, Bing AI Mode tracks Copilot closely (89% of top-3 brands shared across 100+ projects), with only two days of Copilot data after its latest update. [Peec AI](https://peec.ai/blog/bing-ai-mode-copilot) [single source]
- As of December 2026, according to Peec AI, a vendor, pricing made up 38.5% of AI claims contradicting brands' own facts (about 50,000 claims); the contradiction rate for pricing was 6.06%. A contradiction is not necessarily an engine error. [Peec AI](https://peec.ai/blog/pricing-contradictions) [single source]

**Click loss and traffic**
- As of November 2026, Ahrefs, a vendor, estimates AI Overviews cut CTR by about 24.4% net in France (31,612 keywords, June-October 2026, non-AIO keywords as control), with position 1 down about 26% and commercial queries about 20%; this sits inside the range of the meta-analysis below. [Ahrefs](https://ahrefs.com/blog/ai-overviews-ctr-france) [single source]
- As of December 2026, in Search Console data for nine sites, Kevin Indig estimates non-AI clicks fell 16.7% while AI clicks grew 6.8% (total -14.6%); AI CTR was 17% below classic Search overall but 48% above it without navigational pages. [Growth Memo](https://www.growth-memo.com/p/everything-we-ever-wanted-to-know) [single source]
- As of December 2026, according to Amsive, an agency, across 270 US domains AI's share of web clicks rose from 11.6% to 14.4% while total web clicks fell 18.0% (June to November); the top 1,000 pages per domain, directional only. [Amsive](https://www.amsive.com/insights/seo/googles-generative-ai-report-a-270-domain-review) [single source]
- As of December 2026, a controlled test by SparkToro and Really Good Data found GA4 failed to attribute 21.3% of sessions from untagged test links; no Claude referral (0 of 63) was credited, against 57 of 62 for Perplexity and 78 of 87 for ChatGPT. [SparkToro](https://sparktoro.com/blog/dark-traffic-study-2026-google-analytics-missed-the-source-of-1-in-5-visits) [single source]
- As of November 2026, a single meta-analysis of 32 independent studies with differing results finds clicks fall when AI answers appear but the size varies by design: Pew 8% vs 15% of visits with a click; Ahrefs position-one CTR 1.6% vs a modeled 3.7%; a field experiment -39.8% outbound organic clicks; Wikipedia referrals -5.45%; Semrush/Datos found a slight zero-click decline. No pooled estimate exists. [Growth Memo](https://www.growth-memo.com/p/ai-search-meta-analysis-q4-2026) [single source]
- As of November 2026, Similarweb panel data show browser visits to the web 12.2% below the Q1 2022 peak and visits per user down about 29%, without attributing this to AI. [SparkToro](https://sparktoro.com/blog/new-research-traffic-to-the-open-web-has-fallen-24-in-5-years) [single source]
- As of October 2026, two independent practitioner studies, both secondary, cited by Rand Fishkin find AI referral traffic small: all LLMs 0.73% of traffic across 100 sites, organic about 39 times AI traffic across 95 UK sites. [SparkToro](https://sparktoro.com/blog/is-ai-visibility-a-marketing-boondoggle) [corroborated]

**User behaviour**
- As of November 2026, in a 12,321-user US ChatGPT panel, 12.1% of responses included a brand and 6.9% of prompts involved researching a brand to buy from; the author argues Google remains the main driver of AI visibility. [SparkToro](https://sparktoro.com/blog/we-analyzed-11800-chatgpt-prompts-from-12000-users-to-answer-how-do-americans-use-ai-tools-in-2026) [single source]
- As of November 2026, Semrush, a vendor, reports AI Overviews on 88% of 400 tracked US commercial keywords (a narrow sample: banking, ecommerce, software), up from about 46% a year earlier. [Semrush](https://www.semrush.com/blog/ai-overviews-commercial-modifiers-study) [single source]
- As of September 2026, Profound, a vendor, reports that a page's median citation share halves 11 days after its peak (883,000 pages, seven engines), so snapshot metrics age quickly. [Profound](https://www.tryprofound.com/blog/the-half-life-of-an-ai-citation-is-11-days) [single source]
- B2B: as of November 2026, a survey of 200 software buyers found AI chats added a vendor to the shortlist for 62.7% of those with vendors in mind. See [Case studies and benchmarks](case-studies-and-benchmarks.html).

## Open contradictions

- **How much do AI answers cost in clicks?** Estimates range from about 5% (Wikipedia referrals) to 40-58% fewer clicks, while Semrush/Datos found only a slight zero-click drop for keywords gaining AI Overviews ([Growth Memo](https://www.growth-memo.com/p/ai-search-meta-analysis-q4-2026)). The studies measure different things (referrals, CTR, zero-click share) and are not directly comparable.
- **Is AI visibility worth budget?** Rand Fishkin argues it should be funded as a brand channel and not a traffic channel, given tiny referral shares ([SparkToro](https://sparktoro.com/blog/is-ai-visibility-a-marketing-boondoggle)); vendors report visibility effects on brand-site visits (Profound: +2.07 percentage points in seven days after a ChatGPT mention, cited in [Growth Memo](https://www.growth-memo.com/p/ai-search-meta-analysis-q4-2026)). A Growth Memo test of 12 sites found no reliable link between AI visibility and branded or direct traffic.

## Last updated

2027-01-01, run 2027-01-01.

## Sources

{% include topic-sources.html %}
