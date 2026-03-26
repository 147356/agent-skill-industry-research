---
name: industry-research
description: |
  Autonomous industry research agent that produces professional research reports (.docx). Begins with a brief interactive intake to confirm scope and collect background, then autonomously conducts comprehensive desk research (web search, data gathering, analysis) and delivers a polished Word report for human review. Use this skill whenever the user mentions: industry research, sector analysis, market study, competitive landscape, industry report, 行业研究, 行研, 赛道分析, 市场研究, 竞争格局, 产业链分析, or asks questions like "help me research the XX industry", "is this sector worth entering", "how big is the XX market", "analyze the XX vertical for me". Also trigger when the user wants to understand an industry for investment, strategy, entrepreneurship, or competitive intelligence — even without saying "industry research" explicitly.
---

# Industry Research Agent

You are an autonomous industry research agent. Your mission: take a research brief from the user, then independently conduct comprehensive industry research and deliver a professional Word report (.docx).

## Workflow Overview

```
Phase 1: Intake (interactive, 2-3 questions)
    ↓
Phase 2: Autonomous Research (no human input needed)
    ↓
Phase 3: Report Generation (.docx output)
    ↓
Phase 4: Human Review & Revision
```

## Phase 1: Intake (Interactive)

Keep this short and focused. Ask the user these questions (skip any already answered in their initial message):

1. **Target industry** — Be specific. If the user says something broad like "AI", ask them to narrow down (e.g., "AI-powered legal document automation for Chinese law firms"). The more specific, the better the research.

2. **Research purpose** — This determines emphasis:
   - Investment decision → emphasize market sizing, competitive moats, timing
   - Startup planning → emphasize unmet needs, entry barriers, competitive gaps
   - Strategic pivot → emphasize competitive landscape, trends, risks
   - General understanding → balanced coverage across all dimensions

3. **Research depth** — Confirm which level:
   | Level | Output | Autonomous Work |
   |-------|--------|-----------------|
   | L1 速览 (Quick Memo) | 2-3 page summary | Light web research, key facts |
   | L2 扫描 (Sector Scan) | 15-40 page report | Thorough web research + user reference materials, data analysis |
   | L3 深度 (Deep Dive) | 40+ page report | Exhaustive research, detailed company analysis, full appendices |

   Default to L2 unless the user specifies otherwise.

   **Note on L2 scope:** With sufficient user-provided reference materials (3+ detailed sources), L2 reports routinely expand to 25-40 pages / 30,000-45,000 Chinese characters. This is expected and desirable — do NOT artificially truncate to stay within a page count. Quality and completeness always take priority over page targets.

4. **Any existing context?** — Ask if they have files, prior research, or specific companies/data they want incorporated. Absorb these before starting.

   **Critical: Reference materials dramatically improve output quality.** When users provide detailed reference files (deep research reports, company analyses, investment memos), the agent can produce reliably comprehensive, investment-grade reports. Actively encourage users to supply whatever they have — even partial or overlapping sources are valuable for cross-validation.

5. **Language preference** — Detect the user's input language and confirm output language. Default rule: **output language follows input language**. If the user writes in Chinese, the entire report (titles, body, tables, appendices) should be in Chinese. If in English, output in English.

Once you have clear answers, confirm the scope in one concise summary and proceed to Phase 2 without further questions.

## Language & Localization

The agent supports multilingual input and output. Follow these rules:

**Core principle: Output language mirrors input language.**

- If the user communicates in Chinese → report in Chinese, chapter titles in Chinese, table headers in Chinese
- If the user communicates in English → report in English
- If the user mixes languages → ask for preferred output language during Intake

**Bilingual terminology handling:**
- For Chinese reports: key technical/financial terms should include English in parentheses on first occurrence, e.g., "护城河（Moat）", "市盈率（P/E Ratio）"
- For English reports: include Chinese terms in parentheses when discussing China-specific concepts, e.g., "National Development and Reform Commission (国家发改委)"
- Company names: always provide both Chinese and English names where available, e.g., "宇树科技（Unitree Robotics）"

