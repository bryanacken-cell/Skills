# Forecast Hygiene Checklist

## Complete Validation Criteria Reference

This document provides comprehensive validation rules for forecast hygiene. Use this as your reference when checking deals for compliance.

---

## 1. Close Date Validation

### Approved Q4 2024 / Q1 2025 Close Dates

| Date | Description | Usage Guidance |
|------|-------------|----------------|
| **11/21/2025** | Last full week before Thanksgiving | ✅ **PREFERRED** - Best date for Q4 closes |
| **12/19/2025** | Last full week before holidays | ✅ Good fallback for deals that need more time |
| **12/31/2025** | End of year | ⚠️ **WORST CASE** - Expect delays due to holidays |
| **1/23/2025** | Q1 with buffer | ❌ **AVOID JANUARY** - Only if absolutely necessary |

### Validation Rules

**✅ PASS**:
- Close date matches one of the approved dates exactly
- Close date is 11/21/2025 (preferred)
- Close date is 12/19/2025 or 12/31/2025 with justification
- Close date is 1/23/2025 with strong justification for why not Q4

**⚠️ WARNING**:
- Close date is 12/31/2025 (holiday risk - confirm customer availability)
- Close date is in January (discouraged - needs explanation)
- Close date is <2 weeks away and MEDDICC score <8
- Close date doesn't align with stated decision process timeline

**❌ FAIL**:
- Close date is a random date not matching approved dates (e.g., 11/15, 12/5, 1/30)
- Close date is in January without clear business justification
- Close date has been pushed 3+ times in last 30 days
- Close date is past due (deal should have closed already)

### How to Fix

1. **Review Recent Activities**: Has the timeline changed based on last 6 days?
2. **Check Decision Process**: What's the actual timeline to close?
3. **Recommend Nearest Approved Date**: Move to 11/21, 12/19, 12/31, or 1/23
4. **Document Rationale**: If keeping non-standard date, note why in risks

**Example Flag**:
```
❌ Close Date Issue: Currently set to 12/15/2025
Recommendation: Move to 12/19/2025 (approved date, 4 day difference)
Rationale: Customer decision process shows 12/18 final approval, 12/19 close is appropriate
```

---

## 2. Stage Validation

### Stage Definitions & Criteria

| Stage | Name | Entry Criteria | Exit Criteria | Typical MEDDICC Score |
|-------|------|----------------|---------------|----------------------|
| **S1** | Discovery | Initial meeting scheduled | Pain identified, BANT qualified | 2-4 / 10 |
| **S2** | Technical Validation | Pain confirmed, technical fit assessed | POV complete, technical champion identified | 4-6 / 10 |
| **S3** | Business Case | Solution validated | Business case approved, EB engaged | 6-8 / 10 |
| **S4** | Negotiation | Proposal delivered | Terms agreed, legal/procurement in progress | 7-9 / 10 |
| **S5** | Verbal Commit | Verbal approval received | Contract signed | 9-10 / 10 |

### Stage ↔ Forecast Category Alignment

| Stage | Low Forecast | Verbal Forecast | High Forecast |
|-------|-------------|-----------------|---------------|
| **S1** | ❌ NEVER | ❌ Rarely (only if extraordinary circumstances) | ✅ Appropriate |
| **S2** | ❌ NEVER | ⚠️ Unlikely (needs strong champion + EB access) | ✅ Appropriate |
| **S3** | ⚠️ Rare (only if verbal commit exists) | ✅ Appropriate | ✅ Appropriate |
| **S4** | ✅ Possible (if verbal + contract in flight) | ✅ Most common | ✅ Possible (if stalled) |
| **S5** | ✅ Expected | ✅ Acceptable | ❌ Shouldn't be High at S5 |

### Validation Rules

