# Aptis B1 practice papers: review against the real test

December 2026. Compares `aptis-b1-01` to `aptis-b1-15` with the real Aptis General paper (sources in [exam-formats.md](../exam-formats.md)). Measured with `npm run exams:difficulty` and a script over the exam JSON.

## Structure

| Skill     | Real test                                                         | Practice papers                    | Verdict          |
| --------- | ----------------------------------------------------------------- | ---------------------------------- | ---------------- |
| Core      | 25 grammar + 25 vocabulary items                                  | not modelled                       | missing          |
| Reading   | 5 + 10 (two ordering texts) + 7 + 7 = 29 items; Part 4 ~750 words | 5 + 5 + 7 + 7 = 24; Part 4 470-640 | close, shorter   |
| Listening | 13 + 4 + 4 + 4 = 25 items, each played twice                      | same                               | matches          |
| Writing   | 1-5 words x5, 20-30, 3 x 30-40, 40-50 + 120-150, one club         | same                               | matches          |
| Speaking  | 3 x 30 s; photo + 2 q; two photos + 2 q; photo + 3 q, 60 s + 120 s | same, but Part 4 has no photo      | matches, no photo |

## Difficulty of exams 01-10

The real test rises from A1 (Reading 1, Listening 1) to B2 (Reading 4, Listening 4). Exams 01-10 are harder than that ramp, and harder than every Cambridge B1 paper in the app:

- Difficulty score 2.2 to 3.7: the ten hardest papers of all 115. Cambridge B1 papers are around 0.
- Reading: 15.6-17.1 words per sentence and 10-17.5% of words outside the B1 list (exam 09: 17.5%). Listening: 13-15 words per sentence, 9-15% off-list.
- Cause: hobby themes with specialist words (glaze, kiln, archivist, upcycling, turntable, acid-free folders).
- Reading Part 1 is a B1 grammar cloze, always in the same order: gap 3 is a relative clause and gap 5 a phrasal verb in all ten exams. The real Part 1 is A1 sentence comprehension.

## Patterns that let a learner guess

- Listening Part 1: in 116 of the 124 clips that could be measured, the key is the last of the three options heard. "Choose the last thing said" scores about 90% without understanding the clip.
- Listening Part 3: eight of the ten exams use the same key order: Both, Man, Woman, Both.

## Exams 11-15

Written to fix the points above inside the current schema: everyday themes (study, shopping, health, environment, games), reading at 12-14 words per sentence, 4-6% off-list words, Reading Part 4 at about 590-620 words, Listening Part 1 keys in the first, middle or last position, Listening Part 3 key orders that differ from exam to exam, and Reading Part 1 testing meaning in context. Difficulty scores 0.1 to 0.8. Speaking photos are reused, with their credits, from Cambridge papers in this project (Wikimedia Commons was rate-limiting downloads).

## Still to do

1. Exams 01-10, Listening Part 1: move the key earlier in about half of the clips. This changes the scripts, so their generated audio becomes stale (`npm run tts` again).
2. Exams 01-10: simplify specialist vocabulary in Reading 3-4 and Listening 2-4, and vary Reading Part 1.
3. Reading Part 2: support two ordering texts (schema, renderer, scoring) to reach 29 items.
4. Speaking Part 4: optional photo on `monologue-topic`.
5. Core grammar and vocabulary component.
6. Blind-solve exams 11-15 with a fresh reader (`exam-tools sheet` and `grade`).
