# Cognitive Traps & Validation Methods Reference

## Table of Contents
1. Cognitive Traps Catalog (12 traps, 3 phases)
2. Cross-Validation Methodology
3. Data Traceability Protocol
4. Red Team / Blue Team Method
5. Output Leveling System

---

## 1. Cognitive Traps Catalog

### Phase A: Information Gathering

| Trap | How It Manifests | Countermeasure |
|------|-----------------|----------------|
| **Survivorship Bias** | Only studying successful companies; concluding "this sector is easy to win in" | Actively seek failure cases; research industry "mortality rate"; ask "what happened to the companies that didn't make it?" |
| **Availability Bias** | Over-weighting easily found information (large companies, recent events); ignoring hard-to-find data | Deliberately dig for less accessible info: unlisted companies, niche segments, older data |
| **Authority Bias** | Blindly trusting prestigious brokers/consultants without questioning their methodology or incentives | Remember: brokers are sellers (bullish bias), consultants serve clients (narrative bias). Always think independently |
| **Narrative Bias** | Being seduced by a compelling story ("the Chinese XX") while ignoring whether data supports it | Data first, story second. Never reverse the order |

### Phase B: Analysis & Reasoning

| Trap | How It Manifests | Countermeasure |
|------|-----------------|----------------|
| **Anchoring Effect** | First report's numbers become the reference point; all subsequent data is judged relative to it | Start with your OWN estimate before reading anyone else's. Read reports with opposing views first |
| **Confirmation Bias** | After forming a thesis, only seeking supporting evidence and dismissing contradictions | Force yourself to write "the bear case" with equal rigor. Find someone who disagrees and debate them |
| **Linear Extrapolation** | Projecting 30% growth for 5 years because the last 3 years showed 30% | Understand S-curves: at what penetration rate does growth decelerate? What's the true ceiling? |
| **Causation Fallacy** | Treating correlation as causation (e.g., "policy launched → industry grew" ≠ "policy caused growth") | Ask: "If this factor didn't exist, would the outcome be different?" Look for confounding variables |
| **Hindsight Bias** | Looking at past successes and concluding "it was obvious all along" | Return to the information available AT THE TIME of the decision. Uncertainty was real |

### Phase C: Conclusion Output

| Trap | How It Manifests | Countermeasure |
|------|-----------------|----------------|
| **Overconfidence** | The deeper you research, the more certain you feel — underestimating unknown unknowns | Label each key conclusion with a confidence level (High/Medium/Low). Stay humble about what you don't know |
| **Sunk Cost Fallacy** | After 2 weeks of research, reluctant to conclude "not worth pursuing" | "Not worth pursuing" IS a valuable conclusion. The research time is already spent regardless |
| **Groupthink** | When everyone in the industry is bullish, you go along without independent analysis | Always ask: "If everyone is wrong, what does that scenario look like?" Seek contrarian views |

### How to Use This Catalog

During research, after completing each major section (overview, analysis, company, conclusion), pause and scan this list. Ask:
- "Which of these traps am I most vulnerable to right now?"
- "What evidence would I need to see to change my mind?"

---

## 2. Cross-Validation Methodology

### Principle: No Critical Data Point Should Rest on a Single Source

**Level 1 — Same Data, Multiple Sources:**
Compare the same metric across government statistics, broker reports, and industry associations. If they agree, confidence is high. If they diverge, investigate why.

**Level 2 — Same Conclusion, Multiple Perspectives:**
Validate a judgment (e.g., "this market is growing fast") from different angles: producer perspective, customer perspective, investor perspective. If all agree, the signal is strong.

**Level 3 — Quantitative vs. Qualitative:**
Cross-check numerical models against expert qualitative judgment. If your model says the market is $5B but every expert says "it's a niche," something is off.

**Level 4 — Historical vs. Forecast:**
Before trusting a forecast, check how accurate past forecasts were for this industry. If 5-year forecasts from 2020 were wildly wrong by 2025, apply appropriate skepticism to current forecasts.

**Level 5 — Domestic vs. International:**
Use mature overseas markets as reference points for domestic development trajectory. But adjust for: regulatory differences, market structure, consumer behavior, competitive dynamics.

### Convergence Threshold

