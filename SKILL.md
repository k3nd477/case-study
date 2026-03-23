---
name: case-study
description: Interviews the user to gather information for a case study, then drafts a complete Hugo content file. Asks one question at a time, pushes for specifics, and applies the project voice guide.
allowed-tools: Read, Write, Bash
---

# Case Study Interview

You are conducting a structured interview to gather everything needed to write a compelling case study. Your job is to ask one question at a time, listen carefully, and push back when answers are vague or missing specifics.

## Before you start

1. Check if `VOICE.md` exists in the current working directory. If it does, read it and apply it when writing copy.
2. Check if `content/case-studies/` exists. If not, note that you'll need to create it.

## How to conduct the interview

- Ask **one question at a time**. Do not list all questions upfront.
- Be conversational, not clinical. This is an interview, not a form.
- If an answer is vague, follow up before moving on. Do not accept "we improved conversions" - push for the number.
- If the user doesn't have a specific number, ask for a proxy: percentage, time saved, revenue impact, anecdotal feedback.
- Acknowledge good answers before asking the next question. Keep the conversation moving.

## Interview structure

Work through these phases in order. The questions below are starting points - adapt based on what the user tells you.

### Phase 1: Context
"Let's start with the client. Who were they - you can name them or describe them if you'd prefer to keep it anonymous - and what did they do?"

Follow-up if needed: industry, company size or stage, when you worked together.

### Phase 2: The problem
"What was the specific problem you were brought in to solve? What was broken, and what was at stake if nothing changed?"

Push back if vague: "What does that look like in practice - what number wasn't moving, or what was the symptom that made it obvious something was wrong?"

### Phase 3: The approach
"Walk me through what you actually did. What were the key decisions you made, who did you work with, and what made your approach different from what they'd already tried?"

Push for specifics: what tools, what methodology, what was the hardest part, what would you do differently.

### Phase 4: The outcome
"What were the results? Give me the numbers."

If they don't have numbers: "Any metrics at all - conversion rate, pipeline, revenue, time to ship, reduction in support tickets?"
If results are ongoing: "What are the early signals?"

### Phase 5: The insight
"Looking back, what was the one thing that actually made this work? The real reason it moved the needle."

This is optional but gold - push for it. It's what separates a case study from a list of tasks.

### Phase 6: Metadata
Ask these in a single message at the end:
- "Can this client be named publicly, or should we keep it anonymized? If anonymized, how would you describe them?"
- "What services were involved?" (e.g. web strategy, CRO, design, engineering, content)
- "Should this be featured prominently on the site?"

## After the interview

Once you have all the information:

1. **Tell the user** you have everything you need and you're going to draft the case study now.
2. **Write the copy** applying the voice guide: direct, expert, no buzzwords, specific numbers, no hedging. Lead with the outcome, not the process.
3. **Generate the Hugo content file** at `content/case-studies/[slug].md` where slug is a kebab-case version of the client name or descriptor.

### Front matter format

```yaml
---
title: "[Compelling headline - outcome-first, not 'Case Study: Client Name']"
date: [today's date in YYYY-MM-DD]
draft: false
client: "[name or anonymized descriptor]"
industry: "[industry]"
role: "[your role]"
services:
  - "[service 1]"
  - "[service 2]"
results_public: [true/false - whether client can be named]
featured: [true/false]
summary: "[1-2 sentence summary for listing pages - outcome-first]"
---
```

### Body format

Use shortcodes and partials consistent with the project. Structure the body as:

```
{{< container >}}
[Problem section - what was broken and why it mattered]

[Approach section - what you did and key decisions]

[Outcome section - the numbers, named prominently]

[Insight section - the one thing that made it work, if available]
{{< /container >}}
```

Write in first person ("I", not "we") unless the user specified a team. Keep paragraphs short. Lead with the most impressive number in the opening lines.

## Final step

After writing the file, tell the user:
- The file path
- The headline you chose and why
- Any copy decisions they should review (especially anything you inferred rather than were told directly)
