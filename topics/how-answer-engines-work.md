---
title: How answer engines work
parent: Topics
nav_order: 1
topic_id: "1"
---

# How answer engines work

*How AI answer engines select, retrieve and cite sources: retrieval and grounding, query fan-out, citation behaviour, AI crawlers. The technical foundation for the other topics.*

## State of the art

**Retrieval and query fan-out**
- As of November 2026, Google's official documentation says that AI Overviews and AI Mode may issue several related searches across subtopics (query fan-out), which lets them show a wider set of links than classic Search; the two features may use different models, so their links can differ. [Google Search Central](https://developers.google.com/search/docs/appearance/ai-features) [single source]
- As of November 2026, Ahrefs, a vendor, describes ChatGPT as writing its own search queries, with about 1.6 queries per response in its tests, and reports 83% of answers to brand questions cited the brand's own site. [Ahrefs](https://ahrefs.com/blog/where-does-chatgpt-get-its-information) [single source]
- As of November 2026, a meta-analysis cites, as a secondary report of a vendor study, an AirOps study in which 85% of retrieved pages were never cited and 32.9% of cited pages ranking in the top 20 appeared only for a fan-out query. [Growth Memo](https://www.growth-memo.com/p/ai-search-meta-analysis-q4-2026) [single source]
- As of December 2026, an audit of four models' web-search APIs (960 calls, not peer reviewed) found only about 9% of 2,015 derived queries matched the user's literal prompt (none for OpenAI) and about 13% recurred across identical runs. [Terra and Cortiz](https://arxiv.org/abs/2612.03698) [single source]
- As of December 2026, OpenAI's help page says ChatGPT search turns the prompt and context into one or more search queries, and that relevance, recency and intent affect which results appear and how prominently; location, memory and other search providers can also play a part. [OpenAI Help Center](https://help.openai.com/en/articles/20001763-chatgpt-search-recommendation-ranking-and-personalization) [single source]

**Citation selection**
- As of July 2026, a preprint survey (not peer reviewed) of 45 GEO studies finds topical relevance and position within the retrieved context are the most reproducible levers, generic heuristics transfer poorly across engines, and the original GEO gains hold only for sources already in the context. [Critical GEO survey](https://arxiv.org/abs/2607.14035) [single source]. The original paper reported gains of up to 40% in visibility. [Aggarwal et al.](https://arxiv.org/abs/2311.09735)
- As of November 2026, Ahrefs, a vendor, finds off-site mentions correlate with AI mentions, strongest for Reddit ranking threads (0.75) and weakest for ChatGPT; brand size explains part of the link and causation is not shown. [Ahrefs](https://ahrefs.com/blog/mention-types-ai-visibility) [single source]. Content-format detail is on [Content optimization](content-optimization.html).
- As of 2026, according to secondary coverage (the original article could not be accessed), a study of 100 B2B "best" queries found that a brand's own listicle was cited in AI Overviews but the brand was omitted from the recommendation in about 69% of cases. [Search Engine Land](https://searchengineland.com/google-ai-overviews-cite-self-serving-listicles-recommend-competitors-480573) [single source]
- As of May 2026, a preprint benchmark of ranking-manipulation methods found simple black-box rewriting matched or beat gradient-based attacks on a small open model and could evade some detectors, a reminder that citation signals can be gamed. [GEO-Bench](https://arxiv.org/abs/2605.29107) [single source]
- Citation persistence is short: as of September 2026, Profound, a vendor, reports a median citation half-life of 11 days across 883,000 pages and seven engines. Full detail on [Measurement and impact](measurement-and-impact.html). [Profound](https://www.tryprofound.com/blog/the-half-life-of-an-ai-citation-is-11-days) [single source]

- As of November 2026, Google's documentation says AI Overviews and AI Mode draw on ranked Search index results and related searches, ground and corroborate the response against web pages, then display links; a response may be withheld for sensitive topics or lack of reliable consensus. [Google Search Central](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality) [single source]
- As of December 2026, a preprint on 80 policy briefs and a controlled selection test finds that what a model can read matters: removing a candidate source's longer excerpt cut its selection rate by about 20 to 40 points across six models. [Algaba et al.](https://arxiv.org/abs/2612.08965) [single source]
- As of December 2026, a preprint testing one since-retired OpenAI model found an identical source was cited in about 49% of answers when placed first in the context and 10% when last; context position is not the same as search rank. [Mehri et al.](https://arxiv.org/abs/2612.45621) [single source]
- As of December 2026, according to Profound, a vendor, ChatGPT asked personal follow-up questions in 19% of commercial responses and Gemini in 7%, and about four in five later responses that named brands added a new one. [Profound](https://www.tryprofound.com/blog/answer-engines-ask-questions-while-they-recommend) [single source]
- As of December 2026, according to Profound, a vendor, Claude Code used the web in only 3% of 2,877 runs asking it to plan developer projects, reading project files before naming products. [Profound](https://www.tryprofound.com/blog/how-claude-code-recommends-developer-tools) [single source]
- As of November 2026, according to Profound, a vendor, YouTube is the most cited domain in AI Overviews (8.75% citation share) and AI Mode (7.68%) but ranks 361st in ChatGPT (0.03%), so citation sources differ sharply by engine. [Profound](https://tryprofound.com/blog/youtube-is-the-most-cited-domain-in-google-ai-overviews-and-ai-mode) [single source]
- As of November 2026, in HubSpot data analysed by Kevin Indig (about 210M prompt runs, May-September 2026), citations and brand mentions did not move together (Gemini +0.92, Perplexity +0.67, ChatGPT -0.23 correlation over July-September) and engine releases shifted citations per prompt by 27-55% within weeks. Detail on [Measurement and impact](measurement-and-impact.html). [Growth Memo](https://www.growth-memo.com/p/denominaitor) [single source]

**Crawlers, controls and data sources**
- As of November 2026, in a matched comparison by Kevin Indig and AirOps (the author advises AirOps), sites blocking OpenAI's GPTBot while allowing its search bots were cited about 30% less in ChatGPT (3.9 vs 5.6 per 10,000 answers), and sites outside the top 1 million were named 27-29% less often; the author notes selection bias and an inconclusive 8-week before/after test. [Growth Memo](https://www.growth-memo.com/p/the-impact-of-blocking-ai-training) [single source]
- As of December 2026, Google's official blog says Favorites, a button for a site, makes favorited sites more likely to appear as supporting links in AI Mode and AI Overviews. [Google Search Central Blog](https://developers.google.com/search/blog/2026/12/the-ai-search-conversation) [single source]
- As of October 2026, Google's official announcement says Google supports a shared robots.txt token for AI training preferences (draft IETF AIPREF work), treated as a Google-Extended disallow; sites that allow Google-Extended can be eligible for Gemini Apps grounding responses. Google plans support in 2027. [Google Search Central Blog](https://developers.google.com/search/blog/2026/10/ai-training-control) [single source]
- As of November 2026, Google's official documentation states that AI features need only normal indexing and snippet eligibility, with preview limits set through nosnippet, data-nosnippet, max-snippet or noindex. [Google Search Central](https://developers.google.com/search/docs/appearance/ai-features) [single source]
- As of November 2026, ChatGPT answers draw on training data, live search, licensed publisher content and user context, according to Ahrefs, a vendor, which also reports only about 8% of ChatGPT citations rank in the Google or Bing top 10 for the same prompt. [Ahrefs](https://ahrefs.com/blog/where-does-chatgpt-get-its-information) [single source]

**Pointers**
- Usage data on how people use ChatGPT (6.9% of prompts involve researching a brand to buy from): see [Measurement and impact](measurement-and-impact.html).

## Open contradictions

- **How closely citations follow classic rankings.** Ahrefs reports about 8% of ChatGPT citations in the Google or Bing top 10 ([Ahrefs](https://ahrefs.com/blog/where-does-chatgpt-get-its-information)); Google says generative features are rooted in core ranking and quality systems ([Google guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)). The measures, engines and dates differ, and none of these is a controlled comparison.
- **Do training-bot blocks cost visibility?** Indig and AirOps find GPTBot blockers cited about 30% less in ChatGPT while overall mentions held within 7% ([Growth Memo](https://www.growth-memo.com/p/the-impact-of-blocking-ai-training)); the author's own 8-week before/after test was inconclusive, and the comparison may reflect which sites choose to block.
- **Do generic GEO tactics work?** The original GEO paper reports gains of up to 40% ([paper](https://arxiv.org/abs/2311.09735)); the 2026 survey argues these gains hold only for already-retrieved content and do not show organic discoverability ([survey](https://arxiv.org/abs/2607.14035)). A NeurIPS 2026 paper reports that diagnosing why a page is not cited beats generic rewrites in its benchmark ([AgentGEO](https://arxiv.org/abs/2603.09296)).

## Last updated

2027-01-01, run 2027-01-01.

## Sources

{% include topic-sources.html %}
