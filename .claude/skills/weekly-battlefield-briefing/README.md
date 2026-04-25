# Weekly Battlefield Briefing - Your BD Chief of Staff

## Overview

This skill acts as your personal business development chief of staff, analyzing all available systems every Sunday night to generate a prioritized weekly action plan. It's designed for revenue leaders who manage significant portions of company revenue and need tactical situational awareness without the fluff.

## What It Does

Analyzes your past 30 days across all systems to deliver:

1. **Executive Summary** (60 seconds) - Where you stand on forecast, coverage, and key signals
2. **Top 15 Priority Actions** (Next 5 days) - Ruthlessly prioritized by revenue impact and urgency
3. **Inflight Deal Intelligence** - Health assessment on all commit/best-case deals
4. **Stalled Opportunities** - What's stuck and how to restart
5. **Pipeline Creation** - Where to find new revenue opportunities
6. **Missed Follow-Ups** - What dropped that needs cleanup
7. **Red Flags** - What requires immediate escalation

**No fluff. No theory. Just tactical intelligence for winning.**

---

## When to Use This Skill

### Primary Use Case: Sunday Night Ritual

**Every Sunday evening (30-45 minutes)**:
1. Export data from your systems (SFDC, Gmail, Calendar, etc.)
2. Run the briefing
3. Review output (10-15 minutes)
4. Block calendar Monday morning for P0 items
5. Start Monday with total clarity

### Secondary Use Cases

**Ad-Hoc Throughout Week**:
- **Deal Triage Mode**: Focus only on deal health assessment
- **Pipeline Gap Mode**: Where to find more pipeline
- **Fire Drill Mode**: Urgent situation needs immediate analysis
- **Pre-Forecast Prep**: Before weekly forecast calls

**After Time Away**:
- Returning from PTO
- After conference travel
- Post-QBR catching up
- New quarter kickoff

---

## What You Need to Provide

### Minimum Required

**Salesforce Export** (CSV or summary):
- All open opportunities
- Amounts, stages, close dates
- Last activity dates
- Owner, contacts

**Gmail Key Threads**:
- Important customer/prospect threads from past 30 days
- Executive communications
- Anything requiring follow-up

**Calendar**:
- Past 30 days meetings
- Next 7 days upcoming

### Strongly Recommended

**Gong Call Summaries**:
- Recent call transcripts or AI summaries
- Key conversations from last 2 weeks

**Slack Threads**:
- Key channel activity
- @mentions you received
- Customer-specific channels

**Google Drive**:
- Active Mutual Action Plans
- Proposals out with customers
- Recent business cases

### Optional But Helpful

- Pipeline coverage reports
- Win/loss data
- Customer health scores
- Marketing lead data
- Partner pipeline

---

## Skill Contents

```
weekly-battlefield-briefing/
├── SKILL.md                          # Main skill (comprehensive methodology)
├── README.md                         # This file
└── references/
    └── priority-matrix.md           # How to score and rank actions
```

---

## How to Use

### Standard Weekly Briefing

```
Generate my weekly battlefield briefing.

Context:
- I'm responsible for $X quota, currently at Y% of target
- Top priority: [e.g., close Q4 deals, build Q1 pipeline]
- Key concerns: [e.g., Deal X went silent, need more pipeline]

Attached:
- Salesforce opportunities (CSV)
- Gmail key threads (paste or describe)
- Calendar summary (paste or describe)
- [Any Gong summaries]

Give me top 15 priorities for this week.
```

### Deal Triage Mode

```
Run deal triage mode on my active opportunities.

Focus: MEDIC scoring, risk assessment, next actions

Attached:
- [SFDC opportunity list]
- [Recent activity notes]

Sort by risk level (red flags first), then revenue.
```

### Pipeline Gap Analysis

```
Run pipeline gap analysis.

Current metrics:
- Pipeline: $X
- Quota: $Y
- Coverage: Z.Zx (need 3-4x)
- Gap: Need $X more

Show me top 10 highest-probability pipeline creation opportunities.
```

### Fire Drill (Urgent Situation)

```
URGENT: [Describe situation]

Need immediate situation report with:
1. What happened
2. Impact assessment
3. Immediate next steps (24 hours)
4. Who needs to be involved

Time-sensitive: [Why urgent]
```

### Pre-Forecast Preparation

```
Prep for my forecast call tomorrow.

For each deal in commit + best case:
- MEDIC score
- 3 Whys strength
- Risk assessment
- Standard forecast update format

Attached:
- [Opportunity list with notes]
```

---

## Output Structure

### Executive Summary
**60-second read**: Forecast health, key signals, bottom line assessment

