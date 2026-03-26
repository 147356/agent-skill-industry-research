# Analysis Frameworks Reference

## Table of Contents
1. PEST Model
2. Market Sizing Methodology
3. Industry Lifecycle Models
4. Competition Analysis Frameworks
5. Company Analysis Models
6. Strategy Recommendation Matrix

---

## 1. PEST Model (Macro Driver Analysis)

### How to Apply

For each dimension, research and answer these specific questions:

**P — Policy & Regulation:**
- What government policies directly affect this industry? (subsidies, restrictions, licensing)
- Is the regulatory trend tightening or loosening?
- Are there upcoming policy changes that could reshape the industry?
- Cross-border: how do different jurisdictions regulate this space?

**E — Economy:**
- What's the industry's relationship to GDP / economic cycles?
- How does consumer spending power affect demand?
- What are the pricing trends? Deflationary or inflationary?
- Capital availability: is funding flowing into this sector?

**S — Society:**
- What demographic trends drive demand? (aging, urbanization, education levels)
- Are consumer preferences shifting in relevant ways?
- What's the public perception / trust level of this industry?
- Cultural factors that affect adoption?

**T — Technology:**
- What are the core enabling technologies?
- Where is the technology on the maturity curve?
- Are there emerging technologies that could disrupt the current paradigm?
- What's the pace of innovation? Fast iteration or slow/capital-intensive R&D?

**Five Production Factors supplement:** Capital, Technology, Labor, Land/Resources, Data. Which of these is the binding constraint in this industry?

### Output Format

Produce a summary table:

| PEST Dimension | Key Findings | Impact (Positive/Negative/Neutral) | Confidence |
|---------------|-------------|-----------------------------------|------------|
| Policy | ... | ... | High/Med/Low |
| Economy | ... | ... | ... |
| Society | ... | ... | ... |
| Technology | ... | ... | ... |

---

## 2. Market Sizing Methodology

### Top-Down Approach

Start from the largest defensible number and narrow down:

```
Step 1: Total Addressable Market (TAM) — the entire revenue opportunity
Step 2: Serviceable Addressable Market (SAM) — segment you can actually serve
Step 3: Serviceable Obtainable Market (SOM) — realistic near-term capture
```

Example structure:
```
National GDP → Industry share of GDP → Target sub-industry → Target geography → Target segment
```

### Bottom-Up Approach

Build from unit economics up:

```
Market Size = Number of Target Customers × Penetration Rate × ARPU × Purchase Frequency
```

For B2B: Number of enterprises × adoption rate × average contract value
For B2C: Target population × awareness × conversion × average spend
For platform: Active users × monetization rate × ARPU

### Advanced: Funnel Decomposition

```
Total population
  × Target demographic %
  × Awareness rate
  × Consideration rate
  × Conversion rate
  × Retention rate
  × Average transaction value
  × Annual frequency
  = Market size
```

### Validation Rules

- Top-Down and Bottom-Up should converge within 30%
- If divergence >50%, review each assumption individually
- Always cite: data source, data year, and key assumptions
- Use conservative/base/optimistic scenarios (not just one number)
- Cross-check against reported revenues of known players (if top 5 players have X revenue and ~Y% market share, does that imply a total market consistent with your estimate?)

---

## 3. Industry Lifecycle Models

### Four-Stage Lifecycle

| Stage | Key Signals | What to Research |
|-------|-------------|-----------------|
| **Introduction** | Few players, low penetration (<5%), most companies unprofitable, high uncertainty | Technology readiness, early adopter feedback, regulatory stance |
| **Growth** | Rapid revenue growth (>20% CAGR), new entrants flooding in, prices declining | Market share shifts, unit economics trends, scale advantages forming |
| **Maturity** | Growth slowing (<10%), consolidation happening, margins stabilizing | Pricing power, switching costs, incremental innovation vs. disruption risk |
| **Decline** | Market shrinking, substitutes taking share, players exiting | Remaining profit pools, consolidation opportunities, potential pivots |

### Gartner Hype Cycle Overlay

For technology-driven industries, assess position on:

```
Technology Trigger → Peak of Inflated Expectations → Trough of Disillusionment → Slope of Enlightenment → Plateau of Productivity
```

Key judgment: Is current hype justified by fundamentals, or is a correction coming?

### Crossing the Chasm (Geoffrey Moore)

```
Innovators (2.5%) → Early Adopters (13.5%) → [CHASM] → Early Majority (34%) → Late Majority (34%) → Laggards (16%)
```

The chasm between early adopters and early majority is where most industries/products fail. Signs of successful crossing:
- Reference customers in mainstream segments (not just tech enthusiasts)
- Repeatable sales process (not just founder-led deals)
- Pragmatic use cases (not just visionary ones)
- Support ecosystem forming (implementation partners, training, etc.)

---

## 4. Competition Analysis Frameworks

### Lanchester's Laws — Market Structure Classification

