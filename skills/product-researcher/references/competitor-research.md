# Competitor Research Reference

How to conduct deep competitive research once you understand what the product does. This phase produces a **Competitive Brief** with actionable strategic insights.

## Step 1: Identify the Competitive Set

Using the Product Profile from Phase 1, identify competitors at three levels:

### Direct Competitors (3-5)
Products that solve the same problem for the same users in the same way. These appear in head-to-head evaluations.

**How to find them:**
- Web search: "[product category] alternatives", "[product name] vs", "[product category] comparison"
- Review sites: G2, Capterra, TrustRadius — search the product category
- "Awesome" lists: GitHub awesome-lists for the relevant technology or category
- Product Hunt: Search the category for recently launched competitors
- If the product has a README with a "comparison" or "alternatives" section, start there

### Indirect Competitors (2-3)
Products that solve the same problem differently, or general-purpose tools that people use as substitutes.

**How to find them:**
- Think about what users did before this product existed
- Search for "[problem the product solves] without [product category]"
- Check support forums and Reddit for "what do you use instead of [category]?"

### Adjacent Competitors (1-2)
Products that don't compete today but could expand into this space.

**How to find them:**
- Look for platforms with similar user bases that could add this functionality
- Check what large companies (Google, Microsoft, AWS, etc.) are doing in adjacent spaces
- Look at VC-backed startups in related categories

## Step 2: Deep Research per Competitor

For each direct competitor, research these dimensions. Use web search aggressively — don't rely on memory alone.

### Product & Features
- Visit their product/features page — what capabilities do they advertise?
- Check their docs/API reference — what's the actual feature depth?
- Look at their changelog/blog — what have they shipped recently?
- Try their demo or free tier if available — how does the actual experience compare?

### Pricing & Packaging
- Visit the pricing page — what's the model? (per-seat, usage-based, flat rate, freemium)
- What's included at each tier?
- What's the entry price? Enterprise pricing?
- Are there any publicly known discounts or negotiation patterns?

### Positioning & Messaging
- Homepage headline — how do they describe themselves in one sentence?
- Who do they say they're for? (check case studies, testimonials, "built for" sections)
- What category do they claim? Do they try to create a new category?
- What's their primary differentiator?

### Customer Sentiment
- G2/Capterra/TrustRadius reviews: What do users love? What do they complain about?
- Reddit/HackerNews discussions: Search "[competitor name]" for unfiltered opinions
- GitHub issues (if open source): What are users requesting? What's broken?
- Support forums: What questions come up repeatedly?

### Company & Momentum
- Founding date, team size, funding (Crunchbase, LinkedIn)
- Recent press coverage or announcements
- Job postings — what roles are they hiring for? (signals strategic direction)
- GitHub stars/contributors (if open source) — growth trajectory

## Step 3: Feature Comparison Matrix

Build a comparison matrix covering the key capability areas. Rate each competitor using:

| Rating | Meaning |
|--------|---------|
| **Strong** | Market-leading capability. Deep, well-executed, customers praise it |
| **Adequate** | Functional. Gets the job done but not differentiated |
| **Weak** | Exists but limited. Significant gaps or poor execution |
| **Absent** | Doesn't have this capability |

Group capabilities into areas that matter to buyers, not internal architecture. Include the user's own product in the matrix.

## Step 4: Competitive Landscape Map

Position competitors on two meaningful axes. Good axis pairs:

- **Simplicity ↔ Power** vs. **Individual ↔ Team** (reveals market segment)
- **Breadth ↔ Depth** vs. **SMB ↔ Enterprise** (reveals product strategy)
- **Open Source ↔ Proprietary** vs. **Developer ↔ Non-technical** (reveals distribution strategy)
- **Self-serve ↔ Sales-led** vs. **Horizontal ↔ Vertical** (reveals go-to-market)

Choose axes that reveal meaningful strategic differences in this specific market.

## Step 5: SWOT Analysis

For the user's product relative to the competition:

### Strengths
Where the product genuinely excels vs. competitors. Be specific — "better UX" is vague; "onboarding takes 2 minutes vs. competitors' 30-minute setup" is useful.

### Weaknesses
Where competitors are ahead. Be honest — a SWOT that doesn't surface real weaknesses is useless. Look at what customers of competitors praise that this product lacks.

### Opportunities
Gaps in the market that no one is serving well:
- Features customers ask for that no competitor does well
- Market segments that are underserved
- Trends (AI, privacy, open source, etc.) that could shift competitive dynamics
- Pricing or packaging innovations that could change the game

### Threats
Competitive moves that could hurt the product's position:
- Competitors investing heavily in areas where this product is strong
- Platform risk — a large company adding this as a feature
- Open source alternatives commoditizing paid features
- Market consolidation through acquisitions

## Step 6: Synthesize into Opportunities

This is the most important step — everything above is research; this is the insight.

For each opportunity identified, document:
1. **The gap**: What's missing or poorly served in the market?
2. **The evidence**: Which competitors are weak here? What are users saying?
3. **The fit**: How well does this align with the product's current architecture and strengths?
4. **The urgency**: Are competitors moving toward this? Is user demand growing?

Rank opportunities by a combination of market impact and feasibility. These feed directly into Phase 3 (Ideation).

## Tips

- **Competitor research has a shelf life.** Note the date of your research and flag areas that change quickly (pricing, recent launches).
- **Be honest about competitor strengths.** Dismissing competitors makes the analysis useless for decision-making.
- **Customer reviews are the most underrated source.** Marketing pages show the best case. Reviews show reality.
- **Job postings reveal strategy.** A competitor hiring ML engineers signals an AI push. A competitor hiring enterprise sales signals upmarket movement.
- **Don't just compare features — compare experiences.** Two products can have the "same" feature but wildly different quality of execution.
- **The best competitive insight is what NOT to build.** Sometimes the research shows that a feature area is well-served and you should differentiate elsewhere.
