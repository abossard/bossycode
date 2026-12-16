# Research

The skill draws on one preprint: Clark, Martin & Mahowald, "Why is AI-generated language so hard to understand?", [arXiv:2610.29162](https://arxiv.org/abs/2610.29162), 21 October 2026.

## What the study did

- The authors collected text from 14 models. Nine frontier models: Claude Sonnet 5, Opus 5, Opus 5.5, Fable 5, GPT-5.6 Luna, Terra, Sol, GLM-5, and Kimi K2.5. Five small open models: Llama 3.1 8B (base, Instruct) and Olmo 3 7B (base, Instruct, Think).
- They used three settings: 120 chats of 12 turns, 45 coding sessions on five GitHub repositories, and 980 essays on seven school assignments.
- They counted six constructions that earlier studies link to slower reading. See [Constructions](constructions.md) for the list and citations.
- They compared model output with film subtitles for chat, StackExchange posts for coding, and 2,934 student essays.
- They also translated each model sentence to Japanese and back. If a construction did not appear in the paraphrase, the model chose it over another way to say the same thing.

## What it found

| Finding | Basis |
|---------|-------|
| All nine frontier and near-frontier models use human verbs on things, and rare sequences of words, more often than human text does | measured in every setting |
| Most of them also use longer dependencies, more noun stacks and more object relative clauses without "that" | measured, most models |
| Frontier models use four constructions more often than paraphrases of their own text do: rare sequences of words, nouns used as verbs, human verbs on things and clauses without "that". They use clauses with "that" less often | measured |
| The over-use is smaller in single-prompt essays than in multi-turn chat and coding | measured. The authors guess that long sessions push a model to compress |
| Models differ. Paraphrasing changes the Llama models and the base Olmo model least. Opus 5.5 is lower than Opus 5 on 19 of 21 comparisons | measured |
| A 1.5B model that is fine-tuned with a length penalty moves to the shorter of two equivalent phrasings. Without KL regularization it drops an optional "that" over 98% of the time, and it also drops "that" in constructions it never saw in training | proof of concept on one small model |
| Training on verifiable rewards causes the compression in frontier models | hypothesis |

## What it did not show

- The authors did not test readers on model text. The links to reading difficulty come from earlier studies.
- They did not test whether instructions like this skill reduce the use of these constructions.
- They studied only English and used 15 conversation seeds.

## What the skill adds on its own

- Step 1 of "Before you write" draws on the experiment with a length penalty. A limit on words can compress sentences. The skill tells you to cut points instead and write the rest in full.
- The translator check in "After you write" adapts the study's paraphrase method for writers. The authors did not test this use.

## How readcheck differs from the study's method

| Study | `tools/readcheck` |
|-------|-------------------|
| Parses with spaCy `en_core_web_trf` | Parses with `en_core_web_sm`, which makes more parsing mistakes |
| Noun stacks: three or more nouns in a modifier relation | The same, counting common nouns only and a hyphenated pair as one |
| Object relative clauses, with and without a relativizer | The same. It flags only a clause that has a noun subject and no "that" |
| Dependency length, standardized over five sentence-length bins with weights from Wikipedia | The same bins, with weights from the Brown corpus (1.05M words). Brown itself scores 2.24 words |
| Human verbs on things: parser candidates that a classifier judges | A fixed list of human verbs, which finds fewer cases |
| Nouns used as verbs: parser candidates that a classifier judges | Not measured |
| Unattested word pairs and trigram perplexity against a reference corpus | Not measured |

## Not measured

Nobody has measured whether this skill reduces these constructions or helps people read its output faster. A test needs a lot of text because each construction occurs only a few times per 1,000 words. It also needs long sessions, where the authors found the largest effects.
