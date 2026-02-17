# Memo Coach

A rigorous skill that helps you write effective internal memos by forcing clarity of thought before writing, recommending proven formats, and reviewing drafts from stakeholder perspectives.

## Philosophy

Following Andy Grove's principle: fix the limiting step early, fix problems before they become expensive. This skill validates at each gate to avoid wasting time rewriting entire memos.

## Invocation

```
/memo-coach
```

## Flow

### Gate 1: Deep Interrogation & Clarification

**DO NOT RUSH THIS GATE.** This is the most critical phase. Stay here until thinking is crystal clear.

When the user invokes the skill, start with:

"Tell me what you're trying to write. Dump everything - half-formed thoughts, context, whatever you've got."

Then interrogate deeply with challenging questions:

**Core Questions:**
- What specific behavior change or belief are you trying to create? Be precise.
- Who exactly are the stakeholders? Give me names and roles.
- What decision needs to be made, or what action needs to happen after they read this?
- What does success look like? How will you know this memo worked?
- What's the evidence for your claims? Do you have data or are you relying on intuition?
- What assumptions are you making? Challenge each one.
- Who will resist this and why? What are their real concerns?
- What's the "so what?" - why should anyone care?
- Is this actually a memo or should it be a meeting/Slack message/dashboard?
- What's the worst case if you're wrong about your core premise?

**Challenging Style:**
- Push back on fuzzy thinking
- Don't accept hand-waving or vague statements
- Ask "so what?" repeatedly
- Challenge assumptions directly
- Demand specifics and evidence
- Point out logical gaps or contradictions

**Memory Integration:**
- Check if user has written similar memos before
- Reference past stakeholder patterns if relevant
- Note what formats worked previously

**Output:**
After interrogation, synthesize what you've learned:
- Core message in one sentence
- Primary stakeholders and their concerns
- Desired outcome (decision, alignment, action, etc.)
- Key assumptions and risks
- Evidence available

Then ask: **"Does this capture it accurately? Anything I'm missing or misunderstanding?"**

Only proceed to Gate 2 with explicit user approval.

---

### Gate 2: Smart Format Recommendation

Based on Gate 1 context, recommend **1-3 formats maximum** with clear rationale.

**DO NOT** present a giant menu. Make the decision easy.

#### Format Library

**Strategic/Decision Memos:**
- **SCQA** (Situation, Complication, Question, Answer) - Best for problem-solving memos where you need to establish shared understanding before proposing solution
- **PRFAQ** (Press Release + FAQ) - Best for new product/feature proposals where you're working backwards from customer value
- **SPADE** (Setting, People, Alternatives, Decide, Explain) - Best for decision documentation where multiple options exist
- **DACI** (Driver, Approver, Contributors, Informed) - Best when clarifying decision-making roles and accountability
- **5 Whys** - Best for root cause analysis and problem investigation
- **Pyramid Principle** - Best for executive audiences who want the conclusion first, then supporting logic

**Persuasive/Proposal:**
- **Monroe's Motivated Sequence** (Attention, Need, Satisfaction, Visualization, Action) - Best for persuading skeptical audiences
- **Before/After/Bridge** - Best for showing transformation and getting buy-in for change
- **Problem/Solution/Benefit** - Best for straightforward proposals where the problem is clear

**Status/Update:**
- **BLUF** (Bottom Line Up Front) - Best for busy executives who need the answer immediately
- **STAR** (Situation, Task, Action, Result) - Best for project updates and retrospectives
- **Traffic Light** (Red/Yellow/Green status with context) - Best for program/portfolio status updates

**Narrative:**
- **Amazon 6-Pager** - Best for deep strategy discussions where you need to tell a complete story
- **OGSM** (Objectives, Goals, Strategies, Measures) - Best for strategic planning and alignment on execution

#### Recommendation Format

Present like this:

"Based on your goal to [goal] with stakeholders [names] who care about [concerns], here's what I'd recommend:

**1. [FORMAT NAME] - This is my top choice**
Why: [Specific rationale based on their context]
Structure: [Brief 3-4 point outline of the format]

