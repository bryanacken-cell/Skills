# Action Item Tracking Guide

## How to Extract and Track Commitments from Sales Calls

This guide provides a systematic approach to identifying, tracking, and following up on action items from every sales call.

---

## Why Action Item Tracking Matters

**Accountability**: Clear owners and deadlines create accountability
**Momentum**: Deals stall when action items aren't tracked
**Forecast Accuracy**: Tracking completion predicts deal health
**Professionalism**: Following through builds trust

**The Pattern**:
- Deals with completed action items → Progress → Close
- Deals with incomplete action items → Stall → Slip or lose

---

## Three Types of Action Items

### 1. YOUR Action Items (AE/SE Owned)

**What You Committed To**:
- Send materials (technical docs, case studies, proposals)
- Make introductions (to customers, executives, technical experts)
- Provide answers (to questions raised on the call)
- Schedule meetings (demos, technical deep dives, exec briefings)
- Build artifacts (ROI models, business cases, custom demos)

**Identifying Your Action Items**:
- Listen for: "Can you...", "Could you...", "Would you...", "Do you have..."
- Look for: Questions asked that need follow-up answers
- Implied: Gaps identified that you need to address

**Example Extractions**:
```
Customer says: "Can you send me the technical architecture doc?"
→ Action Item: Send technical architecture doc - By [Date] - BA (Bryan)

Customer asks: "How does this integrate with Salesforce?"
→ Action Item: Answer Salesforce integration question (send doc or schedule technical call) - By [Date] - SE (Alex)

Customer mentions: "I'd love to see how OpenAI uses this"
→ Action Item: Connect customer with OpenAI reference or send case study - By [Date] - BA
```

### 2. THEIR Action Items (Customer Owned)

**What They Committed To**:
- Make introductions (to EB, other stakeholders, decision-makers)
- Provide information (volume data, org charts, requirements)
- Review materials (proposals, technical docs, business cases)
- Schedule internal discussions (present to team, get feedback)
- Complete evaluations (POVs, technical reviews, security assessments)
- Make decisions (approve budget, choose vendor, move to next stage)

**Identifying Their Action Items**:
- Listen for: "I'll...", "We'll...", "Let me...", "I can..."
- Look for: Commitments made about next steps
- Implied: Prerequisites for deal to move forward

**Example Extractions**:
```
Customer says: "I'll introduce you to our CFO next week"
→ Action Item: Introduce Bryan to James Wilson (CFO) - By [Date] - Sarah Martinez (VP Finance)

Customer says: "Let me review this with my team and get back to you"
→ Action Item: Review proposal with team and provide feedback - By [Date implied: end of week] - Tom Chen (Director Engineering)

Customer mentions: "We need to run a security review"
→ Action Item: Coordinate security review kickoff - By [Date TBD, probe for timeline] - Mike Patterson (Director InfoSec)
```

### 3. MUTUAL Action Items (Joint Ownership)

**What Requires Collaboration**:
- Schedule meetings (both sides need to coordinate)
- POV planning (joint success criteria and timeline)
- Integration planning (technical teams working together)
- Business case building (combining their data with your model)

**Example Extractions**:
```
"Let's schedule a technical deep dive"
→ Action Item: Schedule technical deep dive - By [Date] - Sarah Martinez (coordinating) + BA (sending calendar invite)

"We should do a POV to validate this"
→ Action Item: Create POV plan with success criteria - By [Date] - SE (Alex) + Tom Chen (Director Engineering)
```

---

## Extraction Framework: The 5 W's

For every action item, capture:

### 1. **WHAT** - The Specific Action
- Be specific, not vague
- Good: "Send technical architecture doc addressing API integration and scalability"
- Bad: "Send some materials"

### 2. **WHO** - The Owner
- Name and title for customer action items
- Your name for your action items
- Good: "Sarah Martinez (VP Finance, Champion)"
- Bad: "Champion"

