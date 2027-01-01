---
title: Content optimization
parent: Topics
nav_order: 2
topic_id: "2"
---

# Content optimization

*What makes content more likely to be retrieved and cited: structure, schema markup, formats, crawlability for AI crawlers.*

## State of the art

**What the engine owner says**
- As of May 2026, Google's official guide says generative AI features rest on core Search ranking and quality systems, that it does not treat AEO or GEO as separate disciplines, and that mass-producing pages for query variations is scaled content abuse. It recommends original content with first-hand experience and a distinct point of view, solid technical basics, and Merchant Center and Business Profile feeds for commerce and local. [Google guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide), [announcement](https://developers.google.com/search/blog/2026/05/a-new-resource-for-optimizing) [single source]
- As of May 2026, the same official guide says Google Search does not use llms.txt or Markdown files, that content chunking, special phrasing for AI and special schema are not needed, and that manufactured mentions do not help. [Google guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) [single source]
- As of November 2026, Google's official documentation says it requires only indexing and snippet eligibility for AI Overviews and AI Mode; no additional markup or files. [Google Search Central](https://developers.google.com/search/docs/appearance/ai-features) [single source]
- As of December 2026, a Google blog post says existing SEO guidance remains valid and advises unique first-hand content, images and video, and participation in web discussions (paid participation must be disclosed); it adds that no agreed term exists (AEO, GEO, AI SEO). [Google Search Central Blog](https://developers.google.com/search/blog/2026/12/the-ai-search-conversation) [single source]

**What studies suggest**
- As of November 2026, according to SearchPilot, a vendor of SEO testing, only 12 of 115 controlled page changes on 38 domains raised Google AI impressions (median +18%), 98 showed no clear change, and 10 of the 17 changes with a measurable AI effect had an unclear effect on organic traffic; a key-takeaways section at Omio raised AI-assistant visits but likely cost about 6.5% of organic sessions. [Search Engine Journal](https://www.searchenginejournal.com/google-ai-impressions-no-clear-traffic-change-searchpilot/599461) [single source]
- As of November 2026, according to iPullRank, an agency using Profound data, best-of lists took a larger share of shopping citations in the Black Friday lead-up (ChatGPT 38% in early November 2025 vs 66% in 2026) and ChatGPT shifted to pages with the current year in the URL (53% of Black Friday citations). Detail on [Case studies and benchmarks](case-studies-and-benchmarks.html). [iPullRank](https://ipullrank.com/black-friday-ai-search-shopping) [single source]
- As of November 2026, Profound, a vendor, finds 69.3% of long-form videos cited by Google's AI engines have under 10,000 views, which suggests video cited need not be popular. See [How answer engines work](how-answer-engines-work.html). [Profound](https://tryprofound.com/blog/youtube-is-the-most-cited-domain-in-google-ai-overviews-and-ai-mode) [single source]
- As of November 2026, according to a vendor study (Ahrefs), off-site presence correlates with AI visibility: in 260M prompts for 10,000 US brands, Reddit ranking-thread mentions correlated at 0.75, webpage mentions 0.70, news 0.67 and YouTube 0.64 with AI mentions; a 10x rise in webpage mentions went with about 3.7x more AI mentions. Correlation, partly explained by brand size. [Ahrefs](https://ahrefs.com/blog/mention-types-ai-visibility) [single source]
- As of 2026, listicles are heavily cited but self-promotional ones often do not earn the recommendation: the brand was cited yet omitted in about 69% of 100 B2B queries, and a preprint also found ranked listicles to be the top cited format, about 21% of citations (see [Case studies and benchmarks](case-studies-and-benchmarks.html)). [Search Engine Land](https://searchengineland.com/google-ai-overviews-cite-self-serving-listicles-recommend-competitors-480573) [corroborated]
- As of November 2026, Ahrefs, a vendor, found no statistically meaningful change in ChatGPT citations after adding structured data in one of its studies, which is consistent with Google's statement that no special schema exists for AI features. [Ahrefs](https://ahrefs.com/blog/where-does-chatgpt-get-its-information) [single source]
- As of July 2026, a preprint survey of the GEO literature finds that citation-oriented rewrites can impair retrieval and that gains from generic tactics are not shown to increase organic discoverability. [Critical GEO survey](https://arxiv.org/abs/2607.14035) [single source]. See [How answer engines work](how-answer-engines-work.html) for the retrieval detail.
- As of November 2026, a paper accepted at NeurIPS 2026 reports that diagnosing why a page is not cited and repairing that problem raised citation rates by 15-40% (relative) while changing about 5% of content, against 25% for baselines; generic optimization could harm long-tail content. Benchmark evidence, not live traffic. [AgentGEO](https://arxiv.org/abs/2603.09296) [single source]
- As of December 2026, according to Ahrefs, a vendor, 54% of pages ChatGPT cited had a passage directly answering the question against 22% of skipped pages (about 3,000 pages), and adding schema changed citations by a non-significant +2.2%. Correlational apart from its own schema test. [Ahrefs](https://ahrefs.com/blog/how-to-get-cited-by-chatgpt) [single source]
- As of December 2026, according to Peec AI, a vendor, pricing is the largest source of AI claims that contradict brands' own facts, so published prices are worth auditing. Detail on [Measurement and impact](measurement-and-impact.html). [Peec AI](https://peec.ai/blog/pricing-contradictions) [single source]

## Open contradictions

- **Is there special optimization for AI search?** Google says it is still SEO with no special markup or files ([guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)); the original GEO paper reports content tactics can lift visibility by up to 40% ([paper](https://arxiv.org/abs/2311.09735)), and the 2026 survey says that holds only for already-retrieved content ([survey](https://arxiv.org/abs/2607.14035)). Google also advises against the chunking and rewriting that many practitioners recommend. A NeurIPS 2026 paper finds targeted, page-specific repairs raise citation rates in benchmarks, which is not a test on Google's features ([AgentGEO](https://arxiv.org/abs/2603.09296)).
- **Off-site mentions.** Google says manufactured mentions are not helpful ([guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)); Ahrefs finds mentions strongly correlated with AI visibility, without showing causation ([Ahrefs](https://ahrefs.com/blog/mention-types-ai-visibility)). These claims address different things (inauthentic versus organic mentions) and are kept side by side.

## Last updated

2027-01-01, run 2027-01-01.

## Sources

{% include topic-sources.html %}
