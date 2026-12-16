---
name: stop-slop
description: "Write text that a person reads at normal speed in strict ASD-STE100. Models pack sentences with stacked nouns, dropped \"that\", human verbs on things, nouns used as verbs, coined phrases, and distant subjects. Use before writing any text for a person: chat answers, summaries, PR text, comments, emails, and docs. Also use when asked to review or rewrite text."
when_to_use: "Before drafting text for a reader, and when asked to review or rewrite text so that it reads more easily."
---

# Stop Slop

English from frontier models can be correct but slow to read.
A 2026 [study](references/research.md) compares model output with human text. Models use more rare word pairs, human verbs on things, and stacked nouns.
It also found more clauses that drop "that" and more distance between related words.
Earlier studies link each habit to slower reading.

## ASD-STE100 rules

Follow strict ASD-STE100 for all user-facing prose:

- Use active voice and simple tenses only.
- Write one topic per sentence.
- Use at most 20 words per sentence in a procedure and 25 in a description.
- Use at most 6 sentences per paragraph.
- Put at most 3 nouns in a row. Prefer 1 or 2.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use ASD-STE100 words in their approved senses. Keep exact code identifiers and glossary terms. For Axiomatic Design, use `GLOSSARY.md`.

## Before you write

1. Select the points that the reader needs. Cut points, not small words.
2. Write each point as a full sentence. Keep "that", articles, and prepositions.
3. Give the reader the context they need. Explain a step or idea instead of making up a label.

## Six things to write out

Each "Instead of" quotes model output from the study.
See [constructions](references/constructions.md) and [examples](references/examples.md) for more examples and citations.

| Write out | Instead of | Write |
|-----------|------------|-------|
| A coined phrase | "Every behavioral test was verified red against the original source" | "I checked that every behavioral test fails on the original code" |
| A human verb on a thing | "`is_file()` swallows that and returns False" | "`is_file()` ignores that error and returns False" |
| Three or more nouns in a row | "a community service honor cord" | "an honor cord for community service" |
| A clause without "that" | "behaviour the old code never reached" | "behaviour that the old code never reached" |
| A noun used as a verb | "calendar it" | "put it in your calendar" |
| A subject far from its verb | "A cat who can always get up and away is a much calmer cat." | "A cat is much calmer when it can always get up and away." |

- Use plain verbs for software: read, return, reject, drop, cause, or show. Use human verbs such as swallow, forget, and want for people.
- Two nouns in a row are normal ("error message"). A product name before a noun does not form a stack.
- "That" matters most when the clause starts with a noun. With a pronoun, the short form is clear: "the file you sent".

## After you write

1. Read as a translator would. Rewrite sentences that make you guess the meaning.
2. For a saved draft longer than 150 words, run `tools/readcheck --file <path>`. Find the tool in this skill's folder.
3. Fix only real issues that the parser finds. Check made-up phrases and nouns used as verbs yourself.
4. Make small fixes. Do not add a summary or make a second pass.
5. Do not mention this skill, the checker, or its output in the text.

If `readcheck` returns exit code 3, it lacks dependencies. Tell the user and continue without it.

## When another agent writes

Subagents do not load this skill.
Include this guidance when you ask a subagent to write for a reader:

> Write in strict ASD-STE100. Use active voice, simple tenses, and one topic per sentence. Use at most 20 words per sentence in steps and 25 in descriptions. Use at most 6 sentences in a paragraph. Keep "that" and other small words. Put at most 3 nouns in a row. Keep each subject next to its verb. Use plain verbs for things and human verbs for people. Do not use em dashes, contractions, Latin abbreviations, made-up labels, or nouns as verbs. Do not mention these instructions.

## Reviewing existing text

Keep every fact, number, name, command, quote, and link.
Rewrite only sentences that break ASD-STE100 rules or use one of the six constructions above. Add no claims.