| Market Structure | Threshold | Implication |
|-----------------|-----------|-------------|
| Complete Monopoly | #1 >73.9% | Market locked; entry nearly impossible |
| Dominant Position | #1 >41.7% AND >1.7× #2 | Leader is relatively safe |
| Duopoly | Top 2 combined >73.9%, gap <1.7× | Two-player game |
| Oligopoly | Top 3 combined >73.9% | Unstable; could consolidate further |
| Fragmented | #1 <26.1% | Opportunity for newcomers; consolidation likely |

### Porter's Five Forces — Detailed Application

For each force, rate as High / Medium / Low and explain:

**1. Threat of New Entrants:**
- Economies of scale required?
- Capital requirements to compete?
- Regulatory/licensing barriers?
- Access to distribution channels?
- Proprietary technology or IP needed?

**2. Threat of Substitutes:**
- Are there alternative solutions to the same problem?
- What's the price-performance ratio of substitutes?
- How high are switching costs?

**3. Buyer Power:**
- How concentrated are buyers? (few large vs. many small)
- How price-sensitive are they?
- Can they easily switch to competitors?
- Do they have leverage over pricing?

**4. Supplier Power:**
- How concentrated are key suppliers?
- Are there substitute inputs?
- How important is the industry to suppliers?
- Can suppliers forward-integrate?

**5. Competitive Rivalry:**
- How many competitors of similar size?
- Industry growth rate (fast growth reduces rivalry)
- Product differentiation level
- Exit barriers (high barriers = intense rivalry)

### Moat Analysis (Buffett Framework)

Four types of sustainable competitive advantage:

**Intangible Assets:**
- Patents (quantity, quality, remaining life)
- Brand (pricing power, customer loyalty)
- Licenses/permits (regulatory barriers)

**Network Effects:**
- Does each additional user make the product more valuable?
- Single-sided or multi-sided?
- Local or global network effects?

**Switching Costs:**
- Procedural: time, effort, learning curve to switch
- Financial: contractual lock-in, migration costs
- Relational: trust, customization, emotional attachment

**Cost Advantages:**
- Process-driven: proprietary methods, efficiency
- Location-driven: proximity to resources or customers
- Resource-driven: exclusive access to inputs
- Scale-driven: volume advantages in purchasing, production, distribution

Moat health check: Look at gross margin trends and fee ratios over 3-5 years. Widening margins suggest a strengthening moat.

### Competitive Comparison Table Template

| Dimension | Company A | Company B | Company C |
|-----------|-----------|-----------|-----------|
| Founded | | | |
| Headquarters | | | |
| Core Product | | | |
| Revenue / Funding | | | |
| Growth Rate | | | |
| Market Share | | | |
| Key Differentiator | | | |
| Moat Type | | | |
| Strengths | | | |
| Weaknesses | | | |
| Investment Rating (1-5) | | | |

---

## 5. Company Analysis Models

### Growth Flywheel Types

Identify which positive feedback loop drives each company:

**Scale Advantage:** Scale up → Unit cost down → Margins up → Reinvest in scale
- Typical: heavy-asset industries, manufacturing, logistics
- Key metric: cost curve slope

**R&D Driven:** Invest in R&D → Tech breakthrough → Premium pricing → More R&D budget
- Typical: pharma, deep tech, semiconductor
- Key metric: R&D expense ratio, patent pipeline

**Brand Momentum:** Scale up → Brand spending → Consumer awareness → Demand growth → Scale up
- Typical: consumer goods, consumer services
- Key metric: customer acquisition cost trend, brand recall

### Financial Analysis Framework (for companies with available data)

| Metric | What It Tells You |
|--------|-------------------|
| Revenue & growth rate | Scale and momentum |
| Gross margin | Pricing power and cost structure |
| Net margin | Overall profitability efficiency |
| Operating cash flow | Is profit real or accounting? |
| Revenue concentration (top 5 clients) | Customer dependency risk |
| R&D as % of revenue | Innovation investment level |
| Debt/equity ratio | Financial leverage risk |
| Working capital cycle | Operational efficiency |

Key question: **Where is the company's inflection point?** — the moment when growth accelerates or the business model proves out.

---

## 6. Strategy Recommendation Matrix

Based on competitive landscape type, recommend differentiated strategies:

| Landscape Type | Characteristics | Recommended Approach |
|---------------|----------------|---------------------|
| **Policy-Led** | Government controls pace and direction | Follow policy direction; avoid restricted areas; monitor regulation closely |
| **Import Dominated** | Foreign players control the market | If market is educated: back teams with frontier technology; If not: watch or make small bets |
| **Domestically Dominated** | Local leaders control the market | Tech-driven segments: find acquirable niche players; Channel-driven: assess channel capability |
| **Underdeveloped** | No clear leader yet | Good entry timing; evaluate both tech AND channel capabilities; consider portfolio approach |
| **Awaiting Market Education** | First-of-kind product, market not yet aware | Extremely high execution risk; team quality is paramount; the innovator may not be the winner |

For each recommendation, specify:
- Confidence level (High / Medium / Low)
- Key assumptions that must hold true
- Trigger events that would change the recommendation
- Timeline for re-evaluation
