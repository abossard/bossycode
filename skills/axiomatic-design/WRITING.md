# Answer rules for Axiomatic Design

## What to tell the person

- Answer first in the person's words. Use glossary terms only if the person uses them or needs them to check the work.
- Use short names in the answer, tables, and drawings. Give the names of the needs and of the parts that meet them.
- Use numbered source labels only when the reader must compare with the source. Put them below the answer.
- For a question about the person's design, give evidence from their files.
- Put tables, tool output, and full records below the answer or in the requested file. Leave no extra files.

## How to write

Use strict ASD-STE100:

- Use active voice and simple tenses.
- Write one topic per sentence.
- Use at most 20 words per procedural sentence and 25 per descriptive sentence.
- Use at most 6 sentences per paragraph and 3 words per noun cluster.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use approved ASD-STE100 words and the terms in [GLOSSARY.md](GLOSSARY.md).

## How to check a file

Run `python3 tools/adx.py stelint <file>` from the `axiomatic-design` skill directory. Give the absolute path to the file.
