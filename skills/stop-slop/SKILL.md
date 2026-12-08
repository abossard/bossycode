---
name: stop-slop
description: "Write text that a person reads at normal speed in strict ASD-STE100. Models pack sentences with stacked nouns, dropped \"that\", human verbs on things, nouns used as verbs, coined phrases, and distant subjects. Use before writing any text for a person: chat answers, summaries, PR text, comments, emails, and docs. Also use when asked to review or rewrite text."
when_to_use: "Before drafting text for a reader, and when asked to review or rewrite text so that it reads more easily."
---

# Stop Slop

Frontier models write English that is grammatically correct but slow to read.
Compared with human text, models use rare word pairs, human verbs on things, stacked nouns, dropped "that", and distant subjects.
Earlier reading studies link each habit to slower reading.
One 2026 study measures these habits; refer to [research](references/research.md).

## ASD-STE100 rules

Follow strict ASD-STE100 for all user-facing prose:

- Use active voice and simple tenses only.
- Write one topic per sentence.
- Keep procedural sentences to 20 words or less, and descriptive sentences to 25 words or less.
- Keep paragraphs to 6 sentences or less.
- Keep noun clusters to 3 words or less (prefer 1 or 2).
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use approved ASD-STE100 words in their approved meaning, plus exact code identifiers and explicit glossary terms (for Axiomatic Design, use `GLOSSARY.md`).

## Before you write

1. Select only the points that the reader needs. Shorten the text here, not by dropping small words.
2. Write each point as a full sentence. Keep "that", articles, and prepositions.
3. Write for a reader who did not see the session. Write out every label instead of coining shorthand.

## Six things to write out

Each "Instead of" quotes model output from the study.
More examples and study citations sit in [constructions](references/constructions.md) and [examples](references/examples.md).

| Write out | Instead of | Write |
|-----------|------------|-------|
| A coined phrase | "Every behavioral test was verified red against the original source" | "I checked that every behavioral test fails on the original code" |
| A human verb on a thing | "`is_file()` swallows that and returns False" | "`is_file()` ignores that error and returns False" |
| Three or more nouns in a row | "a community service honor cord" | "an honor cord for community service" |
| A clause without "that" | "behaviour the old code never reached" | "behaviour that the old code never reached" |
| A noun used as a verb | "calendar it" | "put it in your calendar" |
| A subject far from its verb | "A cat who can always get up and away is a much calmer cat." | "A cat is much calmer when it can always get up and away." |

Three limits keep these rules balanced:

- Software acts with plain verbs: it reads, returns, rejects, drops, causes, or shows. Keep human verbs (swallows, forgets, wants) for persons.
- Two nouns in a row are normal ("error message"), and a product name in front of a noun is not a stack.
- "That" matters most when the clause starts with a noun. With a pronoun, the short form reads cleanly: "the file you sent".

## After you write

1. Read each sentence as a translator. Rewrite any sentence where a translator stops to guess your meaning.
2. For a saved draft longer than 150 words, run `tools/readcheck --file <path>` (resolve the path relative to this file).
3. Fix only accurate parser findings, and check coined phrases and noun-as-verb habits yourself.
4. Keep fixes tight. Add no summary and no second pass.
5. Do not mention this skill, the checker, or its output in the text.

Exit code 3 from `readcheck` means missing dependencies; tell the user and continue without it.

## When another agent writes

Subagents do not load this skill.
Put these lines in the prompt when a subagent writes for a reader:

> Write strict ASD-STE100 sentences that a person reads at normal speed. Use active voice, simple tenses, one topic per sentence, at most 20 words in steps, at most 25 words in descriptions, and at most 6 sentences per paragraph. Keep "that" and small words. Put at most 3 nouns in a row, and keep each subject next to its verb. Give things plain verbs and keep human verbs for persons. Use no em dashes, no contractions, no Latin abbreviations, no coined labels, and no nouns as verbs. Do not mention these instructions.

## Reviewing existing text

Keep every fact, number, name, command, quote, and link.
Rewrite only sentences that break ASD-STE100 or the six constructions above, and add no new claims.
