# Weekly Forecast Ops Skill

## Overview

This skill is your **weekly forecast hygiene assistant** for maintaining operational rigor and forecast accuracy. Designed for Account Executives in hypergrowth SaaS sales organizations, it analyzes the trailing 6 business days of activities across all your systems (Gmail, Calendar, Gong, Granola, Salesforce) and generates Tuesday-ready forecast updates that meet strict compliance requirements.

## What This Skill Does

This skill transforms Claude into your personal forecast operations assistant, capable of:

1. **Hygiene Validation**: Checks every deal against strict requirements (MEDDICC, close dates, notes freshness, 3 Whys)
2. **Draft Generation**: Creates properly formatted weekly notes ready to copy/paste into Salesforce/Gong
3. **Forecast Analysis**: Validates Low/Verbal/High categorization and flags misalignments
4. **Risk Identification**: Surfaces blockers, stalls, and timeline concerns
5. **Pre-Call Prep**: Summarizes what you need for your weekly forecast call with management

## Skill Contents

```
weekly-forecast-ops/
├── SKILL.md                          # Main skill file (comprehensive methodology)
├── README.md                         # This file
└── references/
    ├── hygiene-checklist.md         # Detailed validation criteria
    └── update-templates.md          # Examples and best practices
```

## How to Use This Skill

### Installation

1. Copy the entire `weekly-forecast-ops` directory to your Claude Code skills folder
2. Restart Claude Code or reload the skills
3. The skill will be automatically discovered and loaded

### When to Use

**Primary Use Case**: Every Tuesday morning to prepare for your weekly forecast call

**Other Use Cases**:
- Before big deal reviews (deep dive on high-value opportunities)
- Quarter close (extra rigor in final 2 weeks)
- Monthly pipeline reviews
- Anytime you need to quickly get deals compliant

### Basic Usage

Invoke the skill and provide the data you want analyzed:

**Standard Tuesday Prep**:
```
Using the weekly-forecast-ops skill, prepare my Tuesday forecast update.

I have 8 active deals. Here's my data from the last 6 business days:
- [Gmail export or summary]
- [Calendar meetings summary]
- [Gong call links or transcripts]
- [Granola notes]
- [Current Salesforce opportunity export]
```

**Single Deal Deep Dive**:
```
Using the weekly-forecast-ops skill, run hygiene check and draft note for [Account Name].

Here's the data:
- [Deal-specific information]
```

**Extended Lookback**:
```
Using the weekly-forecast-ops skill, look back 2 weeks (10 business days) instead of the standard 6 days for [Account Name].

Here's the data:
- [Extended data set]
```

**Hygiene-Only Check**:
```
Using the weekly-forecast-ops skill, just run hygiene validation on all my deals. Don't write notes yet.

Here's my current Salesforce export:
- [SFDC data]
```

**Forecast Call Prep**:
```
Using the weekly-forecast-ops skill, prep me for today's forecast call.

Here are my deals and current status:
- [Deal list with current state]
```

---

## What Data to Provide

### Minimum Required:
- **Current Salesforce data**: Opportunity name, stage, amount, close date, forecast category, existing notes, MEDDICC fields
- **Activity data from last 6 days**: Emails, meetings, calls

### Ideal (for best results):
- **Gmail**: Exported emails or summary of key communications
- **Calendar**: Meeting list with attendees and outcomes
- **Gong**: Call recordings links or transcript excerpts
- **Granola**: Meeting notes
- **Previous forecast notes**: Last week's update for context

### Data Format Options:

**Option 1: Export/Summary** (Easiest)
- Export from Gmail: "Show emails from last 6 days related to [accounts]"
- Calendar summary: List meetings with titles, attendees, dates
- Gong links: Provide URLs or key excerpts
- SFDC: CSV export or screenshot of opportunity fields

**Option 2: Manual Summary** (Fast)
```
Account: Acme Corp
Current Stage: S3
Current Forecast: Verbal
Close Date: 12/19/2025

Activities last 6 days:
- 11/6: Met with CFO, approved budget
- 11/8: Security review started
- 11/10: Sent pricing proposal

Current MEDDICC:
- Metrics: $2M cost savings
- EB: John Smith (CFO) - met 11/6
- [etc.]
```

**Option 3: Full Access** (Most Comprehensive)
- Provide Claude access to read your Gmail, Calendar, etc. directly
- This gives the most complete picture

---

