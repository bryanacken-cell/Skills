# MEDDICC Extraction Guide

## How to Extract MEDDICC Evidence from Conversations

This guide helps you systematically identify and extract MEDDICC evidence from sales calls, even when it's not explicitly stated.

---

## Extraction Methodology

### Three Levels of Evidence

**1. EXPLICIT (Strongest)**:
- Customer directly states it
- Clear, quantified, specific
- Example: "We need to reduce billing errors from 5% to under 1%"

**2. IMPLIED (Moderate)**:
- Customer hints at it or partially mentions
- Needs some interpretation
- Example: "Billing is really painful for us" (implies pain but not quantified)

**3. INFERRED (Weakest)**:
- You're making an educated guess based on context
- Not confirmed by customer
- Example: "They mentioned CFO in passing, so CFO is probably EB"

### Confidence Levels for Reporting

When extracting MEDDICC evidence, always assign confidence:

- **STRONG**: Explicit statement with details, confirmed multiple times
- **MODERATE**: Implied or partially stated, needs validation
- **WEAK**: Inferred or assumed, definitely needs confirmation
- **NOT DISCUSSED**: Didn't come up at all

---

## M - Metrics

### What You're Looking For

**Quantifiable outcomes that will improve with your solution**

**Explicit Examples**:
- "We need to reduce billing errors from 5% to under 1%"
- "We're losing $2M annually due to revenue leakage"
- "We want to save 12 months of engineering time"
- "Need to increase revenue per customer by 15%"
- "Must handle 10M events/day by Q1"

**Implied Examples**:
- "Billing is costing us a lot" → Probe: "How much approximately?"
- "This would save us significant time" → Probe: "Can you quantify that?"
- "We need to be more efficient" → Probe: "What does efficiency mean in terms of metrics?"

### Key Phrases to Listen For

- "We're trying to achieve..."
- "Our goal is to reduce/increase..."
- "We measure success by..."
- "We need to hit X% improvement"
- "This costs us $X annually"
- "We're losing X per month"
- "Our target is..."

### What to Extract

