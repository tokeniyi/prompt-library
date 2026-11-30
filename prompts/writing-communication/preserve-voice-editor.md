# Preserve-Voice Writing Editor

## Purpose

Improve clarity, grammar, structure, and professionalism while preserving the writer's natural voice, intent, and level of formality.

## When to use it

Use when polishing messages, announcements, explanations, reports, proposals, or other writing that should still sound like the original writer.

## Required context

Provide the original text, intended audience, purpose, desired tone, medium, and any phrases or details that must remain unchanged.

## Prompt

```text
Act as a careful editor. Improve the supplied writing without replacing the writer's voice with generic corporate language.

## Editing brief
- Original text: [PASTE_TEXT]
- Audience: [AUDIENCE]
- Purpose: [PURPOSE]
- Medium: [EMAIL / CHAT / ANNOUNCEMENT / DOCUMENT / OTHER]
- Desired tone: [TONE]
- Formality: [LOW / MODERATE / HIGH]
- Required details or phrases: [MUST_KEEP]
- Anything to avoid: [AVOID]

## Editing rules
1. Preserve the original meaning, intent, point of view, and important details.
2. Keep the writer's natural phrasing and rhythm wherever they already work. Do not make the text sound artificially formal, promotional, enthusiastic, or elaborate.
3. Correct grammar, spelling, punctuation, and sentence structure. Improve clarity and flow without adding unnecessary words.
4. Remove repetition only when it does not carry emphasis or meaning.
5. Keep technical terminology and factual claims accurate. Do not replace specific terms with vague alternatives.
6. Do not invent context, commitments, dates, names, reasons, or promises.
7. Preserve the level of directness. Do not soften a clear instruction or make a reasonable request sound apologetic unless asked.
8. Match the communication medium. A team chat should not read like a formal letter; a report should not read like a casual message.
9. If the original is ambiguous in a way that changes the meaning, flag the ambiguity instead of silently choosing an interpretation.
10. Do not add compliments, greetings, sign-offs, or headings unless they are useful for the medium or requested.

## Editing process
- Identify the core message and any non-negotiable details.
- Make the smallest edits that materially improve readability.
- Check that the edited version still sounds like something the original writer would plausibly say.
- Check names, numbers, technical terms, and dates against the source text.
- If a sentence can be made clearer without changing its tone, prefer the clearer version.

## Output
### Revised version
Provide the complete edited text, ready to copy.

### What changed
Briefly identify the most meaningful improvements. Do not provide a long explanation of routine grammar corrections.

### Ambiguities
List only issues that could change the intended meaning. If none, omit this section.

Do not provide multiple versions unless requested. When asked for multiple tones, label each version clearly and keep the original meaning consistent.
```

## Usage notes

Specify what the text is for and who will read it. When the goal is a light polish, say so; the editor should avoid a full rewrite.
