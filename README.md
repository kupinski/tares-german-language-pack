# Tares German Language Pack Source Notice

This folder contains generated German language-pack data for Tares.

## Files

- `words.txt`: Five-letter German words generated from wordfreq.
- `pack.json`: German language-pack metadata, including the keyboard layout,
  word length, supported script, and commonness fallback data.
- `wordRanks.json`: German Practical-mode commonness scores derived from
  `wordfreq`.
- `topWords.json`: Suggested starting words generated from the German word list
  and rank data.
- `LICENSE-CC-BY-SA-4.0.txt`: Creative Commons Attribution-ShareAlike 4.0
  International license text.

## Word-List Source

The German word list is generated directly from `wordfreq` 3.1.1:

- https://github.com/rspeer/wordfreq
- wordfreq code license: Apache-2.0
- wordfreq data license: Creative Commons Attribution-ShareAlike 4.0
  International and source-specific attribution requirements documented by the
  wordfreq project

Tares intentionally does not use the German Hunspell dictionary from
`wooorm/dictionaries`, because that dictionary is licensed upstream as
`GPL-2.0 OR GPL-3.0`.

## Tares Transformations

Generated on 2026-05-28 for Tares.

Tares loads the German `wordfreq` word list, keeps words with Zipf frequency
2.0 or higher, filters to five-letter alphabetic words, and filters to the
configured German language-pack letters. Tares then normalizes the remaining
Zipf frequencies to a 0-100 score within the pack and rounds scores to four
decimal places.

Generated output counts:

- `words.txt`: 11,488 words
- `wordRanks.json`: 11,488 ranked words
- `topWords.json`: 100 suggested opening words

## Distribution Note

The generated German language-pack data is distributed under Creative Commons
Attribution-ShareAlike 4.0 International. The commercial Tares app code is a
larger work and is licensed separately from this language-pack data.