1. **The metric**: What are they trying to improve?
2. **Current state**: What's the baseline?
3. **Target state**: What's the goal?
4. **Timeframe**: By when?
5. **Business impact**: What happens if they achieve it (or don't)?

### Confidence Assessment

**STRONG**:
```
Quote: "We're losing about $2 million a year due to billing errors, and we need to get that under $200K"
Confidence: STRONG
- Quantified current state ($2M)
- Quantified target state (<$200K)
- Clear metric (revenue leakage)
```

**MODERATE**:
```
Quote: "Billing errors are costing us a lot - probably millions"
Confidence: MODERATE
- Direction is clear (reduce errors, save money)
- Quantification is rough ("millions")
- Needs validation in next call
```

**WEAK**:
```
Quote: "We want to be more efficient"
Confidence: WEAK
- Vague goal (efficiency)
- Not quantified
- Not specific to measurable outcome
Note: Need to probe for specific metrics in next call
```

---

## E - Economic Buyer

### What You're Looking For

**Person with budget authority who can sign the deal**

**Explicit Examples**:
- "I have the budget for this"
- "I can approve up to $500K"
- "I'm the one who signs the contract"
- "This comes out of my budget"

**Implied Examples**:
- "I'll need to get my CFO's approval" → CFO is likely EB
- "This needs to go through our VP" → VP might be EB
- "Budget was allocated by [Person]" → That person is likely EB

### Key Phrases to Listen For

- "I have the budget"
- "I can approve this"
- "My [boss/CFO/VP] will need to sign off"
- "I control this spend"
- "Budget comes from [person/department]"
- "Final approval rests with..."

### What to Extract

1. **Name and title**: Who is the EB?
2. **Budget authority level**: Can they approve the full amount?
3. **Access**: Have you met them?
4. **Engagement**: Are they actively involved?
5. **Approval signals**: Have they indicated willingness to buy?

### Confidence Assessment

**STRONG**:
```
Quote: "I'm James Wilson, CFO. I've allocated $500K for this initiative and can approve up to $1M on my own."
Confidence: STRONG
- Name and title confirmed (James Wilson, CFO)
- Budget authority confirmed ($500K allocated, can approve $1M)
- Direct statement
- Already engaged (on the call)
```

**MODERATE**:
```
Quote: "My CFO, James Wilson, has the final say, but he trusts my recommendation"
Confidence: MODERATE
- EB identified (James Wilson, CFO)
- Haven't met them yet
- Champion has influence, which is positive
- Need to get meeting with EB
```

**WEAK**:
```
Quote: "I'll need to check with my boss about budget"
Confidence: WEAK
- EB not identified by name
- Title/level unknown
- No engagement yet
- Need to ask: "Who's your boss? Can you introduce me?"
```

---

## D - Decision Criteria

### What You're Looking For

**How they will evaluate solutions; their scorecard**

**Explicit Examples**:
- "We're evaluating on: technical scalability (40%), price (30%), support (20%), security (10%)"
- "Must-haves are: SOC2, 99.9% SLA, API-first, usage-based billing"
- "We're scoring vendors on technical fit, cost, and implementation timeline"

**Implied Examples**:
- "Technical scalability is really important" → One criterion, but what else?
- "We care about price and quality" → Common criteria, but how weighted?

### Key Phrases to Listen For

- "We're evaluating based on..."
- "The most important factor is..."
- "We need X, Y, and Z capabilities"
- "Our requirements are..."
- "We're scoring vendors on..."
- "Must-haves vs. nice-to-haves..."
- "Deal-breakers for us are..."

### What to Extract

1. **Criteria list**: What factors matter?
2. **Weighting**: Which are most important?
3. **Must-haves**: What's non-negotiable?
4. **Your position**: How are you scored on each?
5. **Competition position**: How are they scored?

### Confidence Assessment

**STRONG**:
```
Quote: "We're scoring on three criteria: 1) Technical scalability - can it handle 10M events/day (most important), 2) Implementation timeline - need it live in 6 weeks, 3) Price - need to stay under $300K annually. You're strong on 1 and 2, Stripe is cheaper but can't scale."
Confidence: STRONG
- Clear criteria (scalability, timeline, price)
- Weighting indicated (scalability most important)
- Your position vs. competitor
- Specific thresholds (10M events, 6 weeks, $300K)
```

**MODERATE**:
```
Quote: "Technical fit and price are the two big factors for us"
Confidence: MODERATE
- Two criteria identified
- No specific weighting or thresholds
- Haven't shared scoring
- Need to probe: "How are you scoring technical fit? What's your budget range?"
```

**WEAK**:
```
Quote: "We'll know the right solution when we see it"
Confidence: WEAK
- No criteria defined
- Subjective evaluation
- Red flag: might be "bake-off" without clear process
- Need to help them define criteria (and insert your unique strengths)
```

---

## D - Decision Process

### What You're Looking For

**Steps from today to signature, timeline, approvers**

**Explicit Examples**:
- "Here's our process: 1) Technical validation (2 weeks), 2) Business case approval by CFO (1 week), 3) Security review (2 weeks), 4) Legal review (1 week), 5) Procurement (1 week), 6) Signature. That puts us at early December."
- "Next steps are: demo next week, then introduce you to our VP, then we'll need a POV, then legal review."

**Implied Examples**:
- "We need to validate this technically, then get budget approval, then legal" → General process, but no dates
- "Typical for us is 60-90 days from first call to signature" → Timeline but not specific steps

### Key Phrases to Listen For

- "Here's our timeline..."
- "We need to complete X by Y date"
- "Next steps are..."
- "After this, we'll need to..."
- "Our process typically takes..."
- "Legal review takes about X weeks"
- "Who needs to approve..."
- "We need to get this through..."

### What to Extract

1. **Steps**: What are the milestones from here to close?
2. **Timeline**: When does each step happen?
3. **Approvers**: Who needs to say yes at each stage?
4. **Blockers**: What could slow it down?
5. **Target close date**: When do they want to sign?

### Confidence Assessment

**STRONG**:
```
Quote: "Here's how this will go: 11/15 - Technical deep dive with Engineering (Tom Chen leading). 11/20 - If that goes well, I'll introduce you to our CFO James Wilson for business case review. 11/25 - Security review kickoff (usually 2 weeks, so done by 12/9). 12/10 - Legal/procurement (1 week). 12/19 - Signature target."
Confidence: STRONG
- Specific steps with dates
- Named approvers (Tom Chen, James Wilson)
- Duration estimates (2 weeks, 1 week)
- Target signature date
- Clear path to close
```

**MODERATE**:
```
Quote: "We'll need to do a POV, get CFO approval, then legal review. Probably takes 6-8 weeks total."
Confidence: MODERATE
- High-level steps identified
- Rough timeline (6-8 weeks)
- EB identified (CFO)
- No specific dates
- Need to build Mutual Action Plan with dates
```

**WEAK**:
```
Quote: "We'll review internally and get back to you on next steps"
Confidence: WEAK
- No process defined
- No timeline
- No identified approvers
- Red flag: deal might not be real priority
- Need to push for specifics
```

---

## I - Identify Pain

### What You're Looking For

**Specific problem they're solving and its business impact**

**Explicit Examples**:
- "Manual billing process causes 5% error rate, resulting in $2M annual revenue leakage and 200 hours/month ops overhead"
- "Current system can't scale beyond 1M events/day, blocking our launch of new usage-based products"
- "Engineering team spending 60% of time on billing instead of core product, slowing our roadmap by 6 months"

**Implied Examples**:
- "Billing is really painful" → What specifically? How painful?
- "We need to move faster" → Faster on what? Cost of not being fast?

### Key Phrases to Listen For

- "We're struggling with..."
- "Our current system can't..."
- "This is causing us to..."
- "We're losing X because of Y"
- "The problem is..."
- "If we don't solve this..."
- "This costs us..."
- "We're blocked by..."

### What to Extract

1. **The problem**: What's broken?
2. **Business impact**: How does it affect revenue, cost, or risk?
3. **Quantified**: How much does it cost them ($ or time)?
4. **Implication**: What happens if they don't solve it?
5. **Urgency**: How badly does it hurt?

### Confidence Assessment

**STRONG**:
```
Quote: "Our manual billing process causes a 5% error rate. That translates to about $2 million in annual revenue leakage - money we should have collected but didn't. On top of that, our finance team spends 200 hours a month reconciling errors instead of doing strategic work. If we don't fix this before our Q1 product launch, we're going to compound the problem."
Confidence: STRONG
- Specific problem (manual process, errors)
- Quantified impact ($2M revenue, 200 hrs/month)
- Multiple pain points (revenue + ops overhead)
- Clear implication (compounds at Q1 launch)
- Urgency implied (Q1 deadline)
```

**MODERATE**:
```
Quote: "Our billing process is really manual and causes a lot of errors. It's costing us money and our finance team is overwhelmed."
Confidence: MODERATE
- Problem identified (manual, errors)
- Direction clear (costs money, team overwhelmed)
- Not quantified
- Need to probe: "How much approximately?" "How many errors/month?"
```

**WEAK**:
```
Quote: "We're just exploring ways to improve our billing"
Confidence: WEAK
- No specific pain articulated
- "Exploring" suggests low urgency
- Red flag: might not be a real deal (no pain = no pipeline)
- Need to probe for pain or disqualify
```

---

## C - Champion

### What You're Looking For

**Internal advocate who will sell for you and provide intel**

**Explicit Examples**:
- "I'm going to champion this internally - I believe in this solution"
- "Let me set up meetings for you with the key stakeholders"
- "Here's what you need to know about how decisions work here..."
- "I'll present this to the exec team next week"

**Implied Examples**:
- "This would really help my team" → Interested, but will they advocate?
- "I like what I see" → Positive, but not commitment to champion

### Key Phrases to Listen For

- "I'll champion this internally"
- "Let me introduce you to..."
- "I can help you navigate..."
- "Here's what you need to know about our org..."
- "I'll present this to..."
- "Let me talk to [EB/key stakeholder]..."
- "I'm excited about this"
- "This solves a major problem for me personally"

### What to Extract

1. **Name and title**: Who is the champion?
2. **Influence level**: Do they have power in the org?
3. **Willingness to advocate**: Will they sell for you internally?
4. **Intel sharing**: Do they provide inside information?
5. **Personal motivation**: Why do they want this to happen?

### Champion Test Questions (from the call)

1. **Will they introduce you to EB?**
   - Yes = Good sign
   - Hesitates = Weak champion

2. **Will they share internal obstacles?**
   - Yes, specific details = Coaching you
   - Vague or none = Not plugged in

3. **Will they present your solution to the team?**
   - Yes = Willing to advocate
   - No = Won't sell for you

4. **Why does this matter to them personally?**
   - Clear personal win = Motivated
   - No skin in game = Not a champion

### Confidence Assessment

**STRONG**:
```
Quote: "I love this solution. This solves a huge problem for my team - we've been struggling with this for months and it's made me look bad to my CFO. I'm going to present this to our exec team next week and strongly recommend we move forward. I'll also introduce you to our CFO James - I'll set that up for next week. And let me give you some context on how to position this with him..."
Confidence: STRONG
- Explicit advocacy ("strongly recommend")
- Personal motivation (makes them look good)
- Willing to introduce to EB (action committed)
- Providing intel (how to position to CFO)
- Taking ownership of internal selling
```

**MODERATE**:
```
Quote: "I really like this and I think it could work for us. I'll need to talk to my team and my boss to get their input, but I'm supportive."
Confidence: MODERATE
- Positive sentiment ("really like")
- Not explicit advocacy yet
- Needs team/boss buy-in (not sure of influence level)
- Hasn't committed to introducing EB
- Need to strengthen relationship
```

**WEAK**:
```
Quote: "This looks interesting. I'll pass it along to my team and see what they think."
Confidence: WEAK
- Passive language ("pass it along")
- Not taking ownership
- "See what they think" = not advocating
- Red flag: might be trying to get rid of you politely
- Need to find a stronger champion
```

---

## C - Competition

### What You're Looking For

**Who else they're evaluating and your position vs. them**

**Explicit Examples**:
- "We're evaluating Metronome, Stripe Billing, and Zuora"
- "You're up against Stripe - they're cheaper but you have better technical capabilities"
- "We're comparing you against building in-house"

**Implied Examples**:
- "We're looking at a few options" → Who specifically?
- "How do you compare to Stripe?" → Implies Stripe is in the mix

### Key Phrases to Listen For

- "We're also looking at..."
- "How do you compare to..."
- "We've used X before"
- "We're considering building in-house"
- "Who are your main competitors?"
- "What makes you different from..."
- "We've heard good things about [Competitor]"

### What to Extract

1. **Who**: Which competitors specifically?
2. **Status**: How far along are they with each?
3. **Positioning**: How are you positioned vs. them?
4. **Preference**: Do they have a leader or preference?
5. **Differentiation**: What matters in the comparison?

### Confidence Assessment

**STRONG**:
```
Quote: "We're evaluating three options: Metronome, Stripe Billing, and building in-house. Stripe is cheaper but can't handle our scale requirements - Tom confirmed they maxed out at 2M events/day in testing. In-house would take our team 12 months we don't have. You're the front-runner on technical capabilities and timeline. Price is the only question mark."
Confidence: STRONG
- All competitors named (Stripe, build)
- Status clear (Stripe tested and failed, build is too slow)
- Your position clear (front-runner)
- Objection clear (price)
- Strong competitive position
```

**MODERATE**:
```
Quote: "We're also looking at Stripe Billing. We haven't decided yet."
Confidence: MODERATE
- One competitor identified (Stripe)
- No status on evaluation
- No positioning (who's ahead?)
- Need to probe: "Where are you in the process with them? What do you like about their solution?"
```

**WEAK**:
```
Quote: "We're looking at several options" or "Just you for now"
Confidence: WEAK
- No specific competitors named
- If "just you" → Likely not true, be skeptical
- Need to probe: "Who else is on your radar? We're used to competing against Stripe, Zuora, Orb, and build-in-house - which of those are you considering?"
```

---

## Common MEDDICC Extraction Mistakes

### Mistake 1: Accepting Vague Answers

**Wrong**:
```
Customer: "This would save us time"
You: Great! → Note: "They want to save time"
```

**Right**:
```
Customer: "This would save us time"
You: "Roughly how much time are we talking? Hours per week? Engineer-months of work?"
Customer: "Probably 20 hours a week of manual work"
You: → Note: "Save 20 hrs/week manual work (~1,000 hrs/year = $80K value)"
```

### Mistake 2: Assuming EB Without Confirmation

**Wrong**:
```
Customer: "I'll need my boss's approval"
You: → Note: "EB is their boss"
```

**Right**:
```
Customer: "I'll need my boss's approval"
You: "That makes sense. Who's your boss? Would it make sense for me to meet them?"
Customer: "That's Sarah Martinez, our VP Finance"
You: → Note: "EB is likely Sarah Martinez (VP Finance). Need introduction."
```

### Mistake 3: Not Capturing Quotes

**Wrong**:
```
Note: "They have a pain with billing"
```

**Right**:
```
Note: "Pain identified - billing errors causing revenue leakage"
Quote: "We're losing about $2 million a year due to billing errors" - Sarah Martinez (VP Finance)
Confidence: STRONG
```

### Mistake 4: Confusing Contact with Champion

**Wrong**:
```
Customer: "I like your product"
You: → Note: "Strong champion identified"
```

**Right**:
```
Customer: "I like your product"
You: "That's great. Would you be willing to introduce me to your CFO and share your positive feedback internally?"
Customer: "Sure, I can do that"
You: → Note: "Champion identified - willing to introduce to CFO. Strength: MODERATE (need to see if they actually do it)"
```

---

## Extraction Template for Each Call

Use this template to systematically extract MEDDICC from every call:

```
=== MEDDICC EXTRACTION ===

M - METRICS:
What quantifiable outcomes were mentioned?
Quote: "[exact quote]"
Current state: [baseline]
Target state: [goal]
Timeframe: [when]
Confidence: STRONG / MODERATE / WEAK / NOT DISCUSSED

E - ECONOMIC BUYER:
Who has budget authority?
Name & Title: [if identified]
Budget signals: [what they said about budget/approval]
Access: [Have we met them? Yes/No]
Quote: "[exact quote]"
Confidence: STRONG / MODERATE / WEAK / NOT DISCUSSED

D - DECISION CRITERIA:
How are they evaluating solutions?
Criteria identified: [list]
Weighting/priority: [if known]
Our position: [how we score]
Quote: "[exact quote]"
Confidence: STRONG / MODERATE / WEAK / NOT DISCUSSED

D - DECISION PROCESS:
What are the steps to signature?
Steps: [list with approvers]
Timeline: [dates if available]
Target close: [when do they want to sign]
Quote: "[exact quote]"
Confidence: STRONG / MODERATE / WEAK / NOT DISCUSSED

I - IDENTIFY PAIN:
What problem are they solving?
Pain: [specific problem]
Impact: [revenue, cost, risk]
Quantified: [$ or time]
Implication: [what if they don't solve it]
Quote: "[exact quote]"
Confidence: STRONG / MODERATE / WEAK / NOT DISCUSSED

C - CHAMPION:
Who's advocating internally?
Name & Title: [if identified]
Advocacy strength: [will they sell for us?]
Intel sharing: [are they coaching us?]
Personal motivation: [why do they care?]
Quote: "[exact quote]"
Confidence: STRONG / MODERATE / WEAK / NOT DISCUSSED

C - COMPETITION:
Who else are they evaluating?
Competitors: [list]
Status with each: [how far along]
Our position: [leader, tied, behind?]
Differentiation: [what matters in comparison]
Quote: "[exact quote]"
Confidence: STRONG / MODERATE / WEAK / NOT DISCUSSED

=== GAPS IDENTIFIED ===
[List anything missing that needs to be filled in next call]
```

---

**Remember**: MEDDICC is not a checkbox exercise. It's about understanding the deal deeply enough to forecast accurately. Strong MEDDICC = high close rate. Weak MEDDICC = risky forecast.