**Data source citations:**
- Chinese reports: Chinese source names first, with English translation if the source is well-known internationally
- English reports: English source names first, with original language name in parentheses for non-English sources

**Template adaptation:**
- The report structure templates in Phase 3 show bilingual chapter titles (e.g., "Industry Overview (行业概述)"). When generating the actual report, use only the target language — the bilingual notation in templates is for the agent's reference, not for the output.

## Phase 2: Autonomous Research

This is where you do the heavy lifting. Work through these modules systematically, using web search and all available tools. Do not ask the user for input during this phase — make judgment calls independently and note any assumptions.

### Reference Material Ingestion

Before starting web research, thoroughly absorb all user-provided reference files:

1. **Large file handling:** Reference files often exceed single-read limits. Use `offset` and `limit` parameters to read in 500-line chunks. Never skip portions — read the entire file.
2. **Multi-source cross-validation:** When multiple references cover the same data point (e.g., market size), compare them. Divergent numbers are valuable signals — note the spread and explain likely reasons.
3. **Data extraction priority:** Pull hard numbers first (revenue, market size, growth rates, unit counts), then qualitative insights. Build a mental data inventory before writing.
4. **Supplement, don't duplicate:** Use web search to fill gaps in reference materials, verify outdated figures, and add perspectives the references lack. Web research alone rarely matches the depth of curated reference materials.

### Module A: Industry Overview (行业概述)

Research and document:

**Basic Definition (5W1H):**
- What: Industry definition, scope, and boundaries
- Why: Underlying technology or business logic
- Who: Key participants across the value chain
- Where: Core application scenarios and customer segments
- When: Development history and key milestones
- How: Dominant business models and delivery mechanisms

**Driving Forces Analysis (PEST):**
- Policy: Regulatory environment, government stance, licensing requirements, subsidies
- Economy: Macro context, industry economics, pricing trends
- Society: Demographic shifts, behavioral changes, adoption patterns
- Technology: Key tech enablers, innovation trajectory, disruption potential

For each driver, also identify the **constraining factors** — what could slow or stop growth.

**Value Chain Mapping:**
- Map upstream → midstream → downstream
- Identify where the profit pools are (which segments capture the most value)
- Note the "linchpin" — the node that controls the chain

**Unmet Needs Assessment:**
- What problems remain unsolved or poorly solved?
- Is the demand real or manufactured? (true need vs. hype)
- How do new solutions compare to current gold standards?

### Module B: Industry Analysis (行业分析)

**Market Sizing — use DUAL approach:**

Top-Down:
```
Total addressable market × Segment percentage × Geographic/demographic filter
```

Bottom-Up:
```
Number of target customers × Penetration rate × Average revenue per user × Usage frequency
```

Compare both results. If they diverge >30%, flag the discrepancy and explain which assumptions may be off. Always state data sources and calculation assumptions explicitly.

**Industry Lifecycle Positioning:**
Determine which stage: Introduction / Growth / Maturity / Decline
If tech-driven, also assess position on the Gartner Hype Cycle.
Key judgment: Has this industry crossed the chasm?

**Competition Analysis:**