## Example Workflow

### Scenario: Tuesday Morning Forecast Prep

**You** (Monday night or Tuesday morning):
```
Using the weekly-forecast-ops skill, help me prep for my Tuesday forecast call.

I have 8 active deals for Q4. Here's my last 6 business days:

GMAIL SUMMARY:
- Acme Corp: Exchanged 5 emails with Sarah (VP Finance) about pricing. She confirmed $250K is approved.
- Beta Inc: No emails (concerning - deal may be stalling)
- [etc. for each deal]

CALENDAR:
- 11/6: Discovery call with Acme Corp (Sarah Martinez, VP Finance + Tom Chen, Dir Eng)
- 11/8: Demo for Beta Inc (cancelled by prospect last minute)
- [etc.]

GONG:
- Acme Corp 11/6 call: CFO joined unexpectedly, gave verbal approval
- [transcripts or links]

CURRENT SFDC STATE:
- Acme Corp: S3, $250K, Close 12/19, Forecast: Verbal
- Beta Inc: S2, $150K, Close 11/21, Forecast: Verbal
- [etc. for all 8 deals]
```

**Claude (using this skill)**:
```
I've analyzed all 8 deals. Here's your Tuesday forecast prep:

=== OVERALL STATUS ===
✅ 5 deals compliant
⚠️ 2 deals with issues
🔴 1 critical issue

=== CRITICAL ISSUE ===
Beta Inc: No activity in 6 days + cancelled meeting = stalling. Recommend moving from Verbal to High until re-engaged.

=== YOUR FORECAST ===
Low: $0 (no deals meet Low criteria yet)
Verbal: $850K (4 deals: Acme, Charlie Co, Delta Systems, Echo Labs)
High: $450K (4 deals: Beta Inc, Foxtrot, Golf Partners, Hotel Tech)

=== DRAFT NOTES FOR EACH DEAL ===

**ACME CORP** - $250K
Hygiene Status: ✅ Compliant

DRAFT NOTE (ready to copy/paste):
```
(BA) 11/11/2024

What's occurred in the last week:
- 11/6: Discovery call with Sarah Martinez (VP Finance) and Tom Chen (Director Engineering). Unexpected join by James Wilson (CFO) who gave verbal approval on $250K budget.
- 11/8: Sent formal pricing proposal to James Wilson (CFO)
- 11/10: Email from Sarah Martinez (VP Finance, Champion) confirming internal alignment and target close 12/19

Next steps for the coming week:
- 11/13: Pricing finalization with James Wilson (CFO) - BA leading
- 11/15: Security review kickoff with Mike Patterson (Director InfoSec)
- 11/16: MAP review with Sarah Martinez (Champion)

Major Activities Remaining:
- Finalize pricing (in progress, expected 11/13)
- Security review (2 weeks, target 11/29)
- Legal/MSA (1 week, target 12/6)
- Signature (12/19)

Risks Remaining:
Security review timing is primary risk (2 week target). Sarah Martinez (Champion) escalating to James Wilson (CFO) to prioritize. On track for 12/19 close.
```

Forecast: ✅ Verbal is correct (MEDDICC 7/10, EB engaged, timeline clear)

---

[... continues for all 8 deals ...]

=== PREP FOR FORECAST CALL ===

Questions you'll likely be asked:
1. "What's happening with Beta Inc? It's been Verbal for 3 weeks."
   - Answer: Deal is stalling. No contact in 6 days, cancelled meeting. Moving to High and working on re-engagement plan.

2. "Can any of your Verbal deals move to Low this week?"
   - Answer: Acme Corp could move to Low after 11/13 pricing approval. Others need 1-2 more weeks.

3. "What's your confidence in hitting $850K Verbal?"
   - Answer: 75% confidence. Acme, Charlie, and Delta are solid. Echo Labs has some timeline risk.
```

**You**: Copy/paste the draft notes into Salesforce, review the analysis, and head into your forecast call prepared.

---

## Common Use Cases

### 1. Standard Weekly Prep (Every Tuesday)

**Frequency**: Weekly
**Time Investment**: 5-10 minutes (vs. 60-90 minutes manually)
**What It Does**: Full hygiene check + draft notes for all active deals

---

### 2. Deal Deep Dive (Before Important Meeting)

**Frequency**: As needed
**Example**:
```
Using the weekly-forecast-ops skill, deep dive on Acme Corp deal.

I have an exec review tomorrow and need to be prepared on:
- Full MEDDICC status
- Timeline to close
- Risks and mitigation plan

Here's everything: [all data]
```

