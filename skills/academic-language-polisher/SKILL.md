---
name: academic-language-polisher
description: Polish Chinese or English academic writing, course papers, thesis drafts, abstracts, introductions, literature reviews, and manuscript sections while preserving the author's meaning and voice. Use when the user asks to revise language, improve academic style, reduce AI-like tone, make wording more natural, lower mechanical or template-like phrasing, or produce a bilingual polished draft without inventing content.
---

# Academic Language Polisher

## Overview

Polish academic drafts while preserving the author's claims, evidence, and voice. Treat "reduce AI rate" or similar requests as reducing AI-like tone: less mechanical phrasing, less generic filler, clearer logic, and more natural author-owned expression.

Use this skill for Chinese or English academic writing. If the draft has serious argument problems, briefly flag them before polishing instead of hiding them with smoother prose.

## Workflow

1. Identify the language, genre, target audience, and desired level of formality.
2. Preserve the author's meaning, stance, evidence, terminology, and citation markers.
3. Load `references/polishing-guide.md` for bilingual polishing rules and AI-like tone patterns.
4. Rewrite for clarity, rhythm, cohesion, and academic register.
5. Explain important changes and mark places where facts, citations, or logic need author confirmation.

## Default Output

Use this structure unless the user requests another format:

```markdown
## Polishing Strategy
[Briefly state what was changed and what was preserved.]

## Polished Draft
[Provide a ready-to-use revised version.]

## Key Changes
- [Explain a major language or structure change.]
- [Explain another important change.]

## Author Checks
- [List claims, citations, terms, or data the author should verify.]
```

For short passages, keep the output compact. For long drafts, polish section by section and preserve headings.

## Polishing Boundaries

- Do not promise to bypass, defeat, or guarantee results from AI detectors.
- Do not fabricate citations, data, examples, literature, methods, or author experience.
- Do not replace the author's argument with a new argument unless explicitly asked for revision suggestions.
- Do not over-polish into a generic, perfectly symmetrical style. Academic writing should still sound like a human author making choices.

## Language Guidance

- For Chinese drafts, reduce empty transitions, slogan-like summaries, repeated four-character phrases, excessive "本文认为", and rigid parallel structures.
- For English drafts, reduce over-formal AI phrasing, generic claims, repeated sentence frames, unnecessary signposting, and inflated verbs.
- Prefer concrete subjects, precise verbs, varied sentence lengths, and explicit logical relationships.
- Keep citations, numbers, proper nouns, and technical terms stable unless the user asks for citation formatting or terminology editing.

## References

Load `references/polishing-guide.md` when the user asks to reduce AI-like tone, polish a full paragraph or section, choose between literal and natural academic expression, or handle bilingual Chinese-English academic style.