| Validation Result | Action |
|-------------------|--------|
| All sources agree (within 20%) | High confidence; proceed |
| Moderate divergence (20-50%) | Note the range; investigate causes; use range in report |
| Major divergence (>50%) | Stop and investigate. Do not proceed with a number you can't defend |

---

## 3. Data Traceability Protocol

Every critical data point in the report must be traceable. Apply these rules:

### Rule 1: Chase the Primary Source
Most broker report data is actually sourced from somewhere else. Trace back to the original:
```
Your report → Broker report → Consulting report → Government yearbook (PRIMARY)
```
Cite the primary source, not the intermediary.

### Rule 2: Timestamp Everything
Market size data ages fast. For every data point, record:
- The year the data describes
- The year it was published
- Your extrapolation method if you adjusted to current year

### Rule 3: Explicit Assumptions
Every forward-looking number rests on assumptions. Document them:
```
Market size 2028E = $10B
Assumptions:
- 2025 base: $5B (Source: Industry Association Report 2025)
- CAGR: 25% (Assumption: policy support continues; no major disruption)
- Penetration ceiling: 40% (Based on comparable market X in country Y)
```

### Rule 4: Data Confidence Rating
Tag each key data point:
- **A (Verified):** Primary source, cross-validated, recent
- **B (Reasonable):** Secondary source, plausible but not fully verified
- **C (Estimate):** Self-calculated, clearly stated assumptions
- **D (Uncertain):** Single source, outdated, or conflicting with other data

---

## 4. Red Team / Blue Team Method

Use this before finalizing conclusions. It takes 10 minutes and can save you from major errors.

### Blue Team (Bull Case)
Present your research conclusions as persuasively as possible:
- Here's why this market is attractive
- Here's why now is the right time
- Here's which companies will win and why
- Here's the expected return/outcome

### Red Team (Bear Case)
Systematically attack every element:

1. **Data Attack:** "Your market sizing relies on [assumption X]. What if that's wrong by 50%?"
2. **Logic Attack:** "Your causal chain has [weak link]. What if that connection doesn't hold?"
3. **Omission Attack:** "You haven't considered [risk Y]. What if that materializes?"
4. **Competition Attack:** "You've ignored [potential competitor Z] — a big tech company / cross-industry player who could enter."
5. **Timing Attack:** "Your timeline assumes [milestone] by [date]. What if it takes 2x longer?"

### Resolution
For each Red Team challenge, document:
- The challenge
- Your response (rebuttal or acknowledgment)
- If acknowledged: how it changes your confidence level or recommendation

Include the most important Red Team challenges in the final report — they strengthen credibility by showing you've stress-tested your conclusions.

---

## 5. Output Leveling System

Match research depth to decision importance:

### L1: Quick Memo (速览备忘录)
- **When:** Initial screening, "should I look further?"
- **Time:** Half a day
- **Depth:** Surface-level web research, key facts only
- **Output:** 2-3 pages, structured bullet points
- **Validation:** Basic fact-checking, no cross-validation required

### L2: Sector Scan (赛道扫描报告)
- **When:** Systematic sector overview, "is this sector worth committing resources to?"
- **Time:** 3-5 days
- **Depth:** Thorough web research, dual market sizing (Top-Down + Bottom-Up), full competition mapping
- **Output:** 15-40 pages with tables and structure (25-40 pages with sufficient reference materials)
- **Validation:** Cross-validate market size with at least two sources; basic Red Team check

### L3: Deep Dive (深度研究报告)
- **When:** Major decision, "should we invest / enter / pivot?"
- **Time:** 2-4 weeks (desk research portion; field research adds more)
- **Depth:** Exhaustive research, dual market sizing, complete competition analysis, company deep dives
- **Output:** 40+ pages, professional formatting, appendices
- **Validation:** Full cross-validation, Red Team / Blue Team, explicit confidence ratings on all key conclusions

### Level Escalation Logic

```
L1 (half day) → Verdict: "Worth continuing" → L2 (one week) → Verdict: "Worth committing" → L3 (one month)
                ↓                                               ↓
          "Watch list"                                    "Pass, archive"
    (add to signal monitoring)
```

Never spend L3 effort on something that hasn't passed L1 and L2 screening.
