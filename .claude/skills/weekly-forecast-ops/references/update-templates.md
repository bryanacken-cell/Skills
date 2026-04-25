# Weekly Update Templates & Examples

## The Standard Format (Required)

Every deal must have weekly notes in this exact format:

```
(Initials) MM/DD/YYYY

What's occurred in the last week:
- [Date]: [Activity with names + TITLES, details, outcomes]
- [Date]: [Activity with names + TITLES, details, outcomes]
- [Progress through sales stages, wins, setbacks]

Next steps for the coming week:
- [Date]: [Action item] - [Owner]
- [Date]: [Action item] - [Owner]
- [Strategic priorities]

Major Activities Remaining:
- [Critical path item 1]
- [Critical path item 2]
- [Gaps or blockers]

Risks Remaining:
- [Evolving risk narrative - update as deal progresses]
- [Include who owns the risk, timing concerns, escalation status]
```

---

## Core Formatting Rules

### 1. Always Include Titles

**❌ WRONG**:
```
Met with Sarah Chen to discuss pricing
```

**✅ RIGHT**:
```
Met with Sarah Chen (VP Engineering) to discuss pricing
```

**Why**: Titles provide context. Is Sarah an IC engineer or a VP? This matters for understanding deal progress.

---

### 2. Use Specific Dates

**❌ WRONG**:
```
Next steps for the coming week:
- Follow up on pricing
- Schedule security review
```

**✅ RIGHT**:
```
Next steps for the coming week:
- 11/13: Pricing discussion with CFO - BA leading
- 11/14: Kickoff security review with InfoSec - SE Tom supporting
```

**Why**: Dates create accountability and make it easy to track if things are happening on time.

---

### 3. Name Owners

**❌ WRONG**:
```
Next steps:
- Send proposal
- Schedule demo
```

**✅ RIGHT**:
```
Next steps:
- 11/12: Send updated proposal - BA (Bryan)
- 11/14: Schedule technical demo - Champion (Lisa) coordinating with her team
```

**Why**: Clear ownership. Who's responsible for making this happen?

---

### 4. Be Specific, Not Vague

**❌ WRONG**:
```
Had a good call with the team. They're interested. Will follow up soon.
```

**✅ RIGHT**:
```
11/8: Discovery call with Mike Torres (Director Infrastructure) and Lisa Rodriguez (Head of Product). Mike confirmed current billing system can't scale beyond 1M events/day, blocking their Q1 product launch. Lisa committed to introducing us to James Wilson (CFO) by 11/15.
```

**Why**: Specifics enable someone reading the note to understand exactly what happened and what it means for the deal.

---

### 5. Connect Activities to Outcomes

**❌ WRONG**:
```
Sent email to prospect
```

**✅ RIGHT**:
```
11/7: Sent pricing proposal ($250K annually) to James Wilson (CFO). He confirmed receipt and scheduled 11/13 meeting to discuss terms.
```

**Why**: Activity + outcome. Not just "we did something" but "we did something and here's what happened."

---

## Example Updates by Deal Stage

### S1 - Discovery Stage

**Context**: Early stage, qualifying fit, building relationships

```
(BA) 11/11/2024

What's occurred in the last week:
- 11/6: Initial discovery call with Sarah Martinez (VP Finance) and Tom Chen (Director Engineering). Identified pain: manual billing process causing 5% error rate and $2M annual revenue leakage.
- 11/8: Follow-up email sent with usage-based billing ROI framework. Sarah responded positively and requested technical deep dive.
- 11/9: Research on org structure - identified James Wilson (CFO) as likely Economic Buyer. Sarah reports to James.

Next steps for the coming week:
- 11/13: Technical discovery call with Tom Chen (Director Engineering) - SE Alex joining
- 11/14: Send business case framework to Sarah Martinez (VP Finance)
- 11/15: Request introduction to James Wilson (CFO) from Sarah

Major Activities Remaining:
- Complete technical discovery and validate fit
- Identify and engage Economic Buyer (James Wilson, CFO)
- Build business case with quantified ROI
- Develop internal Champion (Sarah or Tom)

Risks Remaining:
No major risks at this early stage. Primary focus is validating pain and establishing multi-threaded relationships. Will assess competitive landscape in next call.
```

---

### S2 - Technical Validation Stage

**Context**: POV in progress, technical champion emerging, deeper discovery