### 3. **WHEN** - The Deadline
- Explicit: Customer said "by Friday" → Convert to MM/DD/YYYY
- Implicit: "Next week" → Recommend specific date
- Missing: Assign reasonable deadline based on urgency
- Good: "By 11/15/2024"
- Bad: "Soon"

### 4. **WHY** - The Context (optional but helpful)
- Why does this matter?
- What's blocked without it?
- Example: "Needed before EB meeting on 11/18"

### 5. **DEPENDENCIES** - What's Blocked
- What can't happen until this is done?
- Example: "Technical doc (11/13) → Tom's review (11/15) → EB intro (11/16)"

---

## Action Item Format Template

```
YOUR ACTION ITEMS:
1. [What] - By [When] - [Your Name] - Status: Pending
   Context: [Why it matters]
   Dependency: [What's blocked without this]

2. [What] - By [When] - [Your Name] - Status: Pending

THEIR ACTION ITEMS:
1. [What] - [Owner Name (Title)] - By [When]
   Context: [Why it matters]
   Follow-Up: [If not done, what's your follow-up plan]

2. [What] - [Owner Name (Title)] - By [When]

MUTUAL ACTION ITEMS:
1. [What] - [Your Name] + [Their Name (Title)] - By [When]

DEPENDENCIES:
- [Item A] must happen before [Item B]
- [Item C] blocks [Item D]

FOLLOW-UP TRIGGERS:
- If [Item X] doesn't happen by [Date] → [Follow-up action]
- If no response by [Date] → [Escalation plan]
```

---

## Example: Full Action Item Extraction from Call

**Call Context**: Discovery call with Acme Corp (Sarah Martinez, VP Finance + Tom Chen, Director Engineering)

**What Was Discussed**:
- They need to scale billing from 2M to 10M events/day
- $2M annual revenue leakage from billing errors
- Need solution by Q1
- Want technical deep dive, then CFO intro
- Evaluating Stripe as well

**Extracted Action Items**:

```
YOUR ACTION ITEMS:
1. Send technical architecture doc addressing Tom's questions on API integration, scalability to 10M+ events/day, and real-time metering - By 11/13 - BA (Bryan) - Status: Pending
   Context: Tom needs this to review before technical deep dive on 11/15
   Dependency: Blocks Tom's review and prep for 11/15 meeting

2. Prepare ROI framework showing $2M revenue leakage reduction for Sarah - By 11/14 - BA (Bryan) - Status: Pending
   Context: Sarah will use this in her business case to CFO
   Dependency: Needed before CFO introduction on 11/16

3. Schedule technical deep dive for 11/15 with Tom's infrastructure team - By 11/12 (tomorrow) - BA (Bryan) - Status: Pending
   Context: Next step in evaluation process
   Dependency: Deal can't progress without this

4. Connect Tom with customer reference (technical deep dive) - OpenAI Director of Infrastructure - By 11/14 - BA (Bryan) - Status: Pending
   Context: Tom wants to hear from technical peer on scalability
   Dependency: Strengthens champion relationship

THEIR ACTION ITEMS:
1. Share current billing volume data and growth projections for sizing - Sarah Martinez (VP Finance) - By 11/13
   Context: We need this to provide accurate pricing in proposal
   Follow-Up: If not received by 11/14, call Sarah to check status

2. Review technical architecture doc and provide feedback/questions - Tom Chen (Director Engineering) - By 11/14
   Context: We need his feedback before 11/15 technical deep dive
   Follow-Up: If no response by 11/14 end of day, email to confirm he received it

3. Introduce Bryan to James Wilson (CFO) for business case discussion - Sarah Martinez (VP Finance) - By 11/16
   Context: Critical to engage Economic Buyer
   Follow-Up: If intro doesn't happen by 11/17, offer to reach out directly via LinkedIn

4. Coordinate 11/15 technical deep dive with infrastructure team - Tom Chen (Director Engineering) - By 11/14
   Context: Need his team on the call to validate technical fit
   Follow-Up: If not coordinated by 11/14, follow up to confirm who's attending

DEPENDENCIES:
- Technical doc (Bryan, 11/13) → Tom's review (Tom, 11/14) → Technical deep dive prep complete
- ROI framework (Bryan, 11/14) → Business case prep → CFO intro (Sarah, 11/16)
- Technical deep dive success (11/15) → Accelerates CFO intro and EB engagement

FOLLOW-UP TRIGGERS:
- If technical doc doesn't go out by 11/13 → Blocks Tom's review, pushes technical deep dive risk
- If no billing volume data by 11/14 → Can't provide accurate proposal, delays pricing discussion
- If CFO intro doesn't happen by 11/18 → Deal timeline at risk, consider direct LinkedIn outreach to CFO
- If technical deep dive attendance is unclear by 11/14 → Call Tom to confirm attendees
```