**❌ FAIL - Critical Misalignment**:
- S1 or S2 deal in Low forecast
- S5 deal in High forecast (if you're at S5, you should be at least Verbal)
- Deal stage regressed (e.g., was S4, now S3) without explanation

**⚠️ WARNING - Needs Justification**:
- S1 deal in Verbal forecast (too early usually)
- S2 deal in Verbal without strong champion and EB access
- S5 deal not in Low forecast (why isn't it closing?)
- Stage hasn't changed in 30+ days despite activity

**✅ PASS**:
- Stage aligns with forecast category per matrix above
- Stage progression is logical (S1 → S2 → S3 → S4 → S5)
- Stage matches MEDDICC score and recent activities

### How to Fix

1. **Reassess Stage**: Based on last 6 days activity, is this the right stage?
2. **Check Exit Criteria**: Have they met the criteria to be in this stage?
3. **Align Forecast**: If stage is right, maybe forecast category is wrong
4. **Document**: If there's an unusual stage/forecast combo, explain why in notes

**Example Flag**:
```
❌ Stage/Forecast Misalignment: S2 (Technical Validation) but in Verbal forecast
Recommendation: Move to High forecast OR advance stage to S3 if business case approved
Rationale: S2 deals are too early for Verbal unless extraordinary circumstances exist
```

---

## 3. Forecast Category (Low / Verbal / High)

### Detailed Requirements by Category

#### Low Forecast (Commit - "Worst Case")

**Confidence**: ~100% (close no matter what)

**Required**:
- ✅ MEDDICC score: 9-10 / 10
- ✅ All MEDDICC fields strong (especially EB, Champion, Decision Process)
- ✅ Signed MSA or verbal approval from EB
- ✅ Legal/procurement cleared OR minimal steps remaining (<1 week)
- ✅ Close date typically <2 weeks (or clear timeline if further out)
- ✅ 3 Whys all strong (🟢 🟢 🟢)
- ✅ No significant blockers or risks
- ✅ Stage S4 or S5

**Validation Rules**:
- ❌ MEDDICC <8 in Low → Move to Verbal
- ❌ No EB access in Low → Must have EB engaged
- ❌ Close date >4 weeks in Low → Needs strong justification
- ❌ "Why Now?" weak in Low → Risk of slip

**Typical Deal Profile for Low**:
- S5: Verbal commit, legal review in progress, closing 11/21
- S4: EB approved, negotiating final terms, Champion strong, security passed
- S3 (rare): Early verbal commit with long implementation timeline

---

#### Verbal Forecast (Gut Call - "Highly Likely")

**Confidence**: 70-85%

**Required**:
- ✅ MEDDICC score: 7-8 / 10
- ✅ Access to Economic Buyer (met at least once)
- ✅ Clear next steps mapped (Mutual Action Plan or equivalent)
- ✅ 3 Whys articulated well (at least 2 strong: 🟢 🟢 🟡)
- ✅ Minimal blockers (or clear path to resolve)
- ✅ Champion actively selling internally
- ✅ Stage S3 or S4 (occasionally S2 if strong)

**Validation Rules**:
- ⚠️ No EB access in Verbal → Move to High or get EB meeting
- ⚠️ Weak "Why Now?" → Risk of timeline slip
- ⚠️ No Champion in Verbal → Multi-thread and find one
- ✅ MEDDICC 7-8 aligns well with Verbal

**Typical Deal Profile for Verbal**:
- S4: Proposal delivered, EB reviewing, security in progress, Champion strong
- S3: Business case approved, EB engaged, decision process mapped
- S2 (rare): Strong Champion + EB access + clear timeline

---

#### High Forecast (Best Case - "Everything Goes Right")

**Confidence**: 40-60%

**Required**:
- ✅ MEDDICC score: 5-6 / 10 (minimum)
- ✅ Multiple stakeholders engaged
- ✅ Pain identified and quantified
- ✅ Competition known (or reasonable assumption)
- ✅ Active engagement (meetings happening)
- ✅ Stage S1, S2, or S3
- ⚠️ May not have EB access yet

**Validation Rules**:
- ❌ MEDDICC <5 in High → Consider disqualifying or push to next quarter
- ⚠️ No activity in 2+ weeks in High → Deal is stalling
- ⚠️ Close date <3 weeks in High → Unrealistic timeline
- ⚠️ S5 in High → Stage and forecast misaligned

**Typical Deal Profile for High**:
- S2: Technical validation in progress, Champion identified, Pain clear
- S3: Business case being built, EB not yet engaged, timeline TBD
- S1 (if strong): Executive interest, fast-track process, Champion mobilizing

---

### Forecast Category Validation Checklist

For each deal, validate:

```
Deal: [Account Name]
Current Forecast: [Low / Verbal / High]

Check Low Requirements:
[ ] MEDDICC 9-10/10?
[ ] EB engaged and approving?
[ ] Legal/procurement clear or <1 week?
[ ] Close date <2 weeks (or justified)?
[ ] All 3 Whys strong?
[ ] Stage S4+?

Check Verbal Requirements:
[ ] MEDDICC 7-8/10?
[ ] EB met at least once?
[ ] Clear next steps (MAP)?
[ ] 2+ of 3 Whys strong?
[ ] Champion selling internally?
[ ] Stage S3+?

Check High Requirements:
[ ] MEDDICC 5-6/10 minimum?
[ ] Multiple stakeholders engaged?
[ ] Pain quantified?
[ ] Active engagement?
[ ] Stage S1-S3?

Result: [✅ Correct Category / ⚠️ Consider Moving to X / ❌ Move to X]
```

---

## 4. MEDDICC Field-by-Field Validation

### M - Metrics

**What to Look For**:
- Specific, quantifiable outcomes
- Numbers attached (%, $, time saved, etc.)
- Clear "before and after" state

**✅ PASS**:
- "Reduce billing errors from 5% to <1%, saving $2M annually"
- "Save 12 months of engineering time (4 engineers × 12 months = $800K)"
- "Increase revenue per customer by 15% through usage-based pricing"

**⚠️ WARNING**:
- "Improve efficiency" (how much?)
- "Save time" (how much time?)
- Vague ROI without numbers

**❌ FAIL**:
- Blank or "TBD"
- "See if this works" (no metric identified)

**How to Extract from Data**:
- Discovery calls: "What are you trying to achieve?"
- Business case discussions: ROI models, business value calculations
- Emails: References to KPIs, success metrics, goals

---

### E - Economic Buyer

**What to Look For**:
- Name, title, and level
- Budget authority confirmed
- Direct meeting(s) occurred

**✅ PASS**:
- "James Wilson, CFO - met 11/8, pricing discussion scheduled 11/13"
- "Sarah Martinez, VP Finance (budget owner) - approved business case 11/10"

**⚠️ WARNING**:
- "We think it's the CFO but haven't met them yet"
- "Champion says their VP can approve" (confirm this)

**❌ FAIL**:
- Blank or "TBD"
- Only working with manager or director level (usually not EB for enterprise)
- "Champion will introduce us" (haven't met yet)

**How to Extract from Data**:
- Org chart discussions
- Meeting attendees (VP, C-level in meetings = good signal)
- Champion intel: "Who signs the contract?"
- Email threads with budget approval or exec involvement

---

### D - Decision Criteria

**What to Look For**:
- Specific factors they're evaluating on
- Weighting or prioritization (if available)
- How they're scoring vendors

**✅ PASS**:
- "Evaluating on: 1) Technical scalability (40%), 2) Price (30%), 3) Support (20%), 4) Security (10%)"
- "Must-haves: SOC2, 99.9% SLA, API-first, usage-based billing"
- "They're scoring us vs. Stripe vs. Build on technical capabilities, cost, and time-to-market"

**⚠️ WARNING**:
- "Price and features" (too vague)
- We're guessing their criteria, not confirmed

**❌ FAIL**:
- Blank or "TBD"
- "They'll figure it out later"

**How to Extract from Data**:
- RFP or RFI documents
- Discovery questions: "How will you evaluate solutions?"
- Champion intel: "What matters most to the team?"
- Evaluation scorecards or frameworks shared

---

### D - Decision Process

**What to Look For**:
- Timeline with specific dates
- Steps from today to signature
- Approvers at each stage

**✅ PASS**:
- "11/13: Pricing approval (CFO), 11/18: Security review kickoff (InfoSec), 12/5: Legal review, 12/19: Signature"
- "3 steps remaining: 1) Technical validation (VP Eng, 2 weeks), 2) Budget approval (CFO, 1 week), 3) Legal (1 week)"

**⚠️ WARNING**:
- "We'll review internally and get back to you" (no timeline)
- Timeline is fuzzy: "Sometime in December"

**❌ FAIL**:
- Blank or "TBD"
- "They'll let us know when ready"
- No visibility into internal process

**How to Extract from Data**:
- Mutual Action Plans discussed
- Champion coaching: "Here's what needs to happen..."
- Meeting notes where timeline is discussed
- Email confirmations of next steps with dates

---

### I - Identify Pain

**What to Look For**:
- Specific problem they're solving
- Implication of the pain (revenue, cost, risk)
- Quantified impact

**✅ PASS**:
- "Manual billing process causing 5% error rate, resulting in $2M annual revenue leakage and 200 hours/month ops overhead"
- "Current system can't scale beyond 1M events/day, blocking their launch of new usage-based products"
- "Engineering team spending 60% of time on billing infrastructure vs. core product"

**⚠️ WARNING**:
- "Current billing is painful" (how painful?)
- "They want to improve" (improve what, by how much?)

**❌ FAIL**:
- Blank (no pipeline without pain!)
- "Exploring solutions" (no identified pain)

**How to Extract from Data**:
- Discovery calls: "What's broken today?"
- Business case discussions: Pain quantification
- Champion intel: "Here's why we need this..."
- Email: References to problems, frustrations, blockers

**CRITICAL**: Pain must be present for deal to be in pipeline. No pain = disqualify.

---

### C - Champion

**What to Look For**:
- Name, title, and influence level
- Willingness to introduce to EB
- Actively selling internally
- Personal incentive to get deal done

**✅ PASS**:
- "Lisa Rodriguez, Head of Product - introduced us to CFO, sharing internal updates, personally owns success metric"
- "Mike Chen, Director Engineering - advocating internally, shared competitive intel, will present to exec team"

**⚠️ WARNING**:
- "They like us but haven't introduced to EB yet"
- Contact who's friendly but junior (may not have influence)

**❌ FAIL**:
- Blank or "TBD"
- "We have a contact" (not a champion)
- Contact won't share intel or introduce to stakeholders

**Champion Test Questions**:
1. Will they introduce you to EB? (If no, not a champion)
2. Will they share internal obstacles? (If no, not plugged in)
3. Will they present your solution to the team? (If no, not advocating)
4. Why does this matter to them personally? (If no answer, no skin in game)

**How to Extract from Data**:
- Relationship strength in meeting notes
- Introductions made (CC'd on emails to execs)
- Internal advocacy ("I'm presenting you to my VP next week")
- Proactive intel sharing

---

### C - Competition

**What to Look For**:
- Who else are they evaluating?
- Our differentiation vs. each competitor
- Their stated preference (if known)

**✅ PASS**:
- "Evaluating Metronome, Stripe Billing, and Build in-house. Stripe is front-runner on price but we're winning on technical capabilities and usage flexibility per Champion"
- "Mentioned Zuora early on but eliminated due to modern architecture requirements. Now down to us and Orb."

**⚠️ WARNING**:
- "Not sure who else they're looking at"
- "We're the only one" (rarely true, be skeptical)

**❌ FAIL**:
- Blank (unlikely there's no competition)
- No differentiation articulated

**How to Extract from Data**:
- Direct questions in discovery: "What else are you evaluating?"
- Champion intel: "You're up against X and Y"
- RFP lists multiple vendors
- Meeting notes where competitors are mentioned

---

### MEDDICC Scoring

If asked to score MEDDICC, use this rubric:

**Each letter**:
- **2 points**: Strong, complete, verified
- **1 point**: Partial, in progress, or assumed
- **0 points**: Missing or weak

**Total Score** (out of 14 or 10):
- **13-14 / 14** or **9-10 / 10**: Low forecast (Commit)
- **10-12 / 14** or **7-8 / 10**: Verbal forecast
- **7-9 / 14** or **5-6 / 10**: High forecast
- **<7 / 14** or **<5 / 10**: Disqualify or next quarter

---

## 5. The 3 Whys Validation

### Why Do Anything? (Status Quo Challenge)

**What to Assess**:
- What's the pain and its business implication?
- What happens if they don't change?
- Is the cost of inaction clear?

**🟢 STRONG**:
- Pain is quantified: "$2M revenue leakage annually"
- Implication is severe: "Can't launch new products, losing to competitors"
- Urgency is present: "Bleeding money every month"

**🟡 PARTIAL**:
- Pain exists but not quantified: "Billing is manual and error-prone"
- Implication is understood but not urgent: "Would like to improve"

**🔴 WEAK/MISSING**:
- No clear pain: "Exploring options"
- No implication: Pain exists but no business impact articulated

**Validation**:
- ❌ If Red: Deal shouldn't be in forecast (especially not Low/Verbal)
- ⚠️ If Yellow: Needs strengthening before moving to Low
- ✅ If Green: Good foundation for deal

---

### Why Do It Now? (Compelling Event)

**What to Assess**:
- What's the deadline or compelling event?
- What's the cost of delay?
- Why can't this wait until next quarter?

**🟢 STRONG**:
- Clear deadline: "Must launch new pricing model in Q1, needs to be live by 1/15"
- Cost of delay quantified: "Every month delayed = $10M ARR opportunity lost"
- External pressure: "Board mandate to reduce costs by 20% in 2025"

**🟡 PARTIAL**:
- Soft deadline: "Would like to get this done by end of year"
- General urgency: "Want to move fast"

**🔴 WEAK/MISSING**:
- No timeline: "We'll do this when ready"
- No cost of delay: "Not urgent"

**Validation**:
- ❌ If Red in Low forecast: Very high risk of slip
- ⚠️ If Yellow in Verbal: Monitor closely, timeline may shift
- ✅ If Green: Strong signal for on-time close

---

### Why Do It With Us (Metronome)? (Differentiation)

**What to Assess**:
- What's our unique capability vs. alternatives?
- Have we inserted ourselves into decision criteria?
- Is differentiation proven (via POV, technical validation)?

**🟢 STRONG**:
- Clear differentiation: "Metronome is only solution that handles 10M+ events/day with real-time metering"
- Inserted into criteria: "Technical scalability is #1 criterion, and we've proven it in POV"
- Proof event complete: "Technical deep dive confirmed we meet all requirements, Stripe can't scale"

**🟡 PARTIAL**:
- Some differentiation: "We're more modern than Zuora"
- Not yet proven: "They like our API but haven't validated"

**🔴 WEAK/MISSING**:
- No differentiation: "We're similar to competitors"
- Competing on price: "We're cheaper" (not unique, easy to undercut)

**Validation**:
- ❌ If Red: High risk of losing to competitor or build in-house
- ⚠️ If Yellow: Needs proof event or clearer differentiation
- ✅ If Green: Well-positioned to win

---

### 3 Whys Validation Matrix

| Why Anything? | Why Now? | Why Us? | Overall Assessment |
|--------------|----------|---------|-------------------|
| 🟢 | 🟢 | 🟢 | ✅ Strong - Suitable for Low |
| 🟢 | 🟢 | 🟡 | ✅ Good - Suitable for Verbal |
| 🟢 | 🟡 | 🟢 | ⚠️ Timeline Risk - Verbal but watch for slips |
| 🟢 | 🟡 | 🟡 | ⚠️ Moderate - High forecast or strengthen |
| 🟢 | 🔴 | 🟡 | ❌ High Risk - Push close date or strengthen Why Now |
| 🟡 | 🟡 | 🟡 | ❌ Weak - High forecast at best |
| 🔴 | Any | Any | ❌ Disqualify - No pain = no deal |

---

## 6. Weekly Notes Validation

### Freshness Criteria

**✅ FRESH** (compliant):
- Updated within last 7 days
- Includes activities from last 6 business days
- Next steps are dated in coming week (not past dates)
- Risks reflect current state (not stale)

**⚠️ STALE** (needs update):
- Updated 8-14 days ago
- Activities mentioned are >1 week old
- Next steps reference dates that already passed
- No mention of recent meetings/emails

**❌ CRITICAL** (must update immediately):
- Updated >14 days ago
- No note exists at all
- Next steps are all past dates (nothing forward-looking)
- Risk section is blank on a deal in Low/Verbal

### Format Compliance

**Required Elements**:
1. ✅ Initials and Date: `(BA) 11/11/2024`
2. ✅ "What's occurred in the last week:" section
3. ✅ "Next steps for the coming week:" section
4. ✅ "Major Activities Remaining:" section
5. ✅ "Risks Remaining:" section

**Content Requirements**:
- ✅ Names include titles in parentheses: "Sarah Chen (VP Engineering)"
- ✅ Activities have dates: "11/8: Met with..."
- ✅ Next steps have dates and owners: "11/13: Pricing call - BA leading"
- ✅ Specifics, not vague: "Sent $250K proposal" not "Sent proposal"

**Validation**:
- ❌ Missing any required section
- ❌ Names without titles
- ❌ Activities without dates
- ❌ Next steps without owners
- ⚠️ Vague or generic language

---

## 7. Contact Data & Multi-Threading

### Contact Completeness

**For Each Key Contact**:
- ✅ Full name
- ✅ Title
- ✅ Email
- ✅ Role in deal (Economic Buyer, Champion, Technical Buyer, Influencer, etc.)
- ✅ Relationship strength (Strong, Moderate, Weak)

**Validation**:
- ❌ Contact without title
- ❌ Key role not filled (e.g., no EB identified)
- ⚠️ Contact hasn't been touched in 30+ days

### Multi-Threading Assessment

**✅ STRONG MULTI-THREADING**:
- 4+ contacts across multiple departments
- EB, Champion, and Technical Buyer all engaged
- Recent touchpoints with 3+ people in last 6 days

**⚠️ MODERATE MULTI-THREADING**:
- 2-3 contacts
- Champion strong but EB access limited
- Touchpoints concentrated on 1-2 people

**❌ SINGLE-THREADED** (high risk):
- Only 1 contact
- All communication through one person
- No access to decision-makers

**Validation**:
- 🔴 Single-threaded deal in Low forecast → Critical risk
- ⚠️ Single-threaded deal in Verbal → Need to multi-thread
- ⚠️ Deal in any forecast with no EB → Must get EB access

---

## 8. Opportunity Dollar Value

### Value Requirements

**Minimum Standards**:
- ✅ All deals must have a dollar value (not $0 or blank)
- ✅ Enterprise deals should be $100K+ (most of the time)
- ✅ Value should be realistic based on customer size and use case

**Validation Rules**:

**❌ FAIL**:
- $0 or blank amount
- Enterprise account with $10K value (likely wrong)
- Deal value hasn't been updated in 60+ days despite deal progression

**⚠️ WARNING**:
- Value is "TBD" or placeholder ($1)
- Enterprise deal <$100K (confirm this is accurate)
- Value changed by >50% in last week (understand why)

**✅ PASS**:
- Specific value present
- Value is reasonable for account size
- Value matches proposal sent or business case discussed

### How to Estimate if TBD

If value is TBD, estimate based on:
1. **Similar Deals**: What do similar companies pay?
2. **Usage Projections**: How much usage will they have?
3. **Customer Size**: ARR, employees, scale
4. **Seat/User Count**: If seat-based pricing applies

**Better to have a ballpark than $0**.

---

## 9. Pipeline Minimum Requirements

### For a Deal to Be in Forecast (ANY Category)

**MUST HAVE**:
- ✅ The 3 Whys filled in (at least preliminary information)
- ✅ Pain identified (no pain = no pipeline)
- ✅ At least 2 of: Metrics, Champion, Decision Criteria filled in
- ✅ Contact with name and title
- ✅ Dollar value

**Validation**:
- ❌ Missing Pain → Disqualify immediately
- ❌ Missing 2+ of Metrics/Champion/Decision Criteria → Not ready for forecast
- ❌ No 3 Whys → Not ready for forecast

**If Deal Doesn't Meet Minimums**:
- Remove from current quarter forecast
- Push to next quarter or "Unqualified" stage
- Work with AE to fill gaps before re-forecasting

---

## 10. Risk Flags and Signals

### 🔴 HIGH RISK - Address Immediately

**Deal Killers**:
- Champion stopped responding (no contact in 7+ days)
- Economic buyer won't meet (multiple attempts, no traction)
- Timeline keeps slipping with no new date
- New stakeholders appearing late in process (dilutes progress)
- "We need to get budget approved" but no process defined
- Competitor mentioned as "leading candidate"
- No compelling event ("Why Now?" is weak)

**Validation Action**:
- If deal is in Low: Move to Verbal or High immediately
- If deal is in Verbal: Move to High or remove from quarter
- Flag for manager review and assistance

---

### 🟡 MODERATE RISK - Monitor Closely

**Warning Signs**:
- Single-threaded (only one contact)
- Haven't met economic buyer yet (but deal is in Verbal)
- Decision process unclear or fuzzy timeline
- Timeline is "TBD" or "flexible"
- Champion has low organizational power (junior, no budget)
- Solution doesn't meet a key decision criterion
- No activity in 3-5 days (not critical yet, but trending poorly)

**Validation Action**:
- Document risk in notes
- Create plan to mitigate (e.g., multi-thread, get EB meeting)
- Monitor weekly - if risk persists, escalate

---

### 🟢 LOW RISK - On Track

**Green Lights**:
- Multi-threaded with Champion + EB engaged
- Clear decision process with Mutual Action Plan
- Strong "Why Now?" with specific date/event
- MEDDICC score 7+
- Champion actively selling internally for you
- Progressing on schedule per MAP
- Recent positive activity (last 6 days)

**Validation Action**:
- Continue standard monitoring
- Keep notes fresh
- Maintain momentum

---

## 11. Hygiene Summary Template

When running full hygiene check, use this output format:

```
=== FORECAST HYGIENE REPORT ===
Generated: [Date]
Lookback Period: [X business days]
Deals Analyzed: [Count]

OVERALL STATUS:
✅ Compliant: [X deals]
⚠️ Issues Found: [X deals]
🔴 Critical Issues: [X deals]

CRITICAL ISSUES (Fix Before Forecast Call):
1. [Account Name] - [Issue description]
2. [Account Name] - [Issue description]

WARNINGS (Should Address This Week):
1. [Account Name] - [Issue description]
2. [Account Name] - [Issue description]

NOTES STATUS:
✅ Fresh (<7 days): [X deals]
⚠️ Stale (7-14 days): [X deals]
❌ Critical (>14 days or missing): [X deals]

MEDDICC GAPS:
- [X deals] missing Pain (CRITICAL - disqualify)
- [X deals] missing Economic Buyer
- [X deals] missing Champion
- [X deals] incomplete (< 2 of M/C/DC)

FORECAST CATEGORY REVIEW:
Low: $[X] across [Y] deals - [All compliant / X issues]
Verbal: $[X] across [Y] deals - [All compliant / X issues]
High: $[X] across [Y] deals - [All compliant / X issues]

ACTION REQUIRED:
[ ] Update [X] deal notes
[ ] Fix [Y] close dates
[ ] Fill [Z] MEDDICC gaps
[ ] Address [A] critical risks
```

---

## Remember

This checklist is comprehensive - don't overwhelm the AE with every minor detail. Prioritize:

1. **Critical Issues** (🔴) - Must fix before forecast call
2. **Warnings** (⚠️) - Should address within week
3. **Suggestions** (💡) - Nice to have, optimize over time

Your goal is to help them be compliant and accurate, not to be a bureaucratic checklist enforcer.
