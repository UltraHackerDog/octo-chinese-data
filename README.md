# The open data behind Octo Chinese

Data that the app Octo Chinese is built from, published because the work it
is made from asks for it: the words of the HSK vocabulary list with English
meanings, the stroke order of the characters in those words, and the example
sentences from Tatoeba with the name of everyone who wrote or translated one.

| Folder | What it holds | Licence |
|---|---|---|
| `words/` | 11,000 words of the HSK list (syllabus of November 2025) with level, reading, part of speech, traditional form and English meanings | CC BY-SA 4.0 for what comes from CC-CEDICT |
| `strokes/` | The stroke order of 3,088 characters, each stroke as a line of points | Arphic Public License |
| `sentences/` | 3,720 example sentences with their translations, authors and links | CC BY 2.0 France; a few translations CC0 1.0 |

`LICENSE.md` says exactly which licence covers which part. This is not an
official publication, and neither the exam body nor anyone named here endorses
it. The app's code, its recordings, and the sentences written for the app
itself are not here.

## The words

11,000 entries, one for each row of the official list.

| Level | Words |
|---|---|
| 1 | 300 |
| 2 | 200 |
| 3 | 500 |
| 4 | 1,000 |
| 5 | 1,600 |
| 6 | 1,800 |
| 7-9 | 5,600 |

Levels 7 to 9 are one list in the syllabus, so they are one level here.

- `words/words.jsonl`: one word a line, with every field and where each value
  came from.
- `words/words.csv`: the same words as a flat table: id, level, simplified,
  traditional, pinyin, part of speech, meanings.

10,997 entries have English meanings. 3 have
none, because the dictionary has no entry for the word under the list's
reading; nothing was made up to fill the gap.

### Where each part comes from

- **The words, their levels, readings and parts of speech:** the HSK
  syllabus of November 2025 (中文水平考试 HSK 考试大纲), Center for Language
  Education and Cooperation. Source: www.chinesetest.cn
- **The English meanings:** CC-CEDICT, https://cc-cedict.org/, published by
  MDBG. Changed for this file: only the entries of the words on the list are
  kept, each joined to its word. The meanings themselves are word for word.
- **The traditional forms:** the table at https://github.com/ivankra/hsk30
  where it has the word with the same reading, otherwise CC-CEDICT.

### What to know before relying on them

- The list was read out of the syllabus PDF by a program. The result was
  checked for its shape (every entry number once, the count in each level),
  not compared with the printed pages row by row.
- The list writes some words twice with a digit (会1, 会2). Each is an entry
  here; the digit is left out of `simplified` and kept in `official.word`.
- Some entries name a later level for another part of speech of the same
  word. The entry stays at its first level and `laterLevels` records the
  rest.
- The reading is the list's. Where the dictionary reads the word differently,
  the entry says so in `readingInDictionary`.
- The number in an `id` such as `L1-0002` is only a name. The level is in
  `level`.

## The strokes

`strokes/strokes.json` has 3,088 characters with 29,510 strokes:
every Chinese character in the words above.

`characters` gives each character its strokes in writing order. A stroke is
the list of points along its middle, from where the pen starts to where it
lifts. A point is `[x, y]`, each from 0 to 255, with 0,0 at the top left of
the character's box.

The data comes from Make Me a Hanzi, https://github.com/skishore/makemeahanzi,
file `graphics.txt`, which is derived from fonts of Arphic Technology Co., Ltd.
**It was changed on 17 December 2026:** only the characters of the word list
were kept; the outlines of the strokes were left out and only their middle
lines kept; y was turned to point down; every coordinate was rounded to one of
256 steps. On 20 December 2026 the result was written as the JSON file here.
No stroke was redrawn, reordered, added or removed.

Nobody has compared the stroke orders with a published standard, and which
country's standard they follow was not looked up.

## The sentences

`sentences/sentences.csv` has 3,720 Chinese sentences, each with an
English translation. They come from Tatoeba, https://tatoeba.org, where
432 people wrote or translated them. Thank you.

Each row names the words of the list the sentence stands beside in the app,
the sentence and its translation, and for both the author's user name on
Tatoeba, the sentence's page there and the licence. **No sentence was changed.**
A program picked them; nobody has read them all one by one.
