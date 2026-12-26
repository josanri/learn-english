# Aptis B1 practice papers: review against the real test

December 2026. Compares `aptis-b1-01` to `aptis-b1-15` with the real Aptis General paper (sources in [exam-formats.md](../exam-formats.md)). Measured with `npm run exams:difficulty` and a script over the exam JSON.

The historical difficulty figures below used an earlier version of the metric, which omitted the paragraphs in heading-matching tasks. For current scores, see [exam-difficulty.md](exam-difficulty.md), regenerated with those paragraphs included.

## Structure

| Skill     | Real test                                                         | Practice papers                    | Verdict          |
| --------- | ----------------------------------------------------------------- | ---------------------------------- | ---------------- |
| Core      | 25 grammar + 25 vocabulary items                                  | not modelled                       | missing          |
| Reading   | 5 + 10 (two ordering texts) + 7 + 7 = 29 items; Part 4 ~750 words | 5 + 5 + 7 + 7 = 24; Part 4 470-640 | close, shorter   |
| Listening | 13 + 4 + 4 + 4 = 25 items, each played twice                      | same                               | matches          |
| Writing   | 1-5 words x5, 20-30, 3 x 30-40, 40-50 + 120-150, one club         | same                               | matches          |
| Speaking  | 3 x 30 s; photo + 2 q; two photos + 2 q; photo + 3 q, 60 s + 120 s | same, but Part 4 has no photo      | matches, no photo |

## Difficulty of exams 01-10

The real test rises from A1 (Reading 1, Listening 1) to B2 (Reading 4, Listening 4). Before the December 2026 revision, exams 01-10 were harder than that ramp, and harder than every Cambridge B1 paper in the app:

- Difficulty score 2.2 to 3.7: the ten hardest papers of all 115. Cambridge B1 papers are around 0.
- Reading: 15.6-17.1 words per sentence and 10-17.5% of words outside the B1 list (exam 09: 17.5%). Listening: 13-15 words per sentence, 9-15% off-list.
- Cause: hobby themes with specialist words (glaze, kiln, archivist, upcycling, turntable, acid-free folders).
- Reading Part 1 is a B1 grammar cloze, always in the same order: gap 3 is a relative clause and gap 5 a phrasal verb in all ten exams. The real Part 1 is A1 sentence comprehension.

## Patterns that let a learner guess

- Listening Part 1: in 116 of the 124 clips that could be measured, the key is the last of the three options heard. "Choose the last thing said" scores about 90% without understanding the clip.
- Listening Part 3: eight of the ten exams use the same key order: Both, Man, Woman, Both.

## Revision of exams 01-10 (December 2026)

- Reading Part 1: a new everyday letter in each exam that tests meaning in context (adjectives, verbs, nouns, a few collocations), with keys in varied positions. The fixed relative-clause and phrasal-verb gaps are gone.
- Listening Part 1: about seven clips per exam rewritten so the key is said first or in the middle. All three options are still heard, and the explanations were updated. The crude audit now finds the key last in 3-8 of 13 clips, as in exams 11-15.
- Listening Part 3: each exam has its own key order now (01 WMWB, 02 MMWB, 03 BMWM, 04 MMBB, 05 BMWW, 06 BMBW, 07 BMBW, 08 BWWB, 09 WMBB, 10 BMBB). The turns were edited so each opinion is clear in the script.
- Every sentence over about 23 words in Reading 2-4 and Listening 2-4 was split, and the rarest words were replaced (for example kiln, emissions, invoices, chaperone, dynamo, acid-free).
- Result: difficulty score 1.8 to 3.3 (was 2.2 to 3.7). Reading 14-15.4 words per sentence (was 15.6-17.1), Listening 11.2-12.2 (was 13-15). Off-list words: Reading 9.7-15%, Listening 8-13.6%.
- What is still harder than exams 11-15: the topic words of the hobby themes (exam 09, furniture restoration, is the hardest at 3.3). Lowering that further would mean changing the themes.
- The generated audio of every recording whose script changed was removed (107 files). Those recordings use the browser speech synthesis; the 53 unchanged recordings keep their audio.

## Exams 11-15

Written to fix the points above inside the current schema: everyday themes (study, shopping, health, environment, games), reading at 12-14 words per sentence, 4-6% off-list words, Reading Part 4 at about 590-620 words, Listening Part 1 keys in the first, middle or last position, Listening Part 3 key orders that differ from exam to exam, and Reading Part 1 testing meaning in context. Difficulty scores 0.2 to 1.2. Speaking photos are reused, with their credits, from Cambridge papers in this project (Wikimedia Commons was rate-limiting downloads).

## Still to do

1. Optionally, replace the most specialist themes of exams 01-10 (09 furniture restoration, 02 urban gardening, 06 vinyl records) with everyday ones.
2. Reading Part 2: support two ordering texts (schema, renderer, scoring) to reach 29 items.
3. Speaking Part 4: optional photo on `monologue-topic`.
4. Core grammar and vocabulary component.
5. Blind-solve exams 11-15 with a fresh reader (`exam-tools sheet` and `grade`).

## Exams 16-20 (December 2026 follow-up)

- Use the existing themes as the display titles; the exam IDs and all item IDs and answer indices are unchanged.
- Reading Part 4 now has 702-772 words across the seven paragraphs. Its extra heading is related to a minor detail rather than an unrelated topic. Long sentences and less familiar vocabulary were simplified where appropriate.
- Revised several Reading Part 1 distractors and explanations, and clarified a Reading Part 3 statement. Added an instruction to put each short registration answer on its own numbered line.
- All listening recordings and their scripts are unchanged, so generated audio remains valid. Listening Part 1 was checked against the scripts; a fresh complete blind solve and audio playback review remain outstanding.
- Fixed the difficulty calculator to include `part.paragraphs` and regenerated the report for all 120 exams. The new scores are not directly comparable with the historical scores above.
- The remaining format differences (two independent ordering texts, separate writing inputs, photo in Speaking Part 4 and Core) require engine/schema work shared across the Aptis catalogue. They are not represented as complete in these five papers.