```
(BA) 11/11/2024

What's occurred in the last week:
- 11/5: POV kickoff with Tom Chen (Director Engineering) and his team. Began metering integration testing.
- 11/7: Mid-POV check-in - Tom confirmed Metronome is handling their test volume (5M events/day) with no issues. Stripe Billing struggled at 2M events/day in their earlier test.
- 11/8: Met with Sarah Martinez (VP Finance) to review billing ops workflow. She confirmed Metronome UI would reduce ops overhead by ~60% (from 10 hrs/week to 4 hrs/week).
- 11/10: POV wrap-up - Tom declared Metronome the technical winner. He's now our Champion and committed to presenting findings to James Wilson (CFO) on 11/14.

Next steps for the coming week:
- 11/14: Tom Chen (Director Engineering) presents POV results to James Wilson (CFO) - BA attending
- 11/15: Business case discussion with Sarah Martinez (VP Finance) - quantifying ROI
- 11/16: Request formal intro to James Wilson (CFO) to discuss budget and timeline

Major Activities Remaining:
- Engage Economic Buyer (James Wilson, CFO) and confirm budget
- Finalize business case with Finance (Sarah)
- Map decision process and timeline
- Identify and address decision criteria

Risks Remaining:
Competition risk with Stripe Billing has been mitigated through POV (we outperformed technically). Primary remaining risk is budget timing - need to confirm James Wilson (CFO) has budget allocated for Q4 or if this pushes to Q1. Will address in 11/14 meeting.
```

---

### S3 - Business Case Stage

**Context**: Solution validated, building business case, engaging EB

```
(BA) 11/11/2024

What's occurred in the last week:
- 11/5: Delivered business case to Sarah Martinez (VP Finance) showing $2.5M 3-year value ($2M revenue leakage saved + $500K eng time saved).
- 11/6: Sarah shared business case internally with James Wilson (CFO) and got positive feedback. He wants to meet with us.
- 11/8: First meeting with James Wilson (CFO) - he confirmed budget is approved and available for Q4. Target close 12/19/2025.
- 11/9: Decision process discussion with Sarah (Champion) - mapped out steps: 1) Final pricing (11/13), 2) Security review (2 weeks), 3) Legal/MSA (1 week), 4) Signature by 12/19.
- 11/10: Pricing proposal sent: $250K annually. Awaiting James's feedback.

Next steps for the coming week:
- 11/13: Pricing negotiation with James Wilson (CFO) - BA leading
- 11/15: Kickoff security review with Mike Patterson (Director InfoSec) - Sarah coordinating
- 11/16: MAP (Mutual Action Plan) review with Sarah Martinez (VP Finance, Champion) - confirm timeline to 12/19

Major Activities Remaining:
- Finalize pricing (in progress, expected by 11/15)
- Complete security review (2 weeks, target 11/29)
- Legal/MSA review (1 week, target 12/6)
- Final approval and signature (target 12/19)

Risks Remaining:
Security review timing is primary risk. Mike Patterson (Director InfoSec) indicated reviews typically take 2-3 weeks, but Sarah Martinez (Champion) is escalating to James Wilson (CFO) to expedite to 2 weeks. If security review goes beyond 11/29, close date may slip to 12/31 or 1/23. Monitoring closely.
```

---

### S4 - Negotiation Stage

**Context**: Proposal delivered, negotiating terms, legal in progress

```
(BA) 11/11/2024

What's occurred in the last week:
- 11/5: James Wilson (CFO) approved pricing at $250K annually. Moving forward to legal.
- 11/6: MSA sent to legal team (Jennifer Hayes, General Counsel). She acknowledged receipt and assigned to Mark Thompson (Senior Legal Counsel) for review.
- 11/8: Security review completed successfully - no blockers. Mike Patterson (Director InfoSec) signed off.
- 11/9: Legal call with Mark Thompson (Senior Legal Counsel) - he requested 3 minor MSA changes (standard data processing clauses). Our legal approved changes same day.
- 11/10: Revised MSA sent to Mark for final review. He committed to turnaround by 11/13.

Next steps for the coming week:
- 11/13: Legal final approval expected - Mark Thompson (Senior Legal Counsel)
- 11/14: DocuSign sent for signature to James Wilson (CFO)
- 11/15: Deal closes (target)

Major Activities Remaining:
- Legal final approval (in flight, expected 11/13)
- Signature from James Wilson (CFO)
- Kickoff and implementation planning

Risks Remaining:
Minimal risk at this stage. Legal review is nearly complete with only minor redlines. James Wilson (CFO) confirmed he's available to sign 11/14-11/15. Only potential slip factor is if legal finds unexpected issues, but Mark Thompson (Senior Legal Counsel) indicated no red flags. Confident in 11/15 or 12/19 close (well within Q4).
```

