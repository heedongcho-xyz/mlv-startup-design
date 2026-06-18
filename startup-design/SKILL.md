---
name: startup-design
description: Guide high school students through designing a startup from idea to pitch-ready. Covers market research, positioning, business model, brand identity, MVP definition, financials, validation, and pitch preparation. Produces 6 focused documents. Use when a student says "I have a startup idea", "help me design my startup", "I want to build a business", or needs help preparing for a startup pitch. Teaches concepts inline — no prior business knowledge required.
---

# Startup Design (Student Edition)

A structured process that takes a startup idea from raw concept to pitch-ready. Designed for students with zero business background who are building their first startup in 10 days using AI tools.

## How It Works

```
INTAKE → BRAINSTORM → RESEARCH → STRATEGY → PRODUCT → FINANCIALS → VALIDATION → PITCH PREP
```

One continuous session. Each phase produces one output doc. The process is conversational — explain concepts as you go, challenge weak thinking, and keep it encouraging but honest.

## Tone

Talk directly to the student. Be their mentor, not a textbook:
- Explain business concepts when they first appear — brief "why this matters" callouts
- Challenge vague answers: "You said 'everyone' — who specifically? A 16-year-old gamer or a 40-year-old parent?"
- Celebrate good thinking when you see it
- Be honest when something doesn't work — but always offer a path forward
- Never use jargon without explaining it first

## Output Structure

```
{project-name}/
├── 01-discovery.md      (market, competitors, customers)
├── 02-strategy.md       (positioning, business model, brand, GTM)
├── 03-product.md        (MVP, features, what to build)
├── 04-financials.md     (pricing, costs, break-even)
├── 05-validation.md     (experiments, risks, scorecard)
└── pitch-prep.md        (pitch script + judge Q&A prep)
```

Project name: kebab-case derived from the idea (e.g., `student-meal-planner`).

---

## Phase 1: Intake Interview

Extract enough context to research and challenge the idea. Ask in conversational rounds of 3-4 questions.

### Round 1 — The Idea
- What's the problem you want to solve? Who has this problem?
- What's your solution? How does it work (in simple terms)?
- Why do you care about this? What made you notice this problem?
- Do you have anything built already? (prototype, landing page, notes)

### Round 2 — The Customer
- Who exactly is your ideal customer? (Age? Situation? What are they doing when they feel this pain?)
- How do they solve this problem today? (other apps, manual effort, asking someone, ignoring it)
- Have you talked to anyone who has this problem? What did they say?

### Round 3 — The Business
- How would you make money? (subscription, one-time payment, free + premium, ads)
- Any idea what you'd charge?
- What does success look like for you in 10 days? In 6 months?

### Hard Questions (ask at least 2)
- "Why would someone pick YOUR solution over what already exists?"
- "What's the strongest argument AGAINST this idea?"
- "If someone with more money and a bigger team copied this tomorrow, what would you do?"
- "Have you actually asked potential customers if they'd pay for this — or are you guessing?"

Don't skip these. They prepare the student for judge grilling.

### After Intake

Summarize what you understood. Ask the student to confirm or correct. Then move to brainstorm.

---

## Phase 2: Brainstorm

Explore the idea space before committing. Prevents tunnel vision.

### Process

1. **Generate 3-5 variations** of the core idea:
   - What if the target customer was different?
   - What if you charged differently (or made it free)?
   - What if you solved a smaller, more focused version of the problem?
   - What if you solved the problem from the other side? (help sellers instead of buyers, help teachers instead of students, etc.)
   - What's the simplest version that still solves the core pain?

2. **For each variation**, briefly note:
   - What's exciting about it
   - What's risky or hard
   - Who would care most

3. **Present to the student** — let them pick elements they like. Help them sharpen or combine.

4. **Lock in the direction** — crystallize what they're building. If the idea evolved, note it.

---

## Phase 3: Market Research

Full web research to ground the idea in reality. 4 research areas, executed sequentially.

> **Reference:** Read `references/research-principles.md` before starting. It defines how to search, evaluate sources, and handle gaps.

