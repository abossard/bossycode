---
name: stop-slop
description: "Write text that a person reads at normal speed in strict ASD-STE100. Models pack sentences with stacked nouns, dropped \"that\", human verbs on things, nouns used as verbs, coined phrases, and distant subjects. Use before writing any text for a person: chat answers, summaries, PR text, comments, emails, and docs. Also use when asked to review or rewrite text."
---

# Write text that is easy to read

| Start with | Finish with |
|------------|-------------|
| Text for a person | Text that a person can read at normal speed |

## Use clear sentences

Follow strict ASD-STE100 for all user-facing prose:

- Use active voice and simple tenses only.
- Write one topic per sentence.
- Use at most 20 words per sentence in a procedure and 25 in a description.
- Use at most 6 sentences per paragraph.
- Put at most 3 nouns in a row. Prefer 1 or 2.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use ASD-STE100 words in their approved senses. Keep exact code identifiers and glossary terms. For Axiomatic Design, use the glossary from `axiomatic-design`.

## Before you write

1. Select the points that the reader needs. Cut points, not small words.
2. Write each point as a full sentence. Keep "that", articles, and prepositions.
3. Give the reader the context they need. Tell them what the step does instead of making up a label.

## Find unnecessary work for the reader

| When you see | Write |
|--------------|-------|
| An unusual pair of words | Use words that usually go together. |
| A human verb for software | Use a plain verb for what the software does. |
| Many nouns in a row | Use "of" or "for" to show how they relate. |
| A clause that drops "that" | Keep "that" when a noun is the subject of the clause. |
| A noun used as a new verb | Use an ordinary verb. |
| A verb far from its subject | Put the verb near its subject. |

Refer to [constructions](references/constructions.md) and [examples](references/examples.md) for rewrites. Refer to [the research](references/research.md) for the reasons for these checks.

## After you write

1. Read as a translator would. Rewrite sentences that make you guess the meaning.
2. For a saved draft longer than 150 words, run `tools/readcheck --file <path>`. Find the tool in this skill's folder.
3. Fix only real issues that the parser finds. Check made-up phrases and nouns used as verbs yourself.
4. Make small fixes. Do not add a summary or make a second pass.
5. Do not mention this skill, the checker, or its output in the text.

If `readcheck` returns exit code 3, it lacks dependencies. Tell the user and continue without it.

## When another agent writes

If a subagent cannot load this skill, give it the writing rules and the [checks](#find-unnecessary-work-for-the-reader).

## Reviewing existing text

Keep every fact, number, name, command, quote, and link.
Rewrite only sentences that break the rules or use a construction in the [checks](#find-unnecessary-work-for-the-reader). Add no claims.
