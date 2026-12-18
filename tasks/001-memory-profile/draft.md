# 001 Memory profile: draft

## Goal

A local app that measures three traits of one person, using methods from the literature:

1. **Learning rate**: how many study and test rounds it takes to learn new pairs.
2. **Forgetting rate**: how fast learned pairs fade, as a fitted curve.
3. **Working memory capacity**: how much can be held while doing something else.

All three are stable within a person and differ between people. See `docs/research.md`, section "Learning rate is a measurable trait; style is not".

## Material

- Pseudoword to English pairs, for example `vosk` to `ladder`. Pseudowords are new to everyone, so prior knowledge and native language matter less.
- English targets are common concrete nouns, so non-native speakers can take part.
- Pseudowords are generated from fixed syllable rules and checked against an English word list, so none is a real word.

## Learning rate

- Based on Zerr et al. 2018, Psychological Science 29(9): learning efficiency from repeated study and test of paired associates.
- 2 learning sessions on different days, 24 pairs each, 48 in total.
- Each round: study every pair still unlearned for a fixed 4 seconds, then a cued recall test.
- A pair is learned after its first correct recall. Rounds continue until all are learned or 8 rounds pass.
- Score: mean rounds to learn a pair, and the learning curve across rounds.
- Two sessions give two scores, a first check of reliability.

## Forgetting rate

- Each learned pair is tested once, at 10 minutes, 1, 3, 7, 14 or 30 days. 8 pairs per delay.
- The real gap is recorded, so a late check still counts.
- Fit a power curve `R(t) = (1 + F t / S) ^ -0.5`, with F = 19/81, as in FSRS. S is stability: days until recall falls to 90%.
- Report S with a bootstrap interval, plus recall per delay with Wilson intervals.
- Also report whether faster learners forget more slowly, across the 48 pairs.

## Working memory capacity

- Automated operation span, as described in Conway et al. 2005, Psychonomic Bulletin and Review 12.
- Each trial: solve a simple equation as true or false, then see a letter. After 3 to 7 such steps, recall the letters in order.
- Score: partial-credit span, as recommended in Conway et al. 2005.
- Plus a short forward digit span, by eye, as a simple-span reference.
- About 10 minutes, on learning day 1. Repeated once at the end to see the practice effect.

## Results page

- Learning rate, stability S and operation span, each with its range.
- Plain-language notes on what each number means and what it does not mean.
- Export of raw data as JSON.

## Out of scope

- Channel comparison (heard against seen) and material comparison. They need many more items and come in task 002.
- Accounts and hosting.

## Open questions

1. Pseudoword pairs or real foreign words, such as Swahili to English? Real words feel more useful but some people may know them.
2. 4 seconds per pair is a guess. Zerr's exact timing was not checked.
3. Should accuracy on the equations be required above 85%, as is common for operation span, or only reported?
