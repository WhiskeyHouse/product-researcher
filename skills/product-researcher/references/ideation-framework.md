# Feature Ideation Framework

How to generate and evaluate feature ideas grounded in competitive research and codebase reality. This phase produces an **Ideation Report** with prioritized feature ideas across three horizons.

## Inputs

Before ideating, you should have:
1. **Product Profile** (from Phase 1) — what the product does, its tech stack, and architecture
2. **Competitive Brief** (from Phase 2) — competitive gaps, opportunities, and SWOT analysis

If either is missing, do a quick version of the relevant phase before proceeding.

## Step 1: Opportunity Mapping

Start by listing the opportunities identified in the Competitive Brief. For each, ask:

1. **Is this a real gap or a feature that users don't actually need?** Check for evidence of demand (user requests, competitor traction, market trends).
2. **Does this fit the product's identity?** A developer tool shouldn't necessarily add a visual dashboard just because competitors have one — unless developers are actually asking for it.
3. **Is this technically feasible given the architecture?** Some ideas are great but would require fundamental rewrites. Flag these for the Moonshots horizon.

## Step 2: Ideation Techniques

Use multiple lenses to generate ideas. Don't rely on just one.

### Gap-Filling
Look at the feature comparison matrix. For each area where the product is "Weak" or "Absent" but competitors are "Strong":
- Is this a table-stakes feature users expect? → Quick Win candidate
- Is this a differentiator that could flip the competitive dynamic? → Strategic Bet candidate

### User Journey Mapping
Walk through the key user journeys the product supports:
1. What's the first thing a new user does? Where do they get stuck?
2. What's the core daily workflow? What friction points exist?
3. What happens when users outgrow the product? What's missing at scale?

For each friction point or gap, brainstorm features that could address it.

### "What If" Exploration
Push beyond incremental improvements:
- What if this product could do [unexpected capability]?
- What if we applied [emerging technology — AI, real-time collaboration, etc.] to the core workflow?
- What if we served [adjacent user persona] in addition to the primary users?
- What if we eliminated the most common support ticket / FAQ?

### Competitive Leapfrogging
Instead of matching competitors, look for ways to skip ahead:
- What are competitors building toward that isn't done yet?
- What would make a competitor's current advantage irrelevant?
- What would users switch for overnight?

### Integration & Ecosystem
- What tools do users already use alongside this product?
- What manual copy-paste workflows exist between tools?
- What integrations would make this product the "center of gravity" in the user's workflow?

## Step 3: Categorize by Horizon

Sort every idea into one of three horizons:

### Quick Wins (Days to Weeks)
- Small, well-defined features
- Close an obvious competitive gap or friction point
- Low technical risk — buildable with the current architecture
- Disproportionate user impact relative to effort

**Examples**: Adding an export format, improving an error message, adding a missing filter, supporting a common integration

### Strategic Bets (Weeks to Months)
- Medium features that create meaningful differentiation
- Require some design and technical work but aren't architectural rewrites
- Address a competitive opportunity with evidence of user demand
- Could become a "reason to choose" the product over competitors

**Examples**: Building an AI-powered feature, adding a collaboration layer, creating a marketplace/plugin system, supporting a new platform

### Moonshots (Months to Quarters)
- Big features that could redefine the product's market position
- May require significant architectural changes
- Higher risk but potentially transformative
- Often anticipate where the market is heading rather than where it is

**Examples**: Entering an adjacent market, building a platform/API layer, fundamentally reimagining the core workflow

## Step 4: Evaluate Each Idea

For every idea, document:

| Field | Description |
|-------|-------------|
| **Name** | Short, descriptive name |
| **Description** | 2-3 sentences explaining what it is and why it matters |
| **Horizon** | Quick Win / Strategic Bet / Moonshot |
| **Competitive gap** | Which competitive opportunity does this address? |
| **User evidence** | What evidence exists that users want this? |
| **Effort** | S (days) / M (weeks) / L (months) / XL (quarters) |
| **Impact** | Low / Medium / High — how much does this improve the product? |
| **Risk** | Low / Medium / High — how uncertain is the effort or outcome? |
| **Dependencies** | What else needs to exist first? |

## Step 5: Assemble the Ideation Report

Structure the report as:

1. **Executive Summary**: 3-5 sentences. What's the overall strategic direction? What are the 2-3 biggest opportunities?
2. **Quick Wins** (sorted by impact/effort ratio): The low-hanging fruit. Recommend starting here.
3. **Strategic Bets** (sorted by competitive urgency): The medium-term investments. Pick 2-3 to pursue.
4. **Moonshots** (sorted by potential impact): The long-term vision. Pick 1 to explore.
5. **Rejected Ideas**: Ideas you considered but don't recommend, with brief rationale. This is valuable — it shows the team what you evaluated and why you said no.

## Tips

- **Quantity first, quality second.** Generate lots of ideas before filtering. It's easier to kill bad ideas than to force good ones.
- **Tie every idea to evidence.** "We should add X" is an opinion. "Competitors A and B both have X, users on G2 request it frequently, and it closes our biggest feature gap" is a recommendation.
- **Be honest about effort.** Underestimating effort is the most common failure in product planning. When in doubt, size up.
- **Don't neglect Quick Wins.** Strategic Bets are sexier, but a handful of Quick Wins shipped fast often has more cumulative impact than one big bet delivered late.
- **The best ideas often combine lenses.** A feature that closes a competitive gap AND smooths a user journey friction point AND enables an integration is almost certainly worth building.
- **Kill ideas early.** If an idea doesn't have clear user evidence or competitive rationale, don't carry it forward just to have more options. A shorter, stronger list is more useful than a long list padded with maybes.
