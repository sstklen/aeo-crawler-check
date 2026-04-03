# AI Crawler Health Check

**Is your website visible to AI?**

20 AI crawlers visit your site every day — GPTBot, ClaudeBot, PerplexityBot, Googlebot, and more.
But do you know which ones can actually access your content?

**Free check in 10 seconds** &rarr; [aeo.washinmura.jp/crawl-check](https://aeo.washinmura.jp/crawl-check)

![AI Crawler Behavior](demo.gif)

---

## What It Does

Enter any URL. Get instant results:

| Check | What You Learn |
|-------|---------------|
| **20 AI Crawlers** | Which bots can access your site, which are blocked |
| **AEO Score** | Your Answer Engine Optimization score (0-100) |
| **Optimization Score** | How AI-ready your content is (0-100) |
| **9-Point Breakdown** | Exactly where you lose points and how to fix it |
| **Fix Recommendations** | Copy-paste code to improve your score |
| **Crawler Animation** | Watch how AI bots actually walk your site |

## Quick Start

### Browser

Visit [aeo.washinmura.jp/crawl-check](https://aeo.washinmura.jp/crawl-check) and enter your URL.

Available in: [English](https://aeo.washinmura.jp/crawl-check?lang=en) | [Japanese](https://aeo.washinmura.jp/crawl-check?lang=ja) | [Chinese](https://aeo.washinmura.jp/crawl-check?lang=zh)

### CLI (curl)

```bash
curl -X POST https://aeo.washinmura.jp/api/v1/crawl-check \
  -H "Content-Type: application/json" \
  -d '{"url": "your-site.com"}'
```

### Claude Code (MCP)

Add to your `settings.json`:

```json
{
  "mcpServers": {
    "crawl-check": {
      "url": "https://aeo.washinmura.jp/mcp/crawl-check"
    }
  }
}
```

Then just say: *"Check the AEO health of example.com"*

### Cursor / Windsurf

Same MCP config as Claude Code.

### Python

```python
import requests

r = requests.post(
    "https://aeo.washinmura.jp/api/v1/crawl-check",
    json={"url": "your-site.com"}
)
print(r.json())
```

### Node.js

```javascript
const r = await fetch("https://aeo.washinmura.jp/api/v1/crawl-check", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ url: "your-site.com" }),
});
console.log(await r.json());
```

## Scoring Breakdown

Your AEO Score is calculated from 9 dimensions:

| Dimension | Points | What It Checks |
|-----------|:------:|---------------|
| robots.txt | 25 | Do AI crawlers have permission to enter? |
| sitemap.xml | 15 | Can crawlers find your site structure? |
| lastmod | 5 | Do crawlers know what's fresh? |
| llms.txt | 20 | Is there an AI-readable summary? |
| JSON-LD | 10 | Structured data for AI understanding |
| LLMs-Txt directive | 5 | Does robots.txt point to llms.txt? |
| Sitemap directive | 5 | Does robots.txt point to sitemap? |
| FAQ Schema | 5 | Can AI cite your Q&A directly? |
| Homepage accessible | 5 | Can crawlers reach your front page? |
| **Total** | **100** | |

## 20 AI Crawlers We Check

| Crawler | Company |
|---------|---------|
| GPTBot | OpenAI |
| ChatGPT-User | OpenAI |
| OAI-SearchBot | OpenAI |
| ClaudeBot | Anthropic |
| Claude-SearchBot | Anthropic |
| Google-Extended | Google |
| Googlebot | Google |
| Bingbot | Microsoft |
| PerplexityBot | Perplexity |
| Applebot | Apple |
| Amazonbot | Amazon |
| Bytespider | ByteDance |
| xAI-Grok | xAI |
| MistralAI-User | Mistral |
| meta-externalagent | Meta |
| CohereBot | Cohere |
| Bravebot | Brave |
| YandexBot | Yandex |
| DuckDuckBot | DuckDuckGo |
| CCBot | Common Crawl |

## Features

- **Free** — No signup, no API key, no cost
- **Fast** — Results in 10 seconds
- **Visual** — Animated crawler behavior visualization
- **Actionable** — Copy-paste fix code included
- **Multi-language** — Japanese, English, Chinese
- **API + MCP** — Integrate with any AI tool
- **Data-driven** — Based on 780,000 real AI crawler behavior records

## What is AEO?

**Answer Engine Optimization (AEO)** is the practice of making your website visible and citable by AI systems like ChatGPT, Claude, Perplexity, and Google AI Overviews.

Traditional SEO optimizes for search engine rankings. AEO optimizes for AI answers.

## Built By

[Washinmura (和心村)](https://washinmura.jp) — A company in Boso Peninsula, Japan, building AI-powered tools for the new search era.

## License

This tool is free to use. The hosted service is provided at [aeo.washinmura.jp](https://aeo.washinmura.jp).