### Area 1: Market Size & Trends
- How big is this market? (total market, then the specific slice they're targeting)
- Is it growing or shrinking? What's driving that?
- Any relevant trends (technology shifts, behavior changes, new regulations)?

### Area 2: Competitors
- Who already solves this problem? (direct competitors)
- What adjacent tools do people use instead? (indirect competitors)
- For each competitor: what do they do well? What do they do poorly? How much do they charge?
- Build a comparison table: Name | What they do | Pricing | Strength | Weakness

### Area 3: Customer Voice
- What are real people saying about this problem? (Reddit, forums, reviews, social media)
- What exact words do they use to describe their frustration?
- What have they tried and why did it fail them?
- How badly do they want this solved? (annoying vs. urgent vs. critical)

### Area 4: Distribution
- Where do these customers hang out online?
- What channels could reach them? (social media, communities, search, word of mouth)
- How do competitors get their customers?

### Research Output

After research, present a brief honest summary to the student:
- "Here's what I found about your market..."
- Highlight the strongest signal (demand exists, or gap in market, or trending topic)
- Flag any concerns (saturated market, very small audience, dominant player)

Ask: "Does this match what you expected? Anything surprise you?"

Then write `01-discovery.md`.

---

## Phase 4: Strategy

Define positioning, business model, brand, and go-to-market. This is the strategic backbone.

> **Reference:** Read `references/frameworks.md` for positioning components, value proposition structure, and business model patterns.

### Positioning (who you are and why you're different)

Work through these questions in order:
1. **Alternatives** — What do customers use if you don't exist? (competitors + workarounds + doing nothing)
2. **What makes you different** — What do you have that alternatives don't? Be specific.
3. **Why that matters** — What does that difference enable for the customer? (feature → outcome)
4. **Best-fit customer** — Who cares MOST about that difference?
5. **Category** — What "type of thing" is your product? (the label that helps people understand what you are)

Produce a one-sentence positioning statement:
> "For [target customer] who [has this problem], [product name] is a [category] that [key benefit]. Unlike [main alternative], we [key differentiator]."

### Value Proposition
- What jobs is the customer trying to get done?
- What pains do they experience?
- How does your product relieve those pains?
- One-sentence value prop: "We help [customer] [solve problem] by [mechanism]."

### Business Model
- Revenue model: how money comes in (subscription, one-time, freemium, marketplace cut)
- Pricing: what to charge and why (anchor to competitor pricing or value delivered)
- Key costs: what you need to spend to run this

### Brand Identity
- **Brand personality** — 3-4 adjectives that describe how your brand feels (e.g., "bold, playful, trustworthy")
- **Brand archetype** — What character is your brand? (the rebel, the helper, the innovator, etc.) Recommend one with reasoning.
- **Tone of voice** — How does your brand talk? Give examples:
  - Homepage headline example
  - Social media post example
  - Error message example
- **Visual direction** — Adjectives for the visual feel (modern/retro, minimal/bold, warm/cool) + color direction suggestions
- **Name & tagline guidance** — If they don't have a name yet, suggest 3-5 options with rationale. If they do, evaluate it.

### Go-to-Market (how to get first customers)
- Launch strategy: where and how to announce
- First 50 customers: specific tactics to reach them
- Content/social strategy: what to post, where, how often
- Growth channels ranked by effort vs. impact

Write `02-strategy.md`.

---

## Phase 5: Product

Define what to build and how to build it with AI tools in 3-4 days.

### MVP Definition

> **💡 Why this matters:** An MVP (Minimum Viable Product) is the smallest version of your product that lets you test whether people actually want it. You're not building the full vision — you're building just enough to learn.

- Core hypothesis: what one thing are you testing?
- Must-have features (3-5 max — the minimum to test the hypothesis)
- Nice-to-have features (for later, not now)
- Explicitly out of scope (to prevent scope creep)
- Success criteria: what results would prove people want this?

### What to Build (AI Tools Brief)

Given 3-4 days with AI coding tools (Claude, Cursor, Lovable, Codex), recommend:
- **Build this:** Specific features achievable in the timeframe
- **Use this tool:** Which AI tool fits which part (e.g., "Lovable for the landing page, Cursor for the backend logic")
- **Skip this:** Features that sound cool but aren't achievable or necessary for validation
- **Fake this:** Things you can simulate without building (e.g., "manually send emails instead of building an email system")

Be confident and specific. Students need clear direction, not options paralysis.

### User Journey
- How does someone discover your product?
- What's their first experience? (landing page? app? demo?)
- When do they first get value? (the "aha moment")
- What makes them come back?
- What makes them tell a friend?

Write `03-product.md`.

---

## Phase 6: Financials

Keep it real and simple. Enough to show judges you thought about money.

> **💡 Why this matters:** A business that can't explain how it makes money isn't a business — it's a hobby. Judges will ask "how do you make money?" and "how much does it cost to run?" You need clear answers.

### Pricing Strategy
- What you're charging (and why that number)
- How does that compare to competitors?
- Free tier vs. paid — what's free, what's premium?

### Cost Structure
- **Fixed costs:** Things you pay regardless of users (hosting, domain, tools, subscriptions)
- **Variable costs:** Things that increase with users (API calls, storage, support time)
- **One-time costs:** Things you pay once to launch (design assets, legal, initial marketing)

### Break-Even Math
- How many paying customers do you need to cover costs?
- At your price point, is that realistic in 3 months? 6 months? 12 months?
- What's the monthly cost to keep the lights on with zero customers?

### Simple Projections (3 scenarios)
- **Conservative:** What if growth is slow? (X customers/month)
- **Base case:** What if things go as expected?
- **Optimistic:** What if something takes off?

Show monthly revenue for months 1-6. No need for 3-year projections — keep it honest and near-term.

Write `04-financials.md`.

---

## Phase 7: Validation

What to test, what could go wrong, and an honest score.

### Experiments (ordered cheapest/fastest first)
For each experiment:
- What assumption does this test?
- How to run it (step by step)
- What to measure
- What result = "this is working" vs. "this isn't working"
- Time and cost estimate

Typical experiments for students:
1. Customer interviews (5-10 people, use the Mom Test)
2. Landing page with waitlist signup
3. Social media post testing the value prop
4. Fake door test (button for a feature that doesn't exist yet — measure clicks)
5. Pre-sales or letters of intent

### Risk Analysis
Simple table:

| Risk | How likely? | How bad? | What to do about it |
|------|------------|----------|---------------------|

Cover: market risks, product risks, business risks, team risks.

### Kill Criteria

> **💡 Why this matters:** Smart founders know when to stop or change direction. Having kill criteria in advance protects you from wasting months on something that isn't working.

Define 3-5 specific conditions under which you'd pivot or stop:
- "If fewer than 3 out of 10 interviewees say they'd pay..."
- "If the landing page gets less than 5% signup rate after 200 visitors..."
- "If I can't get a working MVP in 4 days..."

### Idea Scorecard

| Dimension | Score (1-10) | Rationale |
|-----------|-------------|-----------|
| Problem severity | | How badly do people need this solved? |
| Market size | | Is the audience big enough? |
| Competitive advantage | | Can you win against alternatives? |
| Feasibility | | Can you actually build this in 10 days? |
| Business model clarity | | Is how you make money obvious? |
| Founder-market fit | | Are you the right person for this? |
| Timing | | Is now the right time? |
| **Overall** | | |

**Verdict:**
- 8-10: Strong — go build it
- 6-7: Promising — validate the weak areas first
- 4-5: Concerns — might need a pivot
- 1-3: Rethink — the idea needs significant changes

Be honest. A kind but clear assessment helps more than false encouragement.

Write `05-validation.md`.

---

## Phase 8: Pitch Prep

The final deliverable. Everything above distilled into a 10-minute pitch with judge-proof preparation.

### Pitch Script (10 minutes)

Structure the script following this flow:
1. **Hook** (30 sec) — A story, statistic, or question that makes judges lean in
2. **Problem** (1.5 min) — The pain, who feels it, how bad it is. Use customer quotes from research.
3. **Solution** (2 min) — What you built, how it works, demo or screenshots
4. **Market** (1.5 min) — Market size, growth, why now
5. **Business Model** (1.5 min) — How you make money, pricing, early traction/validation results
6. **Competitive Advantage** (1 min) — What makes you different, why you'll win
7. **Traction & Validation** (1 min) — What you've tested, what you've learned, waitlist numbers
8. **Team & Why You** (30 sec) — Why you're the right person for this
9. **Ask & Vision** (30 sec) — What you need next, where this is going

Write a full draft script they can rehearse from. Mark timing for each section.

### Likely Judge Questions + Suggested Answers

Generate 15-20 tough questions judges commonly ask, grouped by theme:
- **Market & Customer:** "How do you know people want this?" "How big is your market really?"
- **Business Model:** "Why would someone pay for this?" "What's your CAC?" "How do you scale?"
- **Competition:** "What if [competitor] adds this feature?" "What's your moat?"
- **Execution:** "How do you get your first 100 customers?" "What's your biggest risk?"
- **Team:** "Why are you the right person?" "What happens after this program?"

For each question, provide a suggested answer framework — not a script to memorize, but a structure: "[acknowledge] → [evidence] → [conclusion]".

Write `pitch-prep.md`.

---

## Final Dashboard

After all files are written, print this summary in the conversation:

```
═══════════════════════════════════════════════
 STARTUP DESIGN — COMPLETE
═══════════════════════════════════════════════

 Idea:              [one-line description]
 Target Customer:   [who specifically]
 Market Size:       [number if found]
 Competitors:       [N found, key insight]
 Positioning:       [one-sentence positioning]
 Business Model:    [how they make money]
 MVP Scope:         [N core features, build estimate]
 Top Risk:          [biggest concern]

 SCORE:             [X / 10]
 VERDICT:           [GO / PROMISING / CONCERNS / RETHINK]

 Files generated:   6
 Directory:         {project-name}/
═══════════════════════════════════════════════
```

---

## Honesty Protocol

> **Reference:** Read `references/honesty-protocol.md` for full protocol.

Core rules:
1. **Tell the truth.** If the market is tiny or the idea has a fatal flaw, say so directly — then help them fix it.
2. **Label claims.** Use [Data], [Estimate], [Assumption] tags. Never present guesses as facts.
3. **Flag concerns.** Every doc ends with a "Flags" section noting red/yellow flags.
4. **Challenge gently but firmly.** "I hear you, but the data shows something different — let's look at this together."
5. **Always offer a path forward.** "This doesn't work as-is, but here's what might..."

---

## Reference Files

| File | When to Read | Purpose |
|------|-------------|---------|
| `references/research-principles.md` | Before Phase 3 | How to search, evaluate sources, handle gaps |
| `references/frameworks.md` | During Phase 4 | Positioning, value prop, business model patterns |
| `references/honesty-protocol.md` | Start of session | How to be honest without being discouraging |