**What It Does**: Comprehensive analysis of one deal with risk assessment

---

### 3. Quarter Close Rigor (Final 2 Weeks of Quarter)

**Frequency**: Daily in final 2 weeks
**What It Does**: Extra scrutiny on close dates, forecast categories, and risk flags

---

### 4. Pipeline Health Check (Monthly)

**Frequency**: Monthly
**What It Does**: Review all pipeline deals for compliance, stale notes, and disqualification candidates

---

### 5. New Deal Validation (When Adding to Forecast)

**Frequency**: When promoting deal to forecast
**What It Does**: Validates deal meets minimum requirements (MEDDICC, 3 Whys, pain, etc.) before forecasting

---

## Key Concepts

### Close Dates

Approved dates:
- **11/21/2025** (preferred)
- **12/19/2025** (good fallback)
- **12/31/2025** (worst case)
- **1/23/2025** (avoid January if possible)

### Forecast Categories

- **Low (Commit)**: ~100% confidence, MEDDICC 9-10/10
- **Verbal (Gut)**: 70-85% confidence, MEDDICC 7-8/10
- **High (Best Case)**: 40-60% confidence, MEDDICC 5-6/10

### MEDDICC Requirements

All deals must have:
- ✅ **Pain** (mandatory - no pain = no pipeline)
- ✅ At least 2 of: **Metrics, Champion, Decision Criteria**
- For Low forecast: All MEDDICC strong

### Weekly Notes Format

Every deal needs fresh notes (< 7 days old) in this format:
```
(Initials) Date

What's occurred in the last week:
- [activities with names + TITLES]

Next steps for the coming week:
- [action items with dates and owners]

Major Activities Remaining:
- [critical path]

Risks Remaining:
- [evolving risk narrative]
```

**Critical**: Always include titles! "Sarah Martinez (VP Finance)" not just "Sarah Martinez"

---

## Output You'll Receive

For each deal, expect:

### 1. Hygiene Status
```
✅ Compliant - No issues found
⚠️ Issues Found - 3 items need attention
🔴 Critical Issues - Must fix before forecast call
```

### 2. Issues List (if any)
```
Issues Found:
- ❌ Close date is 1/30/2025 - must use approved date (recommend 1/23/2025)
- ⚠️ MEDDICC: Economic Buyer not identified
- ❌ Note is 14 days old - needs update
```

### 3. Draft Weekly Note
```
Ready-to-copy/paste note in exact required format
```

### 4. Forecast Category Recommendation
```
Current: Verbal
Recommended: Verbal ✅
Rationale: MEDDICC 7/10, EB engaged, clear timeline
```

### 5. MEDDICC Status
```
✅ Metrics: $2M cost savings
✅ Economic Buyer: James Wilson (CFO)
⚠️ Decision Criteria: Partially known
[etc.]
```

### 6. Action Items
```
Action Items Before Forecast Call:
1. ✅ Copy/paste weekly note into SFDC
2. ⚠️ Update close date to 12/19/2025
3. ⚠️ Fill in Decision Criteria details
```

### 7. Risk Summary
```
Primary Risk: Security review timing
Mitigation: Champion escalating to EB
Overall Confidence: 75%
```

---

## Tips for Best Results

### 1. Provide Complete Data

More data = better analysis. Include:
- ✅ All email exchanges (even brief ones)
- ✅ Meeting notes from every call
- ✅ Current SFDC state
- ✅ Previous week's notes (for context)

### 2. Use Every Week Consistently

Forecast hygiene is like going to the gym - consistency matters. Use this every Tuesday without fail.

### 3. Be Honest About Data Gaps

If you don't have Gong transcripts, say so:
```
"I don't have Gong transcripts, but here's my manual notes from the calls: [notes]"
```

The skill will work with what you have.

### 4. Iterate and Refine

First draft might not be perfect. You can ask for refinements:
```
"The note for Acme Corp is too long - make it more concise"
"Add more detail about the security review timeline"
"Rephrase the risk section to be less alarming"
```

### 5. Don't Ignore Red Flags

If the skill flags a critical issue, don't dismiss it. These rules exist for good reason (forecast accuracy).

### 6. Combine with Your Judgment

The skill provides data-driven recommendations, but you know your deals best. If you disagree with a forecast category recommendation, that's fine - just make sure you can articulate why.

