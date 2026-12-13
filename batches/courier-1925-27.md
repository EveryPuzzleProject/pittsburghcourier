# Batch courier-1925-27: through the pipeline (2026-12-13)

All fifteen saved Pittsburgh Courier crosswords, 1925-01-17 to 1927-11-05, went through blitz's run (`blitz drive`,
blitz design/rethink.md and design/run-driver.md), each as far as it honestly goes. Nothing is uploaded to the review
site and no edition is published: both wait for the owner.

**Result: 1 shipped (clean), 4 waiting on a person's calls, 6 held (4 with no key saved, 2 for shape), 4 counted
and not linked.**

The run set the paper up as the Afro-American's run was: count, map, pair, then two blind Opus readers per puzzle. The
answer grids were linked by the pipeline's pairing, never by hand. One key grid the finder missed (the 1925-04-11
"Village Church" answer) was drawn by its corners and size (`rules/grids.tsv`), with the black squares taken from the
pixels.

| Date | Puzzle | State | Why |
|---|---|---|---|
| **1925-01-17** | No. 1 (home-made, hand-written numbers) | **shipped** (clean) | key on 01-24; 298 of 298 values agreed; `Number: 1` from its heading and no Author, both by the paper's rules (below) |
| 1925-01-24 | No. 2 (Western Newspaper Union) | held: no key | its key would be on 01-31, which is not saved (the 02-07 page answers No. 3, not No. 2) |
| 1925-02-07 | No. 4, 13x13 with cut-off corners | waiting | two downs both printed as 18 or 19 ("Wood of the agalloch"): the readers placed it differently. A person decides misprint or reading. D45's clue has no box on the page. 2 calls settled by the adjudicator |
| 1925-02-14 | No. 5 | waiting | which heading line is the Title and which the Feature (the readers split them differently); D2 and D75 have no box on the page |
| 1925-02-21 | No. 6, 11x11 | held: shape | a printed 38 sits on a square that starts no word, so the printed 39-42 are standard 38-41; no clue 38 |
| 1925-02-28 | No. 7 | waiting | D3's clue has no box on the page (the trace found no OCR line for it); 233 of 233 values agreed |
| 1925-03-07 | No. 8 | waiting | D53's clue has no box on the page; 299 of 299 agreed. A22 prints MOULT for a MOULD clue (both readers flag a possible misprint) |
| 1925-03-14 | No. 9 | held: no key | its key would be on 03-21, not saved |
| 1925-04-04 | Village Church (children's picture puzzle) | held: shape, and its key | 1 Across is a printed one-letter clue (the steeple square); xd's numbering gives no slot there. Its key on 04-11 is a drawn grid whose blacks read poorly from the pixels (3 read): 9 squares disagree, so pairing holds it for a person to check (blitz #184). 130 of 130 values agreed |
| 1925-04-11 | The Grizzly Bear (picture) | counted | not linked: numbers-fit, 60% of the numbers read are start squares (needs 90%). The bear's outline is irregular and the finder's box is tight |
| 1925-04-18 | Peter Rabbit (picture) | counted | not linked: numbers-fit, 8 of 28 clue numbers found (29%, needs 40%); paired with its key on 04-25 |
| 1925-04-25 | The Apple Tree (picture) | held: no key | its key would be on 05-02, not saved |
| 1925-06-20 | The Scarecrow (picture) | counted | not linked: numbers-fit 33% (needs 40%); its key would be on 06-27, not saved |
| 1925-07-11 | The Pirate Ship (picture) | held: no key | its key would be on 07-18, not saved |
| 1927-11-05 | Red, White and Blue (C. M. Brown "Two in One", Diagram No. 15) | counted | not linked: one "DEFINITIONS" list with letter counts, so clues-text and numbers-fit both fail by construction; squares in three shades; no key saved |

The shipped puzzle's edition is made locally (`edition/`) and listed in shipped.tsv as not published.

## Rules this run added (rules/)

- **harvest.json, keys by era.** Pairing counts its window in saved issues, not weeks. The Courier's saved issues have
  gaps, so a window of 2 reached far past the next week. In the first pass the picture puzzles were paired with small
  grids 8 weeks to 2 years later. Four eras now:
  - Nos. 1-9: the key is in a later issue, window 2.
  - 04-04 to 04-18: window 1, because the next saved issue is the next week.
  - 04-25 to 07-11: window 0, because their next week is not saved.
  - 1927: the same issue, window 0.

  Re-paired with `harvest pair --force`.
- **run.json `headers_not_printed: Author`.** No 1925 puzzle names a maker. Nos. 2-9 print only "(© by Western
  Newspaper Union.)" and the picture puzzles nothing. Without this rule all five read puzzles waited on "no Author".
- **run.json `title_numbers` and `headers_not_printed: Title`**: Nos. 1-9 print only "CROSS WORD PUZZLE—NO. n" over each
  puzzle. A Title or Feature that is only this heading becomes `Number: n` (blitz #184). 01-17 was re-shipped as `Number: 1`.
- **grids.tsv**: the 04-11 Village Church key (a picture-shaped grid in its bounding rectangle, 8x13). The tool read
  only 3 black squares from the pixels. The readers take the shape from the page, so this touched only pairing.

## What went wrong, by stage

| Stage | What | Puzzles |
|---|---|---|
| layout (grid finder, xword-ocr 1.0.1) | the 04-11 key grid missed | 1, drawn |
| count: links check (numbers-fit) | picture puzzles: the tight box and few numbered lines fail the 40% and 90% thresholds | 04-11, 04-18, 06-20 |
| layout and map | 04-11's key on the 04-18 page seen by neither | 1, not drawn (the puzzle is not linked anyway) |
| count: links check | one definitions list with letter counts (a different puzzle kind) | 1927-11-05 |
| pair | the window counts saved issues, so a gap made it reach 8 weeks to 2 years ahead and match unrelated small grids | fixed by the era rules |
| keys not saved | 01-31, 03-21, 05-02, 06-27, 07-18 | 01-24, 03-14, 04-25, 06-20, 07-11 |
| shape (settle) | printed numbering xd cannot carry (a number on a non-start square; a one-letter clue) | 02-21, 04-04 |
| trace | a clue with no OCR line found for it: the reading has no box to point to | 02-07, 02-14, 02-28, 03-07 |
| header | a numbered series heading: the readers split Title and Feature differently | 02-14 |

## Cost and time

Measured from the subagents' own transcripts at Opus 5.5 list prices (`courier-1925-27.cost.tsv` has the operating rows):

| | Tasks | Dollars | Tokens |
|---|---|---|---|
| Maps (in the records) | 15 + 1 re-map | 4.55 | 5.2M |
| Map superseded (04-11, before its key was drawn) | 1 | 0.34 | 0.3M |
| Drawing the 04-11 key (half of one drawer subagent) | 0.5 | 0.29 | 0.6M |
| Readers | 14 (7 puzzles x 2) | 9.78 | 16.1M |
| Adjudicator | 1 | 0.25 | 0.3M |
| Driving session's share (15 of the session's 56 puzzles) | | 6.61 | 22M |
| **Total** | | **21.82** | |

Wall clock: about an hour of the session's three-paper run. The Courier's readers took about 20 minutes at three at a
time, alongside the Planet's.

## Decisions for a person

1. **The calls on the puzzle pages**: 02-07 (the 18/19 clue, D45), 02-14 (Title or Feature; D2, D75), 02-28 (D3), 03-07
   (D53; the MOULT misprint). Each is one or two calls. With them answered, those four ship.
2. **Shape**: 02-21 (the misplaced 38) and 04-04 (the one-letter 1 Across). Use the same answer as for the
   Afro-American's printed numbering.
3. **The picture puzzles** (04-11, 04-18, 06-20): confirm each map's link on the count page (as for the Afro-American's
   hand-ruled grids), or leave them counted. `blitz harvest confirm-link` (blitz #175) does it. 04-11's key is on the 04-18 page
   (puzzles.tsv), but neither the grid finder nor the map saw it; draw it once the link is confirmed.
4. **1927-11-05**: a C. M. Brown "Two in One" puzzle, a different kind (one definitions list, three shades of square).
   Leave it out of scope, or count it as a variant.
5. **The run rules**: the era windows and `headers_not_printed: Author` (rules/harvest.json, rules/run.json).
   Confirm them or take them out.
6. **Publishing**: the review-site upload and 01-17's edition.
7. **Keys to find**: 1925-01-31, 03-21, 05-02, 06-27, 07-18 (Nos. 2 and 9 and three picture puzzles).
