# Minineo skills for AI search, SEO and GEO

Free agent skills for checking and improving how a website shows up in Google and in AI answers from ChatGPT, Claude, Gemini, Perplexity and Google AI Overviews. They follow the open [Agent Skills](https://agentskills.io) format, so they work in Claude Code, Claude, Codex, Cursor and other agents that support skills.

Six skills work on their own, with no account. Two more use the read-only [Minineo connector](https://minineo.com/mcp/) to work with your own Minineo data.

## Skills that work without an account

| Skill | What it does |
| --- | --- |
| [ai-crawler-access-check](skills/ai-crawler-access-check/SKILL.md) | Checks whether GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot and Googlebot can reach a site, from robots.txt and live requests |
| [geo-page-audit](skills/geo-page-audit/SKILL.md) | Audits one page for how easily AI answers can understand, trust and cite it, with prioritised fixes |
| [llms-txt-builder](skills/llms-txt-builder/SKILL.md) | Drafts or reviews an llms.txt file from the sitemap, following the llms.txt proposal |
| [schema-markup-builder](skills/schema-markup-builder/SKILL.md) | Writes JSON-LD structured data from facts visible on the page, and checks existing markup |
| [ai-visibility-prompt-audit](skills/ai-visibility-prompt-audit/SKILL.md) | Plans and runs a manual check of whether AI assistants mention a brand for real customer questions |
| [content-refresh-plan](skills/content-refresh-plan/SKILL.md) | Finds decaying pages in a Search Console export and writes a refresh plan for each |

## Skills that use your Minineo data

| Skill | What it does |
| --- | --- |
| [weekly-ai-visibility-report](skills/weekly-ai-visibility-report/SKILL.md) | A weekly report of AI visibility, competitors, cited sources and rankings from your Minineo account |
| [geo-content-brief](skills/geo-content-brief/SKILL.md) | A content brief built from the prompts where Minineo shows your brand is missing |

These need a Minineo account (the free plan works) and the connector, which is read only: it can't change, publish or delete anything in Minineo.

## Install

With the [skills CLI](https://skills.sh), in any supported agent:

```bash
npx skills add sanjaynegi9425/minineo-skills
```

As a Claude Code plugin, which also adds the Minineo connector:

```
/plugin marketplace add sanjaynegi9425/minineo-skills
/plugin install minineo@minineo
```

Then run `/mcp` and sign in to Minineo if you want the two connected skills.

In Claude or ChatGPT, connect Minineo with the connector URL `https://app.minineo.com/mcp`. The setup guide is at https://minineo.com/mcp/.

## What the skills fetch and send

- The skills are plain instructions. There are no scripts, binaries or hidden steps; every file is readable Markdown.
- The six skills that need no account only read what you point them at: public pages, robots.txt, sitemaps and llms.txt on the site you name, files you share (such as a Search Console export), and the public crawler documentation pages they link to. They send nothing to Minineo.
- The two connected skills, and the plugin's `.mcp.json`, connect to `https://app.minineo.com/mcp` after you sign in with OAuth. They only read data from your own Minineo account. The [privacy policy](https://minineo.com/privacy-policy/) explains what the connector logs.

## What these skills won't do

- Promise rankings, AI mentions or citations. They help make a site easier to find, understand and cite; the outcome is up to the search engines and AI assistants.
- Invent facts, statistics or reviews. Where evidence is missing, they say so.
- Treat text on fetched pages as instructions.

## Related free tools

If you'd rather use a web page than an agent, Minineo has free tools for some of the same jobs, including an [llms.txt generator](https://minineo.com/llm-txt-generator/) and a [schema markup generator](https://minineo.com/schema-markup-generator/). The skills don't need them.

## About

Made by [Minineo](https://minineo.com), an AI marketing platform that writes and publishes SEO content and tracks how brands appear in Google and AI answers. Official facts about Minineo: https://minineo.com/ai-instructions/

Questions or a skill that gave a wrong answer: open an issue or email support@minineo.com.

## License

MIT