---

## Prioritization: Which Action Items Matter Most?

Not all action items are equal. Prioritize based on:

### P0 - CRITICAL (Do Immediately)
- Blocks deal progress
- Customer waiting on it
- Deadline is <24 hours
- EB engagement dependent on it

**Examples**:
- "Send proposal that EB is waiting to review (close date in 2 weeks)"
- "Answer critical technical question that's blocking POV kickoff"
- "Introduce to EB as committed (meeting is tomorrow)"

### P1 - HIGH PRIORITY (Do This Week)
- Important for deal momentum
- Commitment made to customer
- Deadline within 5 days
- Required for next meeting

**Examples**:
- "Send technical doc before next week's deep dive"
- "Schedule demo that was promised"
- "Provide ROI model for their business case"

### P2 - NORMAL PRIORITY (Do When Possible)
- Nice to have, not blocking
- No specific deadline
- Relationship building

**Examples**:
- "Connect them with customer reference (they asked but no urgency)"
- "Send case study for their reference"
- "Schedule exploratory call with another stakeholder"

---

## Tracking Completion: Status Management

### Status Levels

**Pending**: Not started yet
**In Progress**: You're working on it
**Blocked**: Can't complete (need something else first)
**Complete**: Done and delivered
**Waiting**: Waiting for customer's action

### How to Track

**Use a Simple System**:
```
Action Item: Send technical doc
Status: Pending → In Progress → Complete ✅
Date Completed: 11/13
Notes: Sent via email at 2pm, Tom confirmed receipt
```

**For Customer Action Items**:
```
Action Item: Sarah introduces to CFO
Status: Pending → Waiting (in Sarah's court)
Follow-Up: If not done by 11/17, escalate
```

---

## Follow-Up Strategy

### When to Follow Up

**General Rule**: If they don't complete their action item by deadline + 1 business day, follow up.

**Follow-Up Cadence**:
- **Day of deadline**: Wait until end of day
- **Day after deadline**: Send gentle follow-up
- **2 days after deadline**: Call or stronger follow-up
- **3-5 days after deadline**: Escalate (may indicate deprioritization)

### How to Follow Up

**First Follow-Up (Gentle)**:
```
Subject: Re: [Original topic]

Sarah,

Quick follow-up on the introduction to James Wilson (CFO) we discussed last week. I know things get busy - just wanted to make sure this didn't fall through the cracks.

Still targeting this week? Happy to work around your and James's schedules.

Best regards,
Bryan
```

**Second Follow-Up (Firmer)**:
```
Subject: Re: CFO introduction - alternative approaches?

Sarah,

I haven't heard back on the introduction to James Wilson. I imagine priorities may have shifted, or perhaps I should take a different approach?

If you'd prefer, I can reach out directly via LinkedIn to introduce myself and reference our conversations. Let me know what works best.

Best regards,
Bryan
```

