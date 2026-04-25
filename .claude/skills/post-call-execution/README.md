# Post-Call Execution Assistant

## Overview

This skill is your **immediate post-call execution assistant** that transforms 20-30 minutes of post-call administrative work into 5 minutes of review-and-send. Designed for Account Executives who take 5-15 sales calls per week, it systematically extracts MEDDICC evidence, generates follow-up emails, creates CRM updates, drafts multi-threading outreach, and tracks action items.

## What This Skill Does

This skill transforms Claude into your personal post-call assistant, capable of:

1. **MEDDICC Extraction**: Systematically identifies evidence for all 7 letters with confidence levels
2. **Follow-Up Emails**: Generates ready-to-send follow-ups with proper formatting (titles, dates, specifics)
3. **CRM Updates**: Creates notes in exact forecast-ops format + MEDDICC field updates
4. **Multi-Threading**: Drafts 3-5 stakeholder emails to expand your reach
5. **Action Tracking**: Extracts your commitments, their commitments, with owners and dates
6. **Risk Flagging**: Identifies red flags, competitive threats, and deal risks
7. **Call Classification**: Recognizes call type and adjusts outputs accordingly

## Skill Contents

```
post-call-execution/
├── SKILL.md                          # Main skill file (comprehensive methodology)
├── README.md                         # This file
└── references/
    ├── email-templates.md           # 25+ email templates for every scenario
    ├── meddicc-extraction-guide.md  # How to extract evidence from conversations
    └── action-tracking.md           # Commitment tracking and follow-up strategy
```

## How to Use This Skill

### Installation

1. Copy the entire `post-call-execution` directory to your Claude Code skills folder
2. Restart Claude Code or reload the skills
3. The skill will be automatically discovered and loaded

### When to Use

**IMMEDIATELY after ANY sales call**:
- Discovery calls
- Demo calls
- Technical deep dives
- Executive briefings
- Pricing/negotiation discussions
- Legal/procurement calls
- Security review discussions
- POV check-ins
- Champion coaching calls

**Timing**: As soon as the call ends. Fresh context = better outputs.

**Frequency**: 5-15 times per week (once after every call)

### Basic Usage

Invoke the skill immediately after a call and provide whatever data you have:

**Minimum Required**:
```
Using the post-call-execution skill, help me execute on the call I just finished.

Account: Acme Corp
Call Type: Discovery
Attendees: Sarah Martinez (VP Finance), Tom Chen (Director Engineering)
Key Points:
- They have $2M annual revenue leakage from billing errors
- Need to scale from 2M to 10M events/day by Q1
- Also evaluating Stripe
- Want technical deep dive next week, then CFO intro
```

**Ideal (Full Transcript)**:
```
Using the post-call-execution skill, process this call.

Account: Acme Corp
Call Type: Discovery
Gong Transcript: [paste full transcript]
```

**Good Middle Ground** (Granola Notes):
```
Using the post-call-execution skill, process this call.

Account: Acme Corp
Here are my Granola notes: [paste notes]
```

---

## What Data to Provide

### Minimum Data (Works but limited)

- **Account name**
- **Call type** (Discovery, Demo, Technical, Executive, etc.)
- **Attendees** (Names + titles if you have them)
- **Key points** (Bullet list of important moments)

### Good Data (Better outputs)

- Everything from minimum PLUS:
- **Call objective**: What was this call meant to accomplish?
- **Outcome**: Did you achieve it?
- **Specific quotes** or moments you remember
- **Questions asked** by customer
- **Commitments made** by both sides

### Ideal Data (Best outputs)

