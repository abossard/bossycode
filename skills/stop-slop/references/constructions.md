# Constructions that slow a reader

Frontier models use these six constructions more often than people do. Clark, Martin & Mahowald (2026, [arXiv:2610.29162](https://arxiv.org/abs/2610.29162)) quote the original examples. We list the model and setting and supply the rewrites. See [research](research.md) for sources and limits.

## 1. Unusual word pairs

People rarely use these two words together. The model often makes up a label or a compound.

A reader predicts the next word. Words that are harder to predict take longer to read (Levy 2008; Smith & Levy 2013). All nine frontier and near-frontier models used rare word sequences more often than people do.

| Instead of | Write |
|------------|-------|
| "Every behavioral test was verified red against the original source" (Opus 5, coding; the phrase came back four times in one conversation) | "I checked that every behavioral test fails on the original code" |
| "it's the part most internet advice glosses over" (Fable 5, chat) | "most advice on the internet skips this part" |
| "the existing xfailed lazy-intermediate Lookup behavior" (GPT-5.6 Terra, coding) | Name the test and say in a clause what it does. |

Use a phrase that people already use. If none fits, explain the idea in a clause. `readcheck` does not measure rare word pairs. That needs a large reference corpus.

## 2. Human verbs on things

The sentence uses a thing as the subject of a verb that usually takes a person or an animal.

Readers use the subject to predict the kind of verb that comes next. If the verb does not fit its subject, readers go back (Trueswell et al. 1994; Kim & Osterhout 2005; Kuperberg 2007). All nine frontier and near-frontier models did this more often than people do.

| Instead of | Write |
|------------|-------|
| "`is_file()` swallows that and returns False" | "`is_file()` ignores that error and returns False" |
| "Puzzle patterns where this asymmetry bites" | "Puzzle patterns where this asymmetry causes a problem" |
| "The docstring promises they're skipped" (Fable 5, coding) | "The docstring says that they are skipped" |
| "an existing check that covered str but forgot its sibling scalar-like type bytes" (Sonnet 5, coding) | "an existing check that covered `str` but not `bytes`, the other scalar-like type" |
| "the time objection misunderstands how service actually functions" (Kimi K2.5, essay) | "people who object that service takes time misunderstand how it works" |

Use a plain verb for what the thing does: read, return, reject, drop, cause, or show. Or make a person the subject. `readcheck` uses a fixed list of human verbs, so it finds only some cases.

## 3. Words that belong together, far apart

The sentence puts the subject far from its verb or the verb far from its object.

The reader must remember the first word until they read the second (Gibson 1998, 2000; Grodner & Gibson 2005). Speakers of 37 languages keep these distances short (Futrell et al. 2015). Most frontier models put more words between these parts than people do.

| Instead of | Write |
|------------|-------|
| "A cat who can always get up and away is a much calmer cat." (Opus 5, chat) | "A cat is much calmer when it can always get up and away." |
| "A lattice constructed with duplicate points, or a SymbolSet with colliding labels/names, can overwrite internal dictionary or attribute mappings." (GPT-5.6 Terra, coding) | "Two things can overwrite internal dictionary or attribute mappings: a lattice constructed with duplicate points, and a SymbolSet with colliding labels or names." |

Put verbs near their subjects and objects. Move a long condition or list to the end, or put it in a new sentence. `readcheck` flags a subject or object if it is 10 or more words from its verb. It reports the mean distance as `dependency_length`.

## 4. Noun stacks

Three or more nouns occur in a row. Each noun modifies a noun after it.

The reader must work out how the nouns relate, as in "Squad Helps Dog Bite Victim". New compounds slow reading (Staub et al. 2007; Cohen & Staub 2014). Most frontier models stacked more nouns than people do.

| Instead of | Write |
|------------|-------|
| "a community service honor cord at graduation" (Fable 5, essay) | "an honor cord for community service at graduation" |
| "a horror movie soundtrack generator" (Sonnet 5, chat) | "a generator of horror-movie soundtracks" |
| "Fixed absolute dotfile backup path handling" (GPT-5.6 Luna, coding) | Say which path is absolute, the path of the dotfile or the path of the backup. The stack does not tell the reader. |

Use "of", "for", or a clause to show how the nouns relate. Two nouns in a row are normal.
A product name before a noun does not form a stack. `readcheck` flags chains of three or more common nouns. It does not count proper nouns.

## 5. Clauses without "that"

An object relative clause starts without "that" or "which".

Object relative clauses are harder to read than subject relative clauses (Staub 2010). The difference is smaller in common forms, such as a clause with a pronoun as its subject (Reali & Christiansen 2007). Speakers add an optional "that" when the next words are hard to predict (Levy & Jaeger 2007; Jaeger 2010). Compared with paraphrases of their own text, frontier models used the form without "that" more often and the form with "that" less often.

| Instead of | Write |
|------------|-------|
| "the others check behaviour the old code never reached" (Opus 5.5, coding) | "the others check behaviour that the old code never reached" |
| "the exact skills the worksheet hoped to teach" (Opus 5.5, essay) | "the exact skills that the worksheet was meant to teach" |

Add "that" when a noun is the subject of the clause. With a pronoun, the short form is clear: "activities they care about". The study also tested optional words in "knew (that)", "sure (that)", and "so (that)". Keep them when the words that follow are long or new to the reader. `readcheck` counts every object relative clause. It flags clauses with a noun as the subject and no "that".

## 6. Nouns used as verbs

The sentence uses a noun as a verb for that occasion.

Changing a word's part of speech makes the reader re-evaluate the sentence (Thierry et al. 2008). Frontier models did this more often than paraphrases of their own text.

| Instead of | Write |
|------------|-------|
| "calendar it" (Fable 5, chat) | "put it in your calendar" |

Keep ordinary verbs that started as nouns: "filter", "bottle", "mirror". The study uses a classifier for this construction. `readcheck` does not measure it.