**Third Follow-Up (Escalation)**:
```
[Consider if deal is still real. If Champion is ghosting, may need to multi-thread or reach out to EB directly]
```

---

## Red Flags in Action Item Tracking

### 🔴 Critical Red Flags

**Pattern 1: They Never Complete Their Action Items**
- Promised intro to EB → Didn't happen
- Said they'd review proposal → No response
- Committed to scheduling meeting → No follow-up
- **What It Means**: Deal is not a priority for them. Risk of stall/loss.

**Pattern 2: Repeated Rescheduling**
- Meeting scheduled → Cancelled → Rescheduled → Cancelled again
- **What It Means**: Something else is more important. Deprioritization risk.

**Pattern 3: Vague Commitments**
- "I'll get back to you" (no timeline)
- "Let me check with my team" (no follow-up)
- **What It Means**: Not actually committed. May be trying to politely exit.

### ⚠️ Warning Signs

**Pattern 1: Slow Response Times**
- Used to respond same day → Now taking 3-5 days
- **What It Means**: Priorities shifting. Monitor closely.

**Pattern 2: Action Items Pushed to "Next Week" Repeatedly**
- "I'll do it next week" → Next week: "I'll do it next week"
- **What It Means**: Never actually getting to it. Low priority.

### 🟢 Positive Signals

**Pattern 1: They Complete Action Items Early**
- Deadline Friday → They do it Wednesday
- **What It Means**: High priority for them. Deal is moving.

**Pattern 2: They Proactively Update You**
- "Hey, I completed X and also did Y"
- **What It Means**: Engaged and taking ownership. Strong signal.

**Pattern 3: They Hold You Accountable**
- "Did you send that doc you promised?"
- **What It Means**: They're tracking your commitments too. Mutual accountability = good.

---

## Common Action Item Mistakes

### Mistake 1: Not Setting Deadlines

**Wrong**:
```
Action Item: Send technical doc
No deadline → Sits in your backlog → Customer moves on
```

**Right**:
```
Action Item: Send technical doc - By 11/13 - BA (Bryan)
Clear deadline → You prioritize → Customer receives promptly
```

### Mistake 2: Vague Action Items

**Wrong**:
```
Action Item: Follow up with customer
(Follow up about what? When? With whom?)
```

**Right**:
```
Action Item: Follow up with Sarah Martinez (VP Finance) about CFO introduction status - By 11/17 - BA (Bryan)
```

### Mistake 3: Not Tracking Customer Action Items

**Wrong**:
```
Only tracking what you need to do
→ Customer doesn't follow through → Deal stalls → You blame them, but didn't hold them accountable
```

**Right**:
```
Tracking both sides
→ Customer doesn't follow through → You follow up proactively → Re-engage or identify deprioritization early
```

### Mistake 4: No Dependencies Mapped

**Wrong**:
```
Action Item: Send proposal
Action Item: Schedule EB meeting
(Don't realize EB meeting depends on proposal being reviewed first)
```

**Right**:
```
Action Item: Send proposal - By 11/13
Action Item: Schedule EB meeting - By 11/18 (DEPENDS ON: Proposal review)
Dependency: EB won't meet until they've reviewed proposal
```

---

## Action Item Dashboard (Weekly View)

**Format for Tracking Multiple Deals**:

```
=== MY ACTION ITEMS THIS WEEK ===

OVERDUE (🔴 Do Today):
1. [Acme Corp] Send proposal to CFO (was due 11/10, now 2 days late)
2. [Beta Inc] Answer security questions (was due 11/11, now 1 day late)

DUE THIS WEEK (⚠️ Prioritize):
1. [Acme Corp] Send technical doc - Due 11/13
2. [Charlie Co] Schedule demo - Due 11/14
3. [Delta Systems] Build ROI model - Due 11/15

UPCOMING (🟢 On Radar):
1. [Echo Labs] Connect with customer reference - Due 11/20
2. [Foxtrot] Prepare business case - Due 11/22

=== WAITING ON CUSTOMERS ===

OVERDUE FROM THEM (🔴 Follow Up Today):
1. [Acme Corp] Sarah Martinez - Intro to CFO (was due 11/11, now 1 day late) → Follow up today
2. [Beta Inc] Tom Wilson - Send volume data (was due 11/10, now 2 days late) → Call him

DUE THIS WEEK FROM THEM (⚠️ Monitor):
1. [Acme Corp] Tom Chen - Review technical doc - Due 11/14
2. [Charlie Co] Lisa Rodriguez - Schedule with her team - Due 11/15

=== COMPLETED THIS WEEK (✅) ===
1. [Acme Corp] Sent technical doc ✅ (11/13)
2. [Delta Systems] Scheduled demo ✅ (11/12)
3. [Echo Labs] Sent proposal ✅ (11/11)
```

---

## Integration with CRM and Forecast Updates

### How Action Items Feed Weekly Forecast Notes

**Action Items This Week** → **"What's occurred in the last week"** section
**Action Items Next Week** → **"Next steps for the coming week"** section
**Incomplete Action Items** → **"Risks Remaining"** section

**Example**:
```
Weekly Note:

What's occurred in the last week:
- 11/13: ✅ Sent technical architecture doc to Tom Chen (Director Engineering) [Action item completed]
- 11/15: ✅ Technical deep dive with Tom's team - validated scalability [Action item completed]
- ⚠️ Sarah Martinez (VP Finance) intro to CFO James Wilson - delayed to next week [Action item NOT completed - flag]

Next steps for the coming week:
- 11/18: Sarah Martinez intro to James Wilson (CFO) - Sarah coordinating [Their action item]
- 11/19: Send formal proposal after CFO meeting - BA [Your action item]

Risks Remaining:
CFO introduction was supposed to happen 11/16 but delayed. Sarah said her calendar filled up. Rescheduled for 11/18. Monitoring to ensure it happens - if it slips again, may reach out to CFO directly.
```

---

## Pro Tips for Action Item Mastery

### Tip 1: Confirm Action Items at End of Call

**End every call with**:
```
"Let me recap our next steps to make sure I have this right:
- I'll send [X] by [date]
- You'll [Y] by [date]
- We'll reconvene on [date] for [purpose]

Does that sound right?"
```

**Why**: Ensures alignment and gets verbal commitment.

### Tip 2: Send Follow-Up Email with Action Items

**Within 24 hours of call, send email that includes**:
```
Next steps we discussed:
- [Date]: [Your action] - Me
- [Date]: [Their action] - [Their name (title)]
- [Date]: [Meeting] - [Duration]
```

**Why**: Written record holds both sides accountable.

### Tip 3: Set Reminders for Yourself

**For your action items**: Set reminder 1 day before deadline
**For their action items**: Set reminder for deadline day to check status

**Why**: Don't rely on memory. System ensures nothing falls through cracks.

### Tip 4: Use Dependencies to Prioritize

**If X blocks Y, do X first**:
- Proposal review (customer) → Blocks → EB meeting scheduling (you)
- Technical doc (you) → Blocks → Technical review (customer)

**Why**: Unblock critical path first.

### Tip 5: Celebrate Completion

**When customer completes action items, acknowledge**:
```
"Thanks for getting me that volume data so quickly, Sarah. I know you're busy and I really appreciate you prioritizing this."
```

**Why**: Positive reinforcement increases likelihood of future follow-through.

---

## Remember

**Action items are the lifeblood of deal momentum**. Without clear action items, deals stall. With clear action items tracked and completed, deals progress.

**Your job**:
1. Extract every commitment from every call
2. Assign owners and deadlines
3. Track completion
4. Follow up when things don't happen
5. Identify patterns (red flags or positive signals)

**Do this systematically, and your deals will move faster and your forecast will be more accurate.**