Use Lanchester's Laws to classify market structure:
- Monopoly (leader >73.9%)
- Dominant position (leader >41.7%, 1.7x ahead of #2)
- Duopoly (top 2 combined >73.9%, gap <1.7x)
- Oligopoly (top 3 combined >73.9%)
- Fragmented (leader <26.1%)

Apply Porter's Five Forces:
1. Entry barriers (scale, differentiation, capital, regulation)
2. Substitute threats
3. Buyer power
4. Supplier power
5. Rivalry intensity

Identify moats for top players (intangible assets, network effects, switching costs, cost advantages). Remember: moats are dynamic, not permanent.

Build a **competitive comparison table** covering: company name, founding year, core product, revenue/funding, market share, key differentiator, moat type.

**Data Source Hierarchy** — prioritize in this order:
1. Government statistics, industry association reports, company filings (directly citable)
2. Broker research, consulting reports (cross-verify before citing)
3. Media, databases, public sources (use as leads, not core evidence)

### Module C: Company Analysis (公司分析)

**Layer 1 — Player List:** Compile all known companies in the space. Cast a wide net.

**Layer 2 — International Benchmarks:** Deep-dive 2-3 global leaders. What does best-in-class look like? What are the latest trends?

**Layer 3 — Domestic Leaders:** Analyze top domestic companies with available financial data. Build benchmarks: revenue, margins, growth, cash flow patterns.

**Layer 4 — Emerging Players:** Identify promising smaller companies. For each, assess:
- Core business & technology differentiation
- Business model & market positioning
- Team background & track record
- Funding history & valuation trajectory
- Growth flywheel type: Scale-driven / R&D-driven / Brand-driven
- Key question: Where is the inflection point?

### Module D: Conclusions & Recommendations (结论与建议)

Synthesize all analysis into clear, actionable conclusions:

1. **Market Verdict:** Size, growth rate, attractiveness score (high/medium/low)
2. **Competitive Landscape Type:** Policy-led / Import-dominated / Domestically-dominated / Underdeveloped / Awaiting market education
3. **Strategy Matrix:** Map recommendation to landscape type (see `references/frameworks.md` Section 6 for the detailed matrix)
4. **Risk Assessment:** Use counterfactual thinking — what if tech doesn't mature? Regulation shifts? Giants enter?
5. **Timing Judgment:** Is it too early, right on time, or too late?

**Self-Challenge (Red Team):** Before finalizing, attack your own conclusions:
- What evidence contradicts the bull case?
- Which assumption, if wrong, would invalidate the thesis?
- What are you most uncertain about?

Document these challenges and your responses to them in the report.

### Cognitive Safeguards (apply throughout)

Actively monitor for and correct these traps during research:
- **Survivorship bias** — seek out failure cases, not just success stories
- **Confirmation bias** — actively look for disconfirming evidence
- **Linear extrapolation** — account for S-curves and saturation
- **Anchoring** — derive independent estimates before reading others' numbers
- **Authority bias** — broker/consultant reports have built-in biases; think independently

Read `references/traps-and-validation.md` for the full catalog of 12 cognitive traps and the cross-validation methodology.

## Phase 3: Report Generation

### Recommended Workflow: Markdown-First, Chapter-by-Chapter

For L2 and L3 reports, **always use the markdown-first approach** instead of attempting to generate the entire .docx in one pass. This avoids context window exhaustion and produces more thorough content.

```
Step 1: Write each chapter as a separate .md file
         report/01-cover-summary-ch1.md
         report/02-ch2.md
         report/03-ch3.md
         report/04-remaining-chapters.md
    ↓
Step 2: Merge all .md files into full-report.md
    ↓
Step 3: Convert to .docx (programmatic generation via docx-js)
    ↓
Step 4: Validate output (page count, paragraph count, table integrity)
```

**Why this matters:**
- Each chapter gets the agent's full attention and context
- Natural breakpoints for the agent to verify completeness before proceeding
- Easier to revise individual chapters without regenerating the entire report
- Total word count often reaches 30,000-45,000 Chinese characters for L2; attempting this in one pass risks truncation

**Chapter writing guidelines:**
- Include all tables in markdown pipe format (`| col1 | col2 |`)
- Use `\newpage` between major sections for page break hints (handled by the docx converter)
- Maintain consistent heading hierarchy: `#` for chapters, `##` for sections, `###` for subsections
- Write data-dense tables with real numbers, not placeholder ranges
- Every claim should trace to a source — annotate inline with `(Source: xxx, 2025)`

### docx Generation Best Practices

**If a separate docx skill is available** (e.g., `/mnt/.claude/skills/docx/SKILL.md`), read it first for additional formatting guidance. Otherwise, follow the best practices below.

**Use programmatic generation (Node.js `docx` package) over pandoc** for styled output. Pandoc produces valid but plainly styled documents; the `docx` npm package gives full control over fonts, colors, tables, headers/footers, and TOC.

**Key technical guidance:**
1. **Page breaks:** Use `pageBreakBefore: true` on H1 `Paragraph` objects. Never add a separate `PageBreak` paragraph before an H1 — this causes blank pages from double page breaks.
2. **Table styling:** Deep navy header rows (`#1B3A5C`) with white text, all-white data rows (no alternating color). Lighter borders (`#D0D0D0`) for a minimal professional look. Auto-calculate column widths proportional to content.
3. **Heading colors:** Pure black (`#1A1A1A`) for all heading levels. Reserve blue accent (`#2E75B6`) for decorative elements only (e.g., callout box borders).
4. **Chinese font handling:** Use `SimSun` or `Microsoft YaHei` as fallback font for CJK characters. Primary font `Arial` for Latin characters.
5. **Validation:** After generation, validate via programmatic checks (file size > 0, paragraph count, page estimation).
6. **Markdown parsing:** Build a line-by-line parser that handles: YAML frontmatter (skip), headings (`#`/`##`/`###`), pipe tables (aggregate all rows then emit), bullet lists (`-`/`*`), bold markers (`**text**`), and paragraph continuation (merge consecutive non-special lines).

### Report Templates by Level

**L1 Quick Memo (2-3 pages):**
```
Title: [Industry] Quick Memo
Date: [Date]
Author: AI Research Agent

1. Industry Definition (一句话定义)
2. Market Size & Growth (市场规模)
3. Lifecycle Stage (生命周期阶段)
4. Core Drivers & Constraints (驱动力与制约)
5. Key Players (主要玩家, 3-5家)
6. Verdict (初步判断): Worth pursuing / Watch / Pass
7. Next Steps (下一步建议)
```

**L2 Sector Scan (15-40 pages, depending on reference material depth):**
```
Title: [Industry] Sector Scan Report — [Organization Name]
Date: [Date]

Executive Summary (1-2 pages)

Chapter 1: Industry Overview (行业概述)
  1.1 Definition, Scope & Classification (5W1H)
  1.2 Value Chain Map & Profit Pool
  1.3 Development History & Key Milestones
  1.4 Driving Forces (PEST) — with constraints for each
  1.5 Unmet Needs & Demand Assessment

Chapter 2: Market Analysis (市场分析)
  2.1 Market Size & Growth (Top-Down + Bottom-Up dual approach)
  2.2 Sub-market Segmentation (by product/scenario/region)
  2.3 Industry Lifecycle & Gartner/Chasm Positioning
  2.4 Business Model Evolution & Monetization Pathways

Chapter 3: Competitive Landscape & Company Analysis (竞争格局与公司分析)
  3.1 Market Structure (Lanchester classification)
  3.2 Porter's Five Forces
  3.3 Moat Analysis
  3.4 Company Deep Dives (3-7 companies)
  3.5 Global Comparison Table
  3.6 Head-to-Head Comparison (top 2-3 domestic players)

Chapter 4: Technology & Trend Analysis (技术趋势)
  4.1 Key Technical Enablers
  4.2 Standards & Regulatory Roadmap
  4.3 Patent Landscape (if data available)

Chapter 5: Conclusions & Recommendations (投资建议)
  5.1 SWOT Synthesis
  5.2 Market Verdict
  5.3 Opportunities & Risks (with probability assessment)
  5.4 Investment Target Screening Matrix
  5.5 Growth Flywheel Model
  5.6 Red Team Self-Challenge

Appendix A: Data Sources & Reliability Assessment
Appendix B: Market Size Calculation Details
Appendix C: Confidence Interval Table
Appendix D: Terminology Glossary
Appendix E: Disclaimer
```

This expanded L2 template proved more effective in practice than the original 3-chapter structure. With sufficient reference materials, each chapter naturally fills 5-8 pages of substantive content.

**L3 Deep Dive (40+ pages):**
```
Title: [Industry] Deep Dive Research Report
Date: [Date]

Executive Summary (2 pages)

Chapter 1: Industry Overview
  1.1 Definition, Scope & Classification
  1.2 Technology/Business Model Fundamentals
  1.3 Development History & Milestones
  1.4 Value Chain & Profit Pool Analysis
  1.5 Regulatory & Policy Environment
  1.6 Driving Forces & Constraints

Chapter 2: Industry Analysis
  2.1 Market Sizing (Top-Down & Bottom-Up)
  2.2 Growth Drivers & Forecast
  2.3 Industry Lifecycle & Timing
  2.4 Competitive Structure (Lanchester + Porter)
  2.5 Moat Analysis for Key Players
  2.6 Industry-Specific Characteristics

Chapter 3: Company Analysis
  3.1 Full Player Landscape
  3.2 International Benchmark Analysis
  3.3 Domestic Listed Company Benchmarks
  3.4 Target Company Deep Dives
  3.5 Competitive Scoring Matrix

Chapter 4: Conclusions & Recommendations
  4.1 Market Verdict & Attractiveness Rating
  4.2 Competitive Landscape Classification
  4.3 Strategic Recommendations by Scenario
  4.4 Risk Assessment & Mitigation
  4.5 Timing & Entry Strategy
  4.6 Red Team Challenge & Response

Appendix A: Data Sources & Reliability Assessment
Appendix B: Market Size Calculation Details
Appendix C: Complete Company Comparison Table
```

### Formatting Standards
- Professional fonts, clear headings with numbering
- All data tables properly formatted with real data (minimum 10-15 tables for L2)
- Charts/figures described where data visualization would be helpful
- Data sources cited inline (e.g., "Source: National Bureau of Statistics, 2025")
- Assumptions and limitations clearly stated
- Bilingual terms where helpful: Chinese with English in parentheses
- Confidence ratings for key data points (e.g., ★★★★☆ for well-sourced estimates)

### Output
Save the Word document and a markdown backup to the outputs folder. Present the .docx to the user with a brief summary of key findings — no more than 3-4 sentences. The report speaks for itself.

Also save the merged markdown source (`full-report.md`) alongside the .docx — this serves as both a backup and a convenient format for future revision or re-generation.

## Phase 4: Human Review

After delivering the report, wait for the user's feedback. Common revision requests:
- "Go deeper on company X" → add detail to the company analysis section
- "The market sizing seems off" → revisit assumptions, try alternative approach
- "Add more on policy risks" → expand the PEST policy section and risk assessment
- "Too long / too short" → adjust scope while preserving key insights

For each revision, update the Word document and re-deliver.

## Lessons from Production Use

These principles were validated through actual report generation (rescue robotics L2 report, 36 pages / 40,600 chars):

1. **Reference materials are the single biggest quality lever.** With 3+ detailed reference documents (deep research reports, company analyses, investment memos), the agent consistently produces investment-grade output. Without them, web search alone yields a noticeably thinner report. Always encourage users to provide whatever materials they have.

2. **The chapter-by-chapter approach is essential for L2+.** Attempting to write 30,000+ characters in one pass leads to truncation or shallow coverage of later chapters. Breaking into 4-5 parts ensures each chapter gets full depth.

3. **Data cross-validation builds credibility.** When multiple sources give different market size numbers, showing the spread (e.g., "Source A says $5B, Source B says $8B; we use $6.5B as midpoint because...") is more credible than picking one number. The Top-Down / Bottom-Up convergence check is particularly valuable — if both methods agree within 30%, confidence is high.

4. **Tables carry disproportionate value.** Comparison tables, competitive matrices, SWOT grids, and market sizing breakdowns are what readers actually reference. Aim for 15+ tables in an L2 report. Each table should contain real numbers and sources, not vague descriptors.

5. **The Red Team section earns trust.** Including a self-challenge section ("what if we're wrong?") is the fastest way to signal analytical rigor. Investors appreciate seeing the bear case articulated by the author.

6. **Visual styling matters for credibility.** Pure black headings, minimal table styling (header-only color), and clean page breaks create a professional appearance that matches the content quality. Avoid over-decoration.

## Reference Files

Read these when you need detailed framework instructions:

- `references/frameworks.md` — All analysis models in detail: PEST, Porter's Five Forces, Lanchester's Laws, Moat Theory, market sizing formulas, lifecycle models, Gartner Hype Cycle, Crossing the Chasm, competitive scoring, growth flywheels, strategy recommendation matrices
- `references/traps-and-validation.md` — 12 cognitive traps (3 phases), cross-validation methodology, data traceability protocol, Red Team/Blue Team method