---

### S5 - Verbal Commit Stage

**Context**: Verbal approval received, paperwork in flight

```
(BA) 11/11/2024

What's occurred in the last week:
- 11/8: Verbal approval received from James Wilson (CFO) - deal is approved at $250K annually.
- 11/9: MSA fully executed by both parties.
- 11/10: Order form sent via DocuSign to James Wilson (CFO) for final signature.
- 11/10: James signed order form - deal is closed! 🎉

Next steps for the coming week:
- 11/13: Kickoff call with implementation team - Sarah Martinez (VP Finance) and Tom Chen (Director Engineering) attending
- 11/14: Handoff to Customer Success - BA introducing CS manager Priya
- 11/15: Welcome email and onboarding materials sent

Major Activities Remaining:
- Customer onboarding and implementation
- QBR scheduling for Q1

Risks Remaining:
No risks - deal is closed. Transitioning to customer success.
```

---

## Handling Special Scenarios

### Scenario 1: No Major Activity This Week

**Context**: Deal is progressing but nothing significant happened in last 6 days

**❌ WRONG** (Don't say "no updates"):
```
(BA) 11/11/2024

What's occurred in the last week:
- No major updates

Next steps for the coming week:
- Follow up with customer
```

**✅ RIGHT** (Show small activities, reaffirm status):
```
(BA) 11/11/2024

What's occurred in the last week:
- 11/6: Email exchange with Sarah Martinez (VP Finance, Champion) - she confirmed internal discussions are progressing and James Wilson (CFO) is reviewing our proposal. No concerns raised.
- 11/9: Shared case study (OpenAI usage-based billing success) with Tom Chen (Director Engineering) per his request.
- Deal status: Awaiting pricing decision from James Wilson (CFO), expected by 11/15.

Next steps for the coming week:
- 11/13: Check-in call with Sarah Martinez (VP Finance, Champion) - confirm status
- 11/15: Target date for pricing decision from James Wilson (CFO)
- 11/16: If approved, kickoff security review

Major Activities Remaining:
- Pricing approval (in progress, awaiting EB decision)
- Security review (2 weeks once approved)
- Legal/MSA (1 week)

Risks Remaining:
Timeline is still on track for 12/19 close, but if pricing decision delays beyond 11/15, may need to push close date to 12/31. Monitoring closely and staying in touch with Champion weekly.
```

**Why**: Even if there's no major activity, show you're engaged and aware of status. Don't leave it blank.

---

### Scenario 2: Deal Stalled / Champion Not Responding

**Context**: No response from key contacts in last week

**✅ RIGHT** (Acknowledge stall, outline recovery plan):
```
(BA) 11/11/2024

What's occurred in the last week:
- 11/6: Sent follow-up email to Sarah Martinez (VP Finance, Champion) - no response
- 11/8: Attempted call to Sarah - went to voicemail, left message
- 11/10: Sent email to Tom Chen (Director Engineering) to check status - no response yet

⚠️ RISK: No contact with Champion or team in 5 days (unusual for this deal)

Next steps for the coming week:
- 11/13: Attempt multi-threaded outreach to Mike Torres (Director Infrastructure) to check status
- 11/14: If no response, escalate to manager for advice on executive outreach
- 11/15: Consider reaching out to James Wilson (CFO) via LinkedIn if no Champion contact

Major Activities Remaining:
- Re-engage Champion and confirm deal is still active
- If deal is still live, resume security review and business case discussions
- If deal is deprioritized, move to next quarter or disqualify

Risks Remaining:
🔴 CRITICAL RISK: Loss of Champion contact suggests deal may be stalling or deprioritized. Possible causes: budget pulled, competing priority emerged, internal champion change. Need to re-establish contact urgently or risk losing deal. Recommend moving from Verbal to High forecast until we regain contact and assess status.
```

**Why**: Be transparent about stalls. Don't hide it. Acknowledge risk and outline recovery plan.

---

### Scenario 3: Major Progress / Breakthrough

**Context**: Big win this week (EB engaged, security passed, verbal approval, etc.)

**✅ RIGHT** (Highlight the win):
```
(BA) 11/11/2024

What's occurred in the last week:
- 11/6: 🎯 BREAKTHROUGH - First meeting with James Wilson (CFO, Economic Buyer). He confirmed budget is approved ($250K) and gave verbal green light to proceed. Target close: 12/19/2025.
- 11/7: Security review completed ahead of schedule - Mike Patterson (Director InfoSec) approved with no issues.
- 11/8: Legal review kickoff with Jennifer Hayes (General Counsel) - she's prioritizing our MSA for fast turnaround.
- 11/10: Sarah Martinez (Champion) shared that we're the unanimous choice internally - Stripe and Zuora eliminated.

Next steps for the coming week:
- 11/13: MSA redlines expected from legal - Mark Thompson (Senior Legal Counsel) handling
- 11/14: Final pricing and terms discussion with James Wilson (CFO)
- 11/15: Target to send DocuSign for signature

Major Activities Remaining:
- Legal MSA finalization (in progress, expected 11/13)
- Final pricing confirmation (11/14)
- Signature (target 11/15 or by 12/19)

Risks Remaining:
Minimal risk at this stage. All major hurdles cleared: EB approved, security passed, legal in progress, competition eliminated. Only remaining risk is standard legal review timing, but Jennifer Hayes (General Counsel) committed to fast-track. High confidence in close by 12/19 or sooner.

FORECAST RECOMMENDATION: Move to LOW (commit) - MEDDICC 9/10, EB engaged and approved, clear path to close.
```

**Why**: Celebrate wins and clearly signal when a deal de-risks significantly. This helps managers understand momentum.

---

### Scenario 4: Deal Slipped / Timeline Pushed

**Context**: Expected close date moved out

**✅ RIGHT** (Explain why, new timeline):
```
(BA) 11/11/2024

What's occurred in the last week:
- 11/6: Security review took longer than expected - Mike Patterson (Director InfoSec) identified additional questions around data residency requirements.
- 11/8: Addressed data residency questions with extended technical doc - Mike confirmed satisfied.
- 11/9: Security review now complete (11/9), but this pushed timeline by 1 week.
- 11/10: Discussed revised timeline with Sarah Martinez (Champion). She confirmed close date needs to move from 11/21 to 12/19 to accommodate legal review (now starting 11/11 instead of 11/4).

⚠️ TIMELINE CHANGE: Close date moved from 11/21/2025 to 12/19/2025 due to security review delay.

Next steps for the coming week:
- 11/13: Legal MSA review in progress - Mark Thompson (Senior Legal Counsel)
- 11/15: Pricing final confirmation with James Wilson (CFO)
- 11/20: Target MSA completion

Major Activities Remaining:
- Legal MSA review (2 weeks, target 11/25)
- Final pricing approval (target 11/15)
- Signature by 12/19/2025 (new target)

Risks Remaining:
Timeline slipped by 1 week due to security review extension, but no other blockers identified. James Wilson (CFO) confirmed 12/19 close date still works for their budget cycle. Sarah Martinez (Champion) remains engaged and confirmed deal is still top priority. Forecast remains VERBAL but moved to 12/19 close date.
```

**Why**: Be upfront about slips. Explain why, show new timeline, confirm deal is still on track (just later).

---

## Common Mistakes to Avoid

### Mistake 1: Writing in Past Tense Without Dates

**❌ WRONG**:
```
Met with the team. Sent proposal. Waiting to hear back.
```

**✅ RIGHT**:
```
11/6: Met with Sarah Martinez (VP Finance) and Tom Chen (Director Engineering).
11/8: Sent $250K proposal to James Wilson (CFO).
11/10: Awaiting feedback - James committed to response by 11/13.
```

---

### Mistake 2: Forgetting Titles

**❌ WRONG**:
```
Sarah confirmed budget is available.
```

**✅ RIGHT**:
```
Sarah Martinez (VP Finance, Champion) confirmed budget is available and approved by James Wilson (CFO).
```

---

### Mistake 3: Vague Next Steps

**❌ WRONG**:
```
Next steps:
- Follow up
- Send materials
- Schedule call
```

**✅ RIGHT**:
```
Next steps for the coming week:
- 11/13: Follow-up email to James Wilson (CFO) on pricing feedback - BA
- 11/14: Send ROI case study to Sarah Martinez (VP Finance) - BA
- 11/15: Schedule technical deep dive with Tom Chen (Director Engineering) - Champion coordinating
```

---

### Mistake 4: Not Updating Risks

**❌ WRONG** (Copy/paste same risk every week):
```
Risks Remaining:
Security review timing is a concern.
(Same note for 4 weeks straight)
```

**✅ RIGHT** (Evolving risk narrative):
```
Week 1:
Risks Remaining:
Security review timing is a concern - typical reviews take 2-3 weeks per Mike Patterson (Director InfoSec), but we need it done in 2 weeks to hit 12/19 close. Sarah Martinez (Champion) is escalating to James Wilson (CFO) to prioritize.

Week 2:
Risks Remaining:
Security review is progressing on schedule (week 1 of 2 complete). Mike Patterson (Director InfoSec) indicated no major red flags so far. On track for 11/20 completion. Risk level reduced from high to moderate.

Week 3:
Risks Remaining:
Security review completed 11/19 with no issues. This risk is now closed. New focus: Legal review timeline - target 1 week (by 11/26) to stay on track for 12/19 close.
```

---

## Writing Tips for Strong Notes

### 1. Lead With the Most Important Update

If something big happened, put it first:
```
What's occurred in the last week:
- 🎯 11/8: Economic Buyer engaged! First meeting with James Wilson (CFO) - he approved budget and timeline.
- 11/6: Security review completed with no blockers
- [other updates]
```

### 2. Use Chronological Order

List activities in date order (earliest to latest):
```
- 11/6: [activity]
- 11/8: [activity]
- 11/10: [activity]
```

### 3. Connect Dots Between Updates

Show how activities relate:
```
- 11/6: Sarah Martinez (VP Finance, Champion) requested ROI model
- 11/8: Delivered ROI model showing $2M savings
- 11/9: Sarah shared model with James Wilson (CFO) - positive feedback
- 11/10: James scheduled meeting for 11/13 to discuss budget
```

This reads like a story, not random disconnected activities.

### 4. Include Outcomes, Not Just Activities

**Activity only**: "Had a call with Sarah"
**Activity + Outcome**: "Had a call with Sarah Martinez (VP Finance) - she confirmed budget approved and introduced us to CFO"

### 5. Quantify When Possible

**Vague**: "They're interested in saving money"
**Quantified**: "They're targeting $2M in cost savings through billing automation and 60% reduction in ops overhead"

---

## Template: Copy/Paste Starting Point

Use this as your starting template and fill in the details:

```
(BA) 11/11/2024

What's occurred in the last week:
- [Date]: [Activity with Contact Name (Title), outcome]
- [Date]: [Activity with Contact Name (Title), outcome]
- [Date]: [Activity with Contact Name (Title), outcome]
- [Summary of overall progress: stage movement, major wins, or setbacks]

Next steps for the coming week:
- [Date]: [Action item] - [Owner: AE/SE/Champion/EB]
- [Date]: [Action item] - [Owner: AE/SE/Champion/EB]
- [Date]: [Action item] - [Owner: AE/SE/Champion/EB]

Major Activities Remaining:
- [Critical path item 1 with target date/owner]
- [Critical path item 2 with target date/owner]
- [Critical path item 3 with target date/owner]

Risks Remaining:
[Current risk status - update weekly with any changes. Include who owns risk mitigation, timing concerns, and escalation if needed. If no risks, state "No major risks identified at this stage."]
```

---

## Remember

**Your notes are read by**:
- Your manager (in forecast reviews)
- Sales ops (for pipeline reporting)
- Sales leadership (for deal strategy)
- Your future self (6 months from now: "What happened with this deal?")

**Make them**:
- Clear enough that anyone can understand in 60 seconds
- Specific enough to be actionable
- Honest enough to surface real risks
- Complete enough to track progress

**The best notes**:
- Tell a story of deal progression
- Include names and titles for context
- Have specific dates and owners
- Are updated every week without fail

---

**Revenue on Repeat = Repeatable Systems**

Clean notes every week = accurate forecasts = predictable revenue = successful company.