- **Gong transcript** (full or key excerpts)
- **Granola notes** (if you use it)
- **Current deal context** (stage, existing MEDDICC status, prior activities)
- **Deal objectives** (what you're trying to accomplish overall)

---

## What You Get Back

For every call, expect these outputs:

### 1. Call Summary
- Call type classification
- Attendees with titles
- Objective and outcome

### 2. MEDDICC Evidence Extracted
- All 7 letters (Metrics, Economic Buyer, Decision Criteria, Decision Process, Pain, Champion, Competition)
- Quotes where available
- Confidence levels (Strong/Moderate/Weak/Not Discussed)
- Gaps identified for next call

### 3. Follow-Up Email (Ready to Send)
- Properly formatted with titles
- References specific discussion points
- Includes dates and owners for next steps
- Provides value (answers questions, shares resources)

### 4. Multi-Threading Emails (3-5 Stakeholders)
- Identifies who to CC based on call
- Draft emails ready to send
- Rationale for each stakeholder

### 5. CRM Update Fields (Copy/Paste Ready)
- Weekly note in forecast-ops format
- MEDDICC field updates
- Next steps with dates and owners
- Stage recommendation if progression happened

### 6. Action Items Tracker
- Your action items with deadlines
- Their action items with owners and deadlines
- Dependencies (what blocks what)
- Follow-up triggers (when to chase if not done)

### 7. Red Flags & Risks
- Critical risks (must address immediately)
- Moderate risks (monitor closely)
- Positive signals (momentum indicators)
- Competitive intel
- Objections raised

---

## Example Workflow (5 Minutes Total)

**Minute 0**: Call ends

**Minute 1**: Invoke skill with data
```
Using the post-call-execution skill, process my call with Acme Corp.
[Provide: Gong link or Granola notes or bullet points]
```

**Minute 2-3**: Claude processes and generates all outputs

**Minute 4**: You review outputs
- Read follow-up email (90% ready, maybe tweak one line)
- Scan MEDDICC extraction (looks good)
- Check action items (all captured)

**Minute 5**: Execute
- Send follow-up email ✅
- Send multi-threading emails ✅
- Copy/paste CRM note into Salesforce ✅
- Update MEDDICC fields ✅
- Set reminders for action items ✅

**Done**: Total time ~5 minutes vs. 20-30 minutes manually.

---

## Call Type Examples

### Discovery Call
**You Provide**:
```
Discovery call with Acme Corp - Sarah (VP Finance) and Tom (Dir Eng).
Key points: $2M revenue leakage, need to scale 2M→10M events/day by Q1, evaluating Stripe.
Want technical deep dive next week.
```

**You Get Back**:
- MEDDICC extraction (Pain = $2M, Metrics = scale to 10M, Competition = Stripe)
- Follow-up email thanking them + proposing technical deep dive date
- Multi-threading emails to CFO (skip-level) and CTO (if mentioned)
- Action items: Send tech doc, schedule deep dive
- Next call focus: Quantify more metrics, identify EB, map decision process

---

### Executive Briefing (with EB)
**You Provide**:
```
Exec briefing with Acme Corp CFO James Wilson.
He approved $250K budget, timeline is 12/19 close, needs security review and legal.
Positive reaction to ROI ($2M savings).
```

**You Get Back**:
- MEDDICC: EB engaged (Strong), Budget confirmed (Strong), Decision Process mapped
- Follow-up email thanking CFO + recapping ROI + next steps (security, legal)
- Multi-threading emails to team members working with you (Sarah, Tom)
- Action items: Schedule security review, send formal proposal, coordinate legal
- Stage recommendation: Move to S3 or S4 (EB engaged)

---

### Technical Deep Dive
**You Provide**:
```
Technical deep dive with Acme Corp - Tom (Dir Eng) and his infra team.
They validated we can handle 10M+ events/day. No technical blockers.
Tom is our champion - committed to presenting to CFO next week.
```

**You Get Back**:
- MEDDICC: Champion Strong (Tom), Technical validation complete, Metrics confirmed
- Follow-up email recapping technical wins + offering customer reference
- Multi-threading email to Sarah (Finance) about technical success
- Action items: Send POV plan, schedule POV kickoff
- Risk assessment: Competition status unclear - probe on next call

---

### Pricing/Negotiation Call
**You Provide**:
```
Pricing call with Acme CFO James Wilson.
He said $250K is "higher than expected" but sees the ROI.
Wants to discuss payment terms (annual vs. quarterly).
```

**You Get Back**:
- MEDDICC: Price objection noted, need to address
- Follow-up email addressing price objection with TCO model
- Action items: Send revised proposal with payment terms options
- Risk: Price sensitivity - need to justify premium positioning
- Next call focus: ROI justification, flexible payment terms

---

## Integration with Other Skills

### With `weekly-forecast-ops` Skill

**Post-call execution feeds forecast ops**:
- Every call → Generates CRM note in forecast-ops format
- MEDDICC updated systematically
- Action items feed "Next steps for the coming week"
- Risks feed "Risks Remaining" section

**Workflow**:
1. **Mon-Fri**: Use post-call-execution after every call
2. **Tuesday morning**: Use weekly-forecast-ops to compile all into weekly update

---

### With `metronome-gtm-strategist` Skill

**Post-call identifies gaps, GTM strategist helps close them**:
- Post-call: "MEDDICC gap - no EB access"
- GTM strategist: "How to get EB meeting through champion"

**Workflow**:
1. Use post-call-execution: Identifies gap or objection
2. Use GTM strategist: Provides strategy to close gap

---

### With `weekly-battlefield-briefing` Skill

**Briefing prioritizes deals, post-call tracks execution**:
- Briefing: "Acme Corp - priority action: engage EB this week"
- Post-call (after EB call): "EB engaged, budget approved, moving forward"

---

## Common Use Cases

### Use Case 1: Standard Discovery Call

**Scenario**: You just finished a 45-min discovery call. Customer expressed pain, you explored fit, proposed next steps.

**What to Provide**:
- Call type: Discovery
- Attendees
- Pain points discussed
- Next steps agreed

**What You Get**:
- MEDDICC extraction (likely Pain and Metrics will be Strong, EB and Champion might be Weak/Not Discussed)
- Follow-up email recapping pain + proposing demo/technical deep dive
- Action items: Schedule next meeting, send materials
- Gaps to fill: Identify EB, map decision process

---

### Use Case 2: Call with Economic Buyer

**Scenario**: You finally got a meeting with the CFO (Economic Buyer). This is critical.

**What to Provide**:
- Call type: Executive Briefing
- EB name and title
- Budget discussion
- Timeline discussion
- Their concerns or questions

**What You Get**:
- MEDDICC: EB engaged (Strong), Budget signals, Decision Process clarity
- Follow-up email tailored to C-level (business value focus, concise, ROI)
- Multi-threading emails to your champion (thank them for intro) and other stakeholders
- Action items: Likely move to proposal, legal, security stages
- Stage recommendation: Likely S3 or S4

---

### Use Case 3: Champion Coaching Call (Off the Record)

**Scenario**: Your champion calls to give you intel on internal dynamics, competitive landscape, how to position to EB.

**What to Provide**:
- Call type: Champion Coaching
- Champion name and title
- Intel they shared
- Their advice on how to proceed

**What You Get**:
- MEDDICC: Champion Strength assessment (are they really strong?), Competitive intel, Decision Process coaching
- Follow-up email thanking them for guidance
- Action items: Adjust strategy based on their coaching
- Risk assessment: Are there internal obstacles they revealed?

---

### Use Case 4: Technical Call That Didn't Go Well

**Scenario**: Technical deep dive where customer raised concerns about integration complexity or scalability.

**What to Provide**:
- Call type: Technical Deep Dive
- Attendees
- Concerns raised
- Your responses (if any)

**What You Get**:
- MEDDICC: Technical concerns flagged, gaps identified
- Follow-up email addressing concerns (or committing to get answers)
- Action items: Bring in technical specialist, provide additional documentation, schedule follow-up
- Risk assessment: How serious are the concerns? Deal-breakers or solvable?

---

## Tips for Maximum Impact

### Tip 1: Use Immediately After Every Call

**Why**: Fresh context = better extraction. Details fade fast.

**How**: Make it a habit. Call ends → Open Claude → Process call (2 min) → Review outputs (3 min) → Send (5 min total).

---

### Tip 2: Provide Good Data

**Better input = Better output**

**Hierarchy**:
1. **Best**: Full Gong transcript
2. **Good**: Granola notes or detailed bullet points
3. **Acceptable**: High-level summary with key moments
4. **Minimum**: Call type + attendees + outcome

---

### Tip 3: Review Before Sending

**Don't blindly send**. The skill generates 90% ready outputs, but you should:
- Tweak tone if needed (more/less formal)
- Add context the skill doesn't have
- Verify dates and names are correct
- Adjust based on your judgment

**It's a thought partner, not a replacement for your judgment.**

---

### Tip 4: Track Patterns Over Time

**Use this skill for every call** and you'll start to notice patterns:
- "I never complete my action items on time" → Adjust your commitments
- "Customers always ghost after I send proposals" → Change follow-up strategy
- "My MEDDICC is weak on Decision Process" → Focus discovery questions there

**Data over time = insights that make you better.**

---

### Tip 5: Integrate with Your CRM Workflow

**Ideal Flow**:
1. Call ends → Use skill → Get CRM note
2. Copy/paste note into Salesforce immediately
3. Update MEDDICC fields immediately
4. Send follow-up emails same day
5. Tuesday: Use forecast-ops to compile into weekly update

**Result**: CRM is always current, forecast is always accurate.

---

## Time Savings Calculator

### Current Manual Process (20-30 min per call)

- Write CRM notes: 5-7 min
- Update MEDDICC fields: 3-5 min
- Draft follow-up email: 5-7 min
- Identify action items: 2-3 min
- Think about multi-threading: 3-5 min
- Total: **20-30 minutes**

### With This Skill (5 min per call)

- Provide data to skill: 1 min
- Review outputs: 2-3 min
- Send emails + update CRM: 1-2 min
- Total: **~5 minutes**

### Weekly Savings

- 10 calls/week × 20 min saved = **200 minutes saved = 3.3 hours**
- 50 calls/month × 20 min saved = **1,000 minutes = 16.7 hours**

**That's 2+ full work days per month** you get back to actually sell.

---

## Troubleshooting

### "I don't have Gong transcripts"

**No problem**. Use Granola, or just provide bullet points of key moments. The skill works with whatever you have.

---

### "The email draft is too formal/informal"

**Adjust the tone**. Say: "Make this email more casual" or "Make it more formal."

---

### "The skill missed something important from the call"

**Add it manually**. The skill does its best with the data provided, but you know the call better. Edit as needed.

---

### "I had 3 calls in a row and don't have time to process each"

**Batch them**. At end of day, process all 3 at once. Less ideal than immediate, but better than nothing.

---

### "The MEDDICC extraction shows 'Weak' on everything"

**That's useful feedback**. It means your discovery wasn't deep enough. Use GTM strategist skill for better discovery questions next time.

---

## Success Metrics

You're using this skill successfully when:

1. ✅ You process every call within 24 hours (ideally same day)
2. ✅ Your CRM is always up-to-date (no "I'll update it later")
3. ✅ You send follow-ups same day (not 3 days later)
4. ✅ You multi-thread systematically (not just when you remember)
5. ✅ You track action items and follow up proactively
6. ✅ Your MEDDICC is stronger (evidence-based, not guessing)
7. ✅ You're saving 15+ hours per month on admin work

---

## Advanced Usage

### Batch Processing Multiple Calls

```
Process my 3 calls from today:

Call 1 - Acme Corp Discovery: [data]
Call 2 - Beta Inc Demo: [data]
Call 3 - Charlie Co Exec Briefing: [data]

For each, provide: MEDDICC extraction, follow-up email, action items.
```

---

### Focus on Specific Output

```
I just had a call with Acme Corp. I already wrote my CRM note, but I need help with:
1. Follow-up email
2. Multi-threading email to their CFO

Here's what happened: [data]
```

---

### Competitive Deep Dive

```
I had a call where they mentioned Stripe is the front-runner. Help me:
1. Extract all competitive intel from the call
2. Draft a follow-up email addressing how we differentiate
3. Identify what I need to do to overcome Stripe's position

Here's the transcript: [data]
```

---

## Quick Start Checklist

Ready to use this skill? Here's your checklist:

- [ ] Skill installed in Claude Code skills folder
- [ ] Understand when to use it (immediately after every call)
- [ ] Know what data to provide (minimum: call type + attendees + key points)
- [ ] Workflow ready (call ends → invoke skill → review → send → update CRM)
- [ ] Integrated with forecast-ops (post-call feeds Tuesday updates)

**First Time Using?** Start with 1-2 calls to get comfortable. Then make it a habit for every call.

---

## What This Skill DOESN'T Do

- ❌ **Replace good selling**: It helps with execution, not strategy
- ❌ **Make up information**: If you don't provide data, it won't invent it
- ❌ **Automatically send emails**: You still review and send
- ❌ **Automatically update CRM**: You still copy/paste (but it's ready for you)
- ❌ **Attend the call for you**: You still need to have great discovery conversations

---

## Version History

- **v1.0** (Current): Initial release
  - MEDDICC extraction with confidence levels
  - Follow-up email generation
  - Multi-threading strategy
  - CRM update generation (forecast-ops format)
  - Action item tracking
  - Red flag identification
  - Call type recognition

---

## Support & Feedback

This skill was created based on:
- Real-world post-call workflows of top-performing AEs
- MEDDICC qualification methodology
- Best practices for follow-up and multi-threading
- Integration with forecast-ops standards

For questions or improvements:
- Review the reference materials in `/references`
- Customize email templates to your style
- Adapt to your company's specific requirements

---

**From 20-30 minutes of post-call work to 5 minutes of review-and-send.**

**More time selling. Less time on admin. Better CRM hygiene. Stronger forecasts.**

**Let's go!** 🚀