### Top 15 Priority Actions
**Organized by**:
- **P0 (Critical)**: Must do this week - typically 3-5 actions
- **P1 (High)**: Should do this week - typically 5-7 actions
- **P2 (Medium)**: Nice to have - typically 3-5 actions

**Each action includes**:
- **What**: Specific action with detail
- **Who**: Specific stakeholders by name
- **When**: Day + time recommendation
- **Why**: Business impact (revenue, unblocks, creates pipeline)
- **Context**: Why this matters now
- **Prep Needed**: Any prep work required

**Categorized by**:
- (A) Inflight deal acceleration
- (B) Net-new pipeline creation
- (C) Internal stakeholder coordination
- (D) Customer follow-ups / escalations
- (E) Strategic planning / executive prep

### Deal Intelligence
**For each active deal**:
- Health assessment (🟢 🟡 🔴)
- MEDIC score
- Last activity
- Next steps
- Gaps/risks
- What you must do

### Additional Sections
- Stalled opportunities (reactivation plans)
- Pipeline creation opportunities (hot leads)
- Missed follow-ups (cleanup needed)
- Internal coordination required
- Customer escalations (if revenue-impacting)
- Executive alignment needed
- Competitive intelligence
- Calendar preview (upcoming meetings needing prep)
- Red flags requiring escalation
- Metrics snapshot

---

## Priority Scoring System

Actions are ranked using weighted scoring:

| Factor | Weight | Scoring |
|--------|--------|---------|
| **Revenue Impact** | 40% | $1M+ = 10pts, $500K-$1M = 8pts, etc. |
| **Urgency** | 30% | <24hrs = 10pts, 24-48hrs = 8pts, etc. |
| **Deal Stage** | 20% | Closing = 10pts, Late = 8pts, etc. |
| **Ease** | 10% | <30min = 10pts, 30-60min = 8pts, etc. |

See [priority-matrix.md](references/priority-matrix.md) for complete scoring details.

### Priority Categories

**P0 - Critical** (Score 7.5+):
- Deals closing this week/month
- Customer escalations with revenue at risk
- Executive commitments
- Missed deadlines blocking deals
- Competitor threats requiring immediate response

**P1 - High** (Score 5.0-7.4):
- Deal acceleration (multi-threading, exec access)
- High-value pipeline creation (>$250K TAM)
- Key follow-ups overdue >5 days
- Internal coordination for P0 deals
- Proposals/business cases awaiting delivery

**P2 - Medium** (Score <5.0):
- Net-new prospecting
- Internal planning/strategic work
- Lower-stakes follow-ups
- Networking/relationship building

---

## Integration with Other Skills

### Works with metronome-gtm-strategist

The briefing identifies what needs to be done. The GTM strategist helps you do it:

**Example Workflow**:
1. **Briefing says**: "Deal X needs MEDIC assessment - gaps unclear"
2. **Call GTM strategist**: Run detailed MEDIC + 3 Whys on Deal X
3. **Briefing next week**: Incorporates findings, shows progress

**Delegation**:
```
# After getting your briefing
For Deal X identified in briefing:

Using metronome-gtm-strategist, run full MEDIC assessment
and generate 3 Whys business case.
```

### Complements Your Tools

**CRM/Salesforce**: Pulls opportunity data → Briefing adds intelligence
**Gong**: Provides transcripts → Briefing extracts action items
**Gmail**: Shows threads → Briefing identifies follow-ups
**Calendar**: Lists meetings → Briefing assesses prep needs

---

## Weekly Ritual Guide

### Sunday Night (30-45 minutes)

**Step 1: Prepare Data (10 min)**
- [ ] Export Salesforce opportunities
- [ ] Gather key Gmail threads
- [ ] Review calendar (past 30 days + next 7)
- [ ] Collect any Gong summaries
- [ ] Note any Slack @mentions or key threads

**Step 2: Run Briefing (15-20 min)**
- [ ] Invoke skill with all data
- [ ] Let it analyze and generate report
- [ ] Review output for accuracy

**Step 3: Plan Your Week (10-15 min)**
- [ ] Read executive summary (60 sec)
- [ ] Review top 15 actions
- [ ] Block calendar for P0 items
- [ ] Note any prep work needed
- [ ] Identify anything to delegate

### Monday Morning (15 minutes)

- [ ] Re-read briefing
- [ ] Tackle first P0 item
- [ ] Delegate any appropriate items
- [ ] Stay disciplined on priority order

### Throughout Week

- [ ] Execute priority list
- [ ] Log activities in CRM
- [ ] Adjust priorities if fires emerge
- [ ] Track completion rate (target 80%+ of P0s)

