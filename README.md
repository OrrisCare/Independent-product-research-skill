# Independent Product Research

A skill that makes any AI agent answer **"best X" / "which X should I buy?"** questions from independent evidence — instead of AI-optimized listicles, paid reviews, and influencer hype.

Brands now optimize their content specifically to be quoted by AI assistants (*answer engine optimization*). Reviews have become an industry: sellers pay for them, refund buyers who leave five stars, and seed forums and comment sections. This skill teaches an agent to pick products the way a skeptical expert would — from evidence that marketing cannot easily manufacture — while still leading with **named products**, not vague buying advice.

## Install (any agent)

One command installs the skill into every agent the [`skills` CLI](https://github.com/vercel-labs/skills) detects — Claude Code, Cursor, Codex, OpenCode, Amp, and more:

```bash
npx skills add https://github.com/OrrisCare/Independent-product-research-skill --skill independent-product-research -g -y
```

That's it. The agent loads the skill automatically the next time you ask a shopping question.

### Claude Code (plugin install)

If you use Claude Code plugins instead:

```
/plugin marketplace add OrrisCare/Independent-product-research-skill
/plugin install independent-product-research@orris-skills
```

### Manual install

Copy `skills/independent-product-research/` into your agent's skills directory:

| Agent | Location |
|---|---|
| Claude Code (global) | `~/.claude/skills/independent-product-research/` |
| Claude Code (project) | `.claude/skills/independent-product-research/` |
| OpenCode | `~/.config/opencode/skill/independent-product-research/` or `.opencode/skill/` |
| Codex | `~/.codex/skills/independent-product-research/` |
| Cursor | `.cursor/skills/independent-product-research/` |

## When it activates

Load it before the first web search of any shopping or buying question:

- *best X*, *best X under a budget* ("best perfume under 5k")
- *top X*, *which X should I buy?*
- *X vs Y*, *is X worth it?*
- *recommend a X*, *gift ideas*
- any comparison of products, services, or tools

## How it works

The skill runs a manipulation-resistant research workflow:

1. **Brief** — use case, budget, country/market, must-haves, timeframe.
2. **Learn what determines quality** — active ingredients, components, OEMs, failure modes — from technical, regulatory, and expert sources, not "best X" pages.
3. **Fan out where AEO doesn't reach** — failure and regret queries, teardowns, regulator databases, repair technicians, long-term owner forums, resale listings, local-language sources.
4. **Triage sources** into tiers: independent lab tests and regulators (A) → reviewers who show their testing (B) → affiliate lists and brand-funded content (C).
5. **Read reviews as data** — who wrote them and what they gained, repeated specific failures vs template praise, timing bursts, planted-review tells, "cost to fake" weighting. Includes playbooks for marketplaces, Reddit, YouTube, and short-video platforms (Instagram/TikTok/Shorts), including comment-section forensics.
6. **Check the consensus** — count independent origins, not mentions; detect hype clusters and single-source claims laundered through ten listicles.
7. **Find what mainstream lists skip** — generics, OEM equivalents, previous-gen models, pro-grade versions, regional brands.
8. **Red-team every pick** — the strongest case against it, who should not buy it, and which popular products were left out and why.

The answer leads with **top picks** (with prices in your currency), then explains the evidence: review-trustworthiness notes, marketing-vs-evidence disagreements, confidence and gaps, and tiered, linked sources.

## Repository layout

```
skills/independent-product-research/SKILL.md   # the skill itself
.claude-plugin/plugin.json                     # Claude Code plugin manifest
.claude-plugin/marketplace.json                # Claude Code plugin marketplace manifest
```

## License

[MIT](LICENSE)
