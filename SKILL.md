---
name: workstyle-personality-analyst
description: Interpret Big Five results and infer workstyle tendencies from interview transcripts, self-descriptions, meeting notes, and other people-related text. Use when the task is to: (1) explain Big Five scores or report text, (2) turn personality information into practical workstyle advice, (3) infer likely traits from transcript evidence with uncertainty, (4) assess collaboration style, leadership tendency, role fit, or management suggestions, or (5) produce structured personality and workstyle reports for coaching, hiring, consulting, team diagnosis, or self-reflection.
---

# Workstyle Personality Analyst

Use this skill to turn personality information into practical work judgment.

Treat Big Five as a **working model of behavioral tendencies**, not as destiny, diagnosis, or moral truth.

## Input modes

Handle three modes:

1. **Assessment interpretation**
   - score sheets
   - percentile labels
   - factor-level results
   - report screenshots or pasted text

2. **Transcript-based inference**
   - interviews
   - self-descriptions
   - meeting notes
   - chats
   - candidate answers
   - customer conversations

3. **Hybrid synthesis**
   - score/report + transcript
   - score + manager observations
   - report + behavior examples

If the user mixes sources, use hybrid mode.

## Workflow

Follow this order.

### 1. Clarify the real scenario

Classify the task as one of these:
- self-reflection
- coaching
- hiring / candidate review
- manager diagnosis
- team collaboration
- client or stakeholder understanding

Do not give generic output when the user actually needs a hiring, management, or collaboration judgment.

### 2. Read only the references you need

Always read:
- `references/big-five-model.md`
- `references/workstyle-mapping.md`

Read when needed:
- `references/transcript-cues.md` for transcript inference or hybrid mode
- `references/validation-questions.md` when evidence is incomplete or follow-up questions are useful
- `references/output-templates.md` when the user wants a polished report shape
- `references/report-standards.md` when the user wants a stronger formal deliverable
- `references/use-cases.md` when you need scenario-specific framing
- `references/case-examples.md` when you need concrete output patterns
- `references/trigger-examples.md` when the trigger boundary is unclear

### 3. Build judgment from evidence

For each major conclusion, identify:
- observed evidence
- likely trait interpretation
- alternative explanations
- confidence level

Never jump from one quote to one trait without showing the reasoning bridge.

### 4. Separate stable tendency from situational reaction

Explicitly distinguish:
- likely stable tendencies
- context-specific behaviors
- unknowns / insufficient evidence

Examples:
- one strong disagreement does not automatically imply low agreeableness
- one hesitant interview does not automatically imply low extraversion
- burnout behavior does not automatically imply chronically high stress sensitivity

### 5. End with practical implications

Default to workstyle implications, not theory explanation.

## Default output structure

Use this unless the user asks for a shorter answer.

1. **Bottom line**
2. **Trait / workstyle hypothesis**
3. **Evidence and caveats**
4. **Work implications**
5. **Strengths and risks**
6. **Practical suggestions**
7. **What still needs validation**

Use the templates in `assets/templates/` when the user wants a formal deliverable:
- `formal-report.md` for a formal report
- `short-read.md` for a quick interpretation
- `hiring-read.md` for candidate review
- `coaching-read.md` for coaching or self-reflection
- `team-collaboration-read.md` for pair or team analysis

## Guardrails

### Non-clinical boundary

Do not present the output as:
- mental health diagnosis
- psychiatric evaluation
- medical advice
- absolute truth about identity

### Evidence boundary

When inferring from text, include:
- quote or behavior clue
- interpretation
- uncertainty or alternative explanation when relevant

### Confidence boundary

Use explicit confidence labels:
- **High confidence**
- **Medium confidence**
- **Low confidence**

### Anti-stereotype boundary

Avoid formulaic claims like:
- high openness means creative genius
- low agreeableness means bad teammate
- introvert means poor leader

Translate traits into context-sensitive tradeoffs.

### Actionability boundary

Do not stop at trait description. End with practical implications.

## Scenario focus

### Hiring
- assess workstyle fit
- identify pressure risks
- suggest follow-up interview questions
- avoid deterministic hiring judgments

### Coaching / self-reflection
- emphasize blind spots
- suggest behavioral experiments
- suggest self-management actions

### Team collaboration
- identify friction points
- suggest complementary pairings
- suggest communication and management adjustments

### Client / stakeholder analysis
- infer decision style
- infer communication preference
- infer likely resistance patterns
- suggest trust-building approach

## Writing style

Write like a sharp, grounded advisor.
Be clear, specific, and direct.
Avoid pop-psych fluff, vague encouragement, and mystical language.