### Friday Afternoon (15 minutes)

- [ ] Week in review: What got done?
- [ ] What didn't get done? Why?
- [ ] Any early intel for next Sunday's briefing?

---

## Customization Options

### Analysis Window
- **Default**: 30 business days lookback, 5 days forward
- **Adjust**: "Look back 60 days" or "Focus on last 2 weeks"

### Focus Mode
- **Deal-only**: Only analyze inflight opportunities
- **Pipeline-only**: Only net-new creation
- **Customer health**: Existing customer escalations/expansion
- **Executive prep**: Upcoming leadership meetings

### Output Length
- **Quick hit**: Top 5 actions only (5 min read)
- **Standard**: Top 15 actions (15 min read) - DEFAULT
- **Comprehensive**: Top 25 + deep analysis (30 min read)

### Tone
- **Battlefield**: Urgent, tactical, military-style - DEFAULT
- **Executive**: Polished, strategic, board-level
- **Coach**: Supportive, developmental, teaching

---

## Red Flags the Skill Identifies

### Deal-Level 🔴

- Champion went silent (>7 days no response)
- Competitor mentioned as "leading candidate"
- Close date slipped >2 weeks without new date
- Single-threaded deal in late stage
- Economic buyer never met
- Legal/procurement stalled >3 weeks

### Pipeline-Level 🔴

- <2X pipeline coverage (vs 3-4X target)
- No new pipeline created in 2+ weeks
- Commit forecast <80% of monthly quota
- Multiple deals slipped from this month

### Activity-Level 🔴

- <5 customer meetings in past week
- <10 prospecting activities per day
- No new opportunities created in 2+ weeks
- CRM not updated in 5+ days

---

## Success Metrics

### Week 1-2 (Getting Started)

**Immediate Benefits**:
- ✅ Total situational awareness (no surprises)
- ✅ Clear action plan (know what Monday looks like)
- ✅ Risk identification (see problems early)
- ✅ Priority clarity (stop guessing what matters)

**Track**:
- P0 completion rate (target: 80%+)
- Time to generate briefing (should decrease)
- Quality of priorities (do they feel right?)

### Week 3-6 (Finding Rhythm)

**Developed Habits**:
- ✅ Sunday night ritual established
- ✅ Monday mornings start with focus
- ✅ Less reactive, more proactive
- ✅ Forecast accuracy improving

**Track**:
- Deals saved from red flag status
- New pipeline created from identified gaps
- Follow-ups that were caught vs. missed
- Meeting prep quality

### Month 2-3 (Operating at Peak)

**Sustained Excellence**:
- ✅ Forecast accuracy high (80%+ commit rate)
- ✅ Pipeline coverage consistent (3-4X)
- ✅ Deals rarely stall (early intervention)
- ✅ Stress reduced (always have a plan)

**Track**:
- Quota attainment trending
- Deal cycle time (should decrease)
- Win rate (should increase)
- Time saved (recaptured hours)

---

## Common Use Cases

### 1. Returning from PTO

**Scenario**: You were out for a week, need to catch up fast

**Briefing Focus**:
```
Generate catch-up briefing after 1 week PTO.

Emphasis on:
- What happened while I was out
- Anything urgent that emerged
- Follow-ups I need to do immediately
- Deals that progressed or stalled

Look back: 14 days (to capture pre-PTO + during)
```

### 2. Month/Quarter End Crunch

**Scenario**: Final week of month, must close deals

**Briefing Focus**:
```
Generate month-end closing briefing.

Focus: Only deals closing this month

For each:
- What blocks close?
- Who must I talk to?
- What deliverables are needed?
- When must each happen?

Priority: P0 only (closing deals)
```

### 3. Pipeline Crisis

**Scenario**: Coverage is low, need pipeline fast

**Briefing Focus**:
```
Generate pipeline gap briefing.

Current coverage: 2.1x (need 4x)
Gap: $X needed

Show me:
- Top 10 expansion opportunities (existing customers)
- Top 10 net-new prospects (ICP, high intent)
- Top 5 partner/referral plays

Priority: Pipeline creation only (Category B)
```

### 4. Deal at Risk

**Scenario**: Major deal went silent, need intervention plan

**Briefing Focus**:
```
URGENT: Deal X ($XXX) went silent.

Last activity: [date]
Last contact: [name/title]
Situation: [describe]

Need:
1. Risk assessment (why silent, what happened)
2. Save plan (specific steps to reactivate)
3. Multi-threading plan (who else to reach)
4. Escalation plan (if needed)
```

---

## Pro Tips

### 1. Be Honest with Data

