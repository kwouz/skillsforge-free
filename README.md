# SkillsForge — Free SEO Meta Generator

A free Claude Code skill that generates Google-perfect title tags and meta descriptions for any URL or topic.

## What it does

- Title tag: 50–60 chars, primary keyword, brand suffix
- Meta description: 140–160 chars, value + soft CTA
- 3 variants per page for A/B testing
- Proven CTR copy patterns (numbers, year freshness, anti-clickbait)

## Install (Claude Code)

```bash
mkdir -p ~/.claude/skills/seo-meta-generator
curl -sL https://raw.githubusercontent.com/kwouz/skillsforge-free/main/SKILL.md > ~/.claude/skills/seo-meta-generator/SKILL.md
```

Restart Claude Code. Then:

```text
> Generate meta tags for: [your page topic or URL]
```

## Install (Codex CLI)

```bash
mkdir -p ~/.codex/skills/seo-meta-generator
curl -sL https://raw.githubusercontent.com/kwouz/skillsforge-free/main/SKILL.md > ~/.codex/skills/seo-meta-generator/SKILL.md
```

## Install (Cursor)

Append to your project's `.cursorrules`:

```bash
curl -sL https://raw.githubusercontent.com/kwouz/skillsforge-free/main/SKILL.md >> .cursorrules
```

## License

MIT — use freely, modify freely, redistribute freely.

## Want more?

This is 1 of 11 skills in the **SkillsForge SEO/GEO Pack**:

- `seo-pseo-generator` — programmatic SEO that ranks (1k-100k pages)
- `geo-aeo-optimizer` — get cited by ChatGPT, Claude, Perplexity, Gemini
- `schema-markup-engineer` — JSON-LD for every page type
- `content-brief-builder` — production-grade briefs in one pass
- `technical-seo-auditor` — 9-bucket site audit
- `keyword-cluster-mapper` — turn keywords into topical clusters
- `internal-linking-architect` — pillar/cluster topology + orphan rescue
- `ai-mentions-monitor` — daily AI search share-of-voice dashboard
- `backlink-outreach-engine` — white-hat outreach at scale
- `gbp-local-seo` — Google Business Profile + local citations

**$49 lifetime** at [skillsforge-landing.vercel.app](https://skillsforge-landing.vercel.app)