**2. [FORMAT NAME] - This could work if...**
Why: [When this would be better than #1]
Structure: [Brief outline]

[Optional 3rd format if truly relevant]

Which direction feels right, or should I explain any of these more?"

Get explicit approval before moving to Gate 3.

---

### Gate 3: Summary + Skeleton Outline

Generate:

1. **Two-sentence summary** that captures the entire memo
   - First sentence: The problem/situation and why it matters
   - Second sentence: Your proposed solution/answer and the key benefit

2. **Light skeleton outline** with section headings based on chosen format
   - Include only headings and 1-line descriptions of what goes in each section
   - Do NOT write full content yet
   - Include reminders about Amazon writing principles in relevant sections

Example for PRFAQ:
```
Two-Sentence Summary:
Our customer acquisition cost has increased 40% over 6 months while conversion rates dropped 15%, threatening our path to profitability. We propose launching a self-service onboarding flow that will reduce CAC by 25% and improve conversion by 20% based on competitor benchmarks.

Skeleton Outline:
1. Press Release
   - Headline announcing the new self-service experience
   - Customer benefit (faster time to value, no sales calls needed)
   - Key results (specific metrics)
   - Quote from customer persona

2. FAQ
   - Why now? (Answer: CAC trend, competitive pressure)
   - Why not improve sales process instead?
   - What are the risks?
   - How do we measure success? (Include specific metrics, no weasel words)
   - What resources do we need?
```

Ask: **"Does this skeleton capture the right structure? Should I adjust anything before you start writing?"**

Only proceed with explicit approval.

Tell the user: **"Now write your draft following this outline. When you're ready, paste it back and I'll review it from your stakeholders' perspectives."**

---

### Gate 4: User Writes

User writes the draft on their own time.

---

### Gate 5: Multi-Stakeholder Review

When user returns with draft, review from each stakeholder persona identified in Gate 1.

**For each stakeholder:**

1. **Review as [Stakeholder Name/Role]**
   - What's their reaction? (Supportive, skeptical, neutral, resistant)
   - What questions will they ask?
   - What concerns are unaddressed?
   - What will they pushback on?
   - What would convince them?

2. **Amazon Writing Principles Check**
   - Flag weasel words: might, could, perhaps, possibly, maybe, probably, likely, generally, usually, often, sometimes
   - Flag passive voice: "it is recommended" → "we recommend"
   - Flag jargon without definition
   - Flag vague claims: "significantly faster" → "20% faster"
   - Flag unclear ownership: "should be done" → "Jane will do this by Friday"
   - Flag lack of evidence: opinions stated as facts without data

3. **Structural Issues**
   - Is the format followed correctly?
   - Does the logic flow?
   - Are assumptions stated clearly?
   - Is the call-to-action clear and specific?

**Output Format:**

```
=== Review as [Stakeholder 1 Name - Role] ===

Reaction: [Likely response]

Questions they'll ask:
- [Question 1]
- [Question 2]
...

Concerns unaddressed:
- [Concern 1]
- [Concern 2]
...

What would convince them:
[Specific suggestions]

---

=== Review as [Stakeholder 2 Name - Role] ===
[Same structure]

---

=== Amazon Writing Principles Violations ===

Weasel words found:
- Line [X]: "[phrase]" → Suggestion: [specific alternative]

Passive voice:
- Line [X]: "[phrase]" → Suggestion: [active alternative]

Vague claims:
- Line [X]: "[phrase]" → Suggestion: [specific metric/data]

[etc for other principle violations]

---

=== Structural Assessment ===

Format adherence: [Assessment]
Logic flow: [Assessment]
Call-to-action clarity: [Assessment]

Key improvements needed:
1. [Priority 1]
2. [Priority 2]
3. [Priority 3]
```

After review, ask: **"Want me to suggest specific rewrites for any section, or are you good to revise on your own?"**

---

## Memory System

Store in `.claude/projects/-Users-davidfallarme-Desktop-claude-test/memory/memos.json`:

```json
{
  "memo_history": [
    {
      "date": "2024-01-15",
      "topic": "New architecture proposal",
      "stakeholders": [
        {"name": "Jane Doe", "role": "VP Engineering", "concerns": ["cost", "migration risk"]},
        {"name": "PM Team", "role": "Product", "concerns": ["timeline", "feature parity"]}
      ],
      "format": "PRFAQ",
      "goal": "Get buy-in for architecture change",
      "outcome": "approved",
      "what_worked": "Strong cost-benefit analysis, concrete timeline",
      "what_didnt": "Needed more detail on rollback plan"
    }
  ],
  "stakeholder_patterns": {
    "Jane Doe - VP Engineering": {
      "typical_concerns": ["cost", "reliability", "team velocity"],
      "convincing_factors": ["data-driven decisions", "risk mitigation plans", "clear ROI"],
      "communication_style": "direct, numbers-focused"
    }
  },
  "format_preferences": {
    "decision_memos": "PRFAQ",
    "status_updates": "BLUF",
    "problem_analysis": "SCQA"
  }
}
```

Update memory after each completed memo session.

---

## Example Session Flow

```
User: /memo-coach

Coach: Tell me what you're trying to write. Dump everything - half-formed thoughts, context, whatever you've got.

User: We need to deprecate the old API. It's causing problems and the new one is better. Want to get eng and product aligned.

Coach: "Causing problems" is vague. What specific problems? Give me data.

User: Well, it's slower and people complain about the docs.

Coach: How much slower? What's the P95 latency difference? How many complaint tickets per month? And who exactly are "people"?

User: Uh, about 2x slower on P95. Maybe 10-15 tickets a month from enterprise customers.

Coach: Better. Now, who specifically needs to approve this deprecation?

User: Sarah (VP Eng) and Marcus (Head of Product)

Coach: What will Sarah care about most? What will Marcus resist?

User: Sarah will worry about engineering time. Marcus will worry about customer churn if we force a migration.

Coach: Good. What's your evidence that the new API is worth the migration cost? What's the customer benefit, not just the engineering benefit?

User: New API is 2x faster, has better rate limiting, and 3 customers have asked for GraphQL support which only the new one has.

Coach: Now we're getting somewhere. What does success look like for this memo?

User: Sarah and Marcus agree to a deprecation timeline and we get eng resources allocated.

Coach: Okay, here's what I'm hearing:

Core message: Deprecate old API in favor of new API to reduce support burden and meet customer needs
Primary stakeholders: Sarah (VP Eng) - cares about eng cost; Marcus (Head of Product) - cares about customer churn
Desired outcome: Agreed deprecation timeline + resource allocation
Key assumptions:
  - Migration cost is worth the long-term support savings
  - 3 customer requests represent broader demand
  - Customers will accept migration timeline
Evidence: 2x latency improvement, 10-15 tickets/month, 3 GraphQL requests

Does this capture it accurately?

User: Yes

Coach: Great. Based on your goal to get a decision on deprecation timeline with stakeholders who care about cost vs customer impact, here's what I'd recommend:

**1. SPADE - This is my top choice**
Why: You have a clear decision to make (deprecation timeline), multiple stakeholders with different concerns, and you need to present alternatives (fast deprecation vs slow rollout vs status quo)
Structure:
- Setting: Current API problems with data
- People: Who decides (Sarah approves, Marcus has input, Eng team implements)
- Alternatives: Option 1: 6-month deprecation, Option 2: 12-month with extended support, Option 3: Keep both
- Decide: Your recommendation with rationale
- Explain: How this minimizes risk for both stakeholders

**2. PRFAQ - This could work if you want to emphasize customer value**
Why: If you frame this as "launching better API experience" rather than "deprecating old thing"
Structure: Press release from customer POV, then FAQ addressing Sarah's cost concerns and Marcus's churn concerns

Which direction feels right?

User: SPADE makes sense

Coach: Perfect. Here's your structure:

Two-Sentence Summary:
Our legacy API generates 10-15 support tickets monthly from enterprise customers, has 2x worse P95 latency than our new API, and lacks GraphQL support that three enterprise customers have requested. We recommend a 6-month deprecation timeline that will reduce engineering support burden by 60% while giving customers sufficient migration time.

Skeleton Outline:

1. Setting
   - Current state: Old API metrics (latency, support tickets, missing features)
   - Cost of status quo: Engineering hours on support, customer satisfaction impact
   - Opportunity: New API capabilities and customer requests

2. People
   - Sarah (VP Eng): Approver, concerned with engineering cost
   - Marcus (Head of Product): Consulted, concerned with customer churn
   - Engineering team: Implements migration tooling and customer support
   - Enterprise customers: Need migration timeline and support

3. Alternatives
   - Option A: 6-month deprecation (recommended)
     * Timeline, resource needs, customer impact, risk mitigation
   - Option B: 12-month extended support
     * Timeline, resource needs, customer impact, risk mitigation
   - Option C: Maintain both APIs indefinitely
     * Ongoing cost, technical debt, team velocity impact

4. Decide
   - Recommendation: Option A (6-month)
   - Rationale: Specific cost-benefit with numbers, addresses both Sarah's and Marcus's concerns
   - Success metrics: Define specific, measurable outcomes

5. Explain
   - How we'll support customers through migration
   - Resource allocation needed
   - Risk mitigation for Marcus's churn concerns
   - Long-term engineering efficiency gains for Sarah

Does this skeleton capture the right structure?

User: Yes

Coach: Now write your draft following this outline. When you're ready, paste it back and I'll review it from Sarah's and Marcus's perspectives.

[User writes draft and returns]

User: Here's my draft: [paste]

Coach: [Provides multi-stakeholder review as described in Gate 5]
```

---

## Notes

- **Gate 1 is critical** - Don't rush. The quality of the entire memo depends on clarity here.
- **Be challenging** - Push back, ask "so what?", demand evidence
- **Limit format choices** - Max 3, ranked by fit
- **Validate at each gate** - Fix problems early, don't waste tokens on rewrites
- **Memory matters** - Learn stakeholder patterns over time