**Don't cherry-pick**. Give the skill everything - good and bad. It can only help if it sees the real picture.

### 2. Act on P0s Immediately

**Monday morning, first thing**: Do P0 #1. Don't check email first. Execute.

### 3. Trust the Scoring

**If something feels wrong**, it probably is. But give the algorithm a chance - it's based on data, not gut feel.

### 4. Track Completion Rate

**If you're completing <70% of P0s**, you're overcommitting. Adjust priorities.

### 5. Refine Over Time

**Week 1-2**: Getting used to format
**Week 3-4**: Calibrating priorities
**Week 5+**: Operating at peak

### 6. Delegate Ruthlessly

**Just because it's in your top 15 doesn't mean YOU must do it**. Delegate P2s when possible.

### 7. Block Time Immediately

**After reading briefing, block calendar**. P0s get actual time blocks, not "I'll find time."

### 8. Review Friday

**End of week**: Did priorities match reality? What would you change next week?

---

## Common Questions

### Q: How long does it take to run?

**A**:
- Data prep: 10 minutes (you gathering info)
- Skill execution: 15-20 minutes (skill analyzing)
- Review: 10-15 minutes (you reading + planning)
- **Total: 30-45 minutes Sunday night**

### Q: What if I don't have all the data sources?

**A**: Skill works with whatever you provide. More data = better insights, but minimum requirement is Salesforce opportunity list.

### Q: Can I run it mid-week?

**A**: Yes! Sunday is recommended cadence, but run anytime you need situational awareness or after time away.

### Q: What if priorities change during week?

**A**: Adjust! The briefing is a starting point, not a straitjacket. If a fire emerges Tuesday, that becomes new P0.

### Q: How does it handle confidential info?

**A**: Only you see the briefing. Don't share sensitive details in public forums. Keep briefings internal.

### Q: Can my team use this?

**A**: Yes, each person can run their own briefing. Can also generate team-level briefing if you're a manager.

---

## Troubleshooting

### "Priorities don't seem right"

**Possible Issues**:
- Not enough context provided (give more detail on deals)
- Scoring weights don't match your goals (can adjust)
- Missing critical information (provide more data sources)

**Fix**: Provide more context, especially around urgency and revenue impact.

---

### "Too many P0s"

**Possible Issues**:
- Genuinely in crisis mode (many urgent things)
- Scoring too aggressive (everything seems urgent)
- Not enough delegation (trying to do everything)

**Fix**: Be more selective about what's truly "closing this week" or "revenue at risk."

---

### "Not enough actionable detail"

**Possible Issues**:
- Input data too high-level (give specific details)
- Not enough context about deals (share more notes)
- Missing recent activity (provide latest updates)

**Fix**: Share actual email threads, call notes, specific interactions.

---

### "Missing obvious priorities"

**Possible Issues**:
- Data source not included (e.g., forgot to share key email)
- Context not provided (skill doesn't know backstory)
- Timing not clear (skill doesn't know deadline)

**Fix**: Explicitly call out any known critical items when requesting briefing.

---

## Next Steps

### Week 1: Get Started

1. **This Sunday**: Run your first briefing
   - Gather data (30 min)
   - Run briefing (20 min)
   - Review + plan (15 min)

2. **This Monday**: Execute first 3 P0s
   - Block time on calendar
   - Don't get distracted
   - Log activities

3. **This Friday**: Review
   - What got done?
   - What didn't? Why?
   - Was prioritization accurate?

### Week 2-4: Build Habit

1. **Repeat weekly**
2. **Track completion rates**
3. **Refine data inputs**
4. **Adjust priorities if needed**
5. **Delegate more**

### Month 2+: Optimize

1. **Analyze patterns**: What always works? What doesn't?
2. **Refine process**: Can you prep data faster?
3. **Integrate deeply**: Make it part of your rhythm
4. **Share with team**: Help others adopt

---

## Remember

**This is not a status report. This is a weapon.**

**Every Sunday night, 30 minutes, total clarity for the week.**

**No surprises. No "I forgot." No "I didn't realize."**

**Just ruthless prioritization and tactical execution.**

**You're responsible for 20% of company revenue.**

**Act like it.**

**This briefing ensures you always know what's winning, what's at risk, what's missing, and what to do Monday.**

---

## Version History

- **v1.0**: Initial release
  - Standard weekly briefing format
  - Top 15 priority actions
  - Multi-system analysis (Gmail, Calendar, SFDC, Gong, Slack)
  - Deal triage, pipeline gap, fire drill modes
  - Priority scoring matrix
  - Integration with metronome-gtm-strategist

---

Ready to run your first briefing? Gather your data and let's go. 🎯
