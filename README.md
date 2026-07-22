# coaching-cost-calculator

A Claude/agent skill that answers one buying question properly: **how much should a coach cost me?**

Not "it depends". A fair market range for the exact situation — coaching type, client role, coach territory, coach seniority, engagement length — anchored to ICF Global Coaching Study 2025, Tandem Coach 2026 credential bands, and 2026 CEE market data. Plus how to read the range: below it usually means a different seniority than claimed, above it means brand margin, and five red flags to check before paying anyone.

The skill teaches an agent to produce the estimate three ways: the calibrated MCP tool (`estimate_coaching_cost`, endpoint in SKILL.md, no auth), the interactive [web calculator](https://www.marian.coach/coaching-cost-calculator/), or the full pricing model included in the skill for standalone use.

Built from 3,400+ paid 1:1 mentoring sessions with 300+ engineering leaders since 2019 — by someone whose own public price list sits inside these bands.

## Install

Copy this folder into your skills directory:

```
git clone https://github.com/marian-kamenistak/coaching-cost-calculator.git ~/.claude/skills/coaching-cost-calculator
```

Then ask: "how much should an executive coach cost?"

## License

MIT. By [Marian Kamenistak](https://www.marian.coach/) — engineering-leadership mentor.