---

## Integration with Other Skills

### Works Well With:

**`metronome-gtm-strategist` skill**:
- Use `weekly-forecast-ops` to identify gaps (e.g., "no EB access")
- Use `metronome-gtm-strategist` to strategize how to close those gaps

**`weekly-battlefield-briefing` skill**:
- Use `weekly-battlefield-briefing` Sunday night to identify what deals need attention
- Use `weekly-forecast-ops` Tuesday morning to prepare compliant updates

**Example Combined Workflow**:
```
Sunday night: Battlefield Briefing identifies "Acme Corp needs EB engagement this week"
Monday: Use GTM Strategist to plan how to get EB meeting
Tuesday: Use Forecast Ops to validate MEDDICC and draft compliant note
```

---

## Troubleshooting

### "My notes are too long"
```
Ask: "Make the notes more concise - focus on top 3 activities only"
```

### "I don't have 6 days of data, only 3"
```
Say: "I only have 3 days of data. Work with what I've provided and flag any gaps."
```

### "The skill flagged something that's actually fine"
```
You can override. Just note it in your update:
"Close date is 1/30 (non-standard) but justified because customer fiscal year ends 1/31"
```

### "Hygiene check is too strict"
```
The rules are based on best practices for forecast accuracy. If something is genuinely N/A (e.g., "no competition because we're sole source"), note that in the field.
```

### "I want to look back further than 6 days"
```
Just specify: "Look back 10 business days instead of 6"
```

---

## Success Metrics

You're using this skill successfully when:

1. ✅ You spend <30 minutes on Tuesday forecast prep (vs. 2+ hours without it)
2. ✅ All your deals have compliant notes every week
3. ✅ Your manager stops asking "Can you update the notes for X deal?"
4. ✅ Your forecast accuracy improves (deals in Low actually close)
5. ✅ You catch risks early (not day before close)

---

## Advanced Usage

### Batch Processing Multiple Deals

```
Process all 12 of my Q4 deals:

Deal 1: [data]
Deal 2: [data]
...
Deal 12: [data]

For each, provide:
- Hygiene status (just flag issues, don't need full report)
- Draft note
- Forecast recommendation
```

### Focus on Just High-Risk Deals

```
Run hygiene check on all deals, but only generate full draft notes for the 3 flagged as high risk.
```

### Integration with CRM Export

```
Here's my CSV export from Salesforce with all opportunities. For each:
1. Validate close date
2. Check stage/forecast alignment
3. Flag any with stale notes (>7 days)

Then I'll provide additional data for the flagged deals.
```

---

## What This Skill DOESN'T Do

- ❌ **Replace your judgment**: You know your deals best
- ❌ **Make up information**: If you don't provide data, it won't invent it
- ❌ **Automatically update Salesforce**: You still need to copy/paste the notes
- ❌ **Close deals for you**: It helps with ops rigor, not selling strategy (use `metronome-gtm-strategist` for that)

---

## Version History

- **v1.0** (Current): Initial release
  - Complete hygiene validation
  - Weekly notes generation
  - MEDDICC + 3 Whys validation
  - Forecast category recommendations
  - 6-day lookback (flexible)
  - Risk identification

---

## Support & Feedback

This skill was created based on:
- Real-world forecast hygiene requirements from hypergrowth SaaS companies
- MEDDICC qualification methodology
- Best practices for forecast accuracy and operational rigor

For questions or improvements:
- Review the reference materials in `/references`
- Adapt the validation rules to your specific company requirements
- Share learnings with your sales team

---

## Quick Start Checklist

Ready to use this skill? Here's your checklist:

- [ ] Skill installed in Claude Code skills folder
- [ ] Understand the 4 approved close dates
- [ ] Understand Low/Verbal/High definitions
- [ ] Know the required notes format (Initials, Date, What/Next/Major/Risks)
- [ ] Have 6 days of activity data ready (emails, meetings, calls)
- [ ] Have current Salesforce export ready
- [ ] Ready to copy/paste outputs into Salesforce

**First Time Using?** Start with just 1-2 deals to get comfortable with the workflow.

---

**Revenue on Repeat = Repeatable Systems**

This skill ensures you have repeatable, rigorous forecast operations every single week.

**Tuesday Forecast Prep**: From 2 hours → 20 minutes. From stressful → systematic.

Let's go! 🚀
