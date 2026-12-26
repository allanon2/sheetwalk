# Where the count drifts, and why

[jury](https://github.com/RaduGoga/jury) by RaduGoga joined the counts of four projects and showed where ours drifts: on
PHerc. Paris 4 it is two windings short near the rim, on PHerc. 0139 up to five windings long
([README](../README.md#how-right-is-it)). This page tells what we found on 26 December 2026 when we looked for the reason,
and which repairs did not work. The released windings are as they were.

In short: where sheets are pressed together, two clearly seen sheets sometimes get one number, for the program trusts its links
along sheets about twice as much as they deserve. Weights that follow from the measured errors repair most of it on PHerc.
Paris 4 and make it worse on PHerc. 0139, so nothing was changed. The rates below may help others who count.

The joined count stands for the truth here. It is not the truth: ours is one of the four counts in it, and where all four
are weak it has errors of its own. On PHerc. 0139, beyond winding 64, it gives one number to both sides of 4 % of the gaps.
Ours puts one winding there, and those gaps are 0.94 times as wide as the single gaps around them. So read the tables below
as one joined opinion against ours.

## Two sheets that count as one

A ray crosses the sheets one after the other. Where the crossing is clear, the count should rise by one from sheet to sheet.
Sometimes it does not: both sheets are clearly seen, one step apart, and still get the same number, as if they were the two
layers of one split sheet. On five slabs of PHerc. Paris 4 (slices 12,096 to 13,056):

| our windings | clear pairs of steps in which the middle sheet has no number of its own |
|---|---:|
| 8 to 31 | 0.1 to 0.7 % |
| 32 to 39 | 1.8 to 5.0 % |
| 40 to 55 | 0.1 to 1.1 % |
| 56 to 59 | 20.5 % |
| 60 to 67 | 7.0 to 7.7 % |
| 68 to 71 | 13.3 % |
| 72 to 79 | 2.0 % |
| 80 to 91 | 12.0 to 17.4 % |
| 92 to 123 | 0.0 to 6.6 % |

Are they two sheets or one? They can be weighed: papyrus is brighter than air, so the brightness above that of air, summed
from crossing to crossing, is the weight of what lies between. Each of the 12,872 pairs was held against the 60 single sheets
nearest to it. Of single sheets 10 % weigh more than one and a half, of two clear neighbours 87 %, of these pairs, by belt, 55
to 91 %. So more than half of them are two sheets, and a winding is lost there. It happens on all sides of the scroll and at
the windings where the joined count begins to differ from ours.

The wide gap between our windings 100 and 101, which looks like a lost winding too, is none: the scan shows air there, all
around the scroll.

## How often is each link wrong?

The count is the set of numbers that contradicts the links between crossings the least, each with its weight
([how it works](how_it_works.md)). By the joined count, on the same five slabs:

| link | share of its kind | wrong |
|---|---:|---:|
| along a sheet, no clear gap on either side of the worse end | 28 % | 9.0 % |
| along a sheet, a clear gap on one side, one to five votes | 39 % | 4.8, 2.9, 2.3, 2.0, 1.7 % |
| along a sheet, clear gaps on both sides, two to five votes | 33 % | 2.6, 1.3, 1.0, 0.7 % |
| one winding along a ray, score below 0.9 | 13 % | 2.5 % |
| one winding along a ray, score 1.1 to 1.2 | 17 % | 4.5 % |
| one winding along a ray, score above 1.4 | 9 % | 12.2 % |

Two thirds of all wrong links along sheets are those without any clear gap beside them. By these rates the program trusts the
links along sheets about twice as much as they deserve beside the steps along rays (4 to 10 against 0.5 to 4).

## What a reading is worth

This may help others who count windings from the same model. A ray reads the gap between two crossings as one winding, as
two, or gives no answer. How often, for gaps that hold one or two windings by the joined count? From one ray in twelve of 60
slabs of PHerc. Paris 4 (slices 6,144 to 17,664) and 38 of PHerc. 0139 (1,152 to 8,448):

| | PHerc. Paris 4, up to 56 | beyond | PHerc. 0139, up to 64 | beyond |
|---|---:|---:|---:|---:|
| gaps | 283,318 | 772,846 | 201,595 | 134,684 |
| that hold no winding, one, two, three (%) | 1.1, 84, 12, 2 | 1.8, 69, 23, 5 | 1.3, 83, 14, 2 | 4.1, 69, 21, 5 |
| one winding: read as one, no answer (%) | 79, 21 | 60, 40 | 70, 30 | 46, 53 |
| two windings: read as one, as two, no answer (%) | 13, 11, 76 | 12, 6, 82 | 8, 25, 67 | 5, 14, 81 |

Where there is no answer, the density of the model still says something. For two windings against one, as the logarithm of how
much more often it occurs, by the windings that the density puts into the gap:

| density | 0.6 to 0.9 | to 1.2 | to 1.5 | to 1.8 | to 2.2 | to 2.7 |
|---|---:|---:|---:|---:|---:|---:|
| PHerc. Paris 4, up to 56 | -0.7 | 0.4 | 1.3 | 1.6 | 2.3 | 3.1 |
| beyond | -1.1 | -0.3 | 0.4 | 0.9 | 1.7 | 2.5 |
| PHerc. 0139, up to 64 | -1.1 | 0.0 | 0.8 | 1.5 | 2.2 | 2.8 |
| beyond | -1.6 | -0.7 | 0.1 | 0.8 | 1.6 | 2.4 |
| what the program uses | -0.6 | -0.1 | 0.5 | 1.0 | 1.9 | 2.9 |

The program uses one row for all scrolls and all belts. Near the core it could trust the density more, near the rim it
should trust it less, and the two scrolls differ.

## What we tried

Every setting was counted anew on both scrolls, without the recounts: 25 slabs of PHerc. Paris 4 (slices 6,144 to 10,944) and
38 of PHerc. 0139 (1,152 to 8,448). The rates of the links come from other slabs of PHerc. Paris 4 (12,096 to 13,056).

By the marks of people on PHerc. Paris 4, a share of points for patches and fibres, of pairs for the others:

| setting | verified patches | fibres | strips | counted rows |
|---|---:|---:|---:|---:|
| in use | 89.3 % | 69.8 % | 95.5 % | 94.2 % |
| A: links along sheets half as strong, steps along rays by the rates above | 89.5 % | 69.3 % | 94.5 % | 95.0 % |
| B: A, but every step along a ray weighs what the counts of readings say | 87.8 % | 66.9 % | 94.3 % | 93.0 % |
| C: A, but two clear neighbours never count as one | 88.3 % | 67.1 % | 93.3 % | 95.1 % |
| D: A, but no answer says less where many gaps around have none | 87.5 % | 66.2 % | 95.7 % | 92.6 % |
| E: in use, with the last change of D alone | 89.4 % | 68.5 % | 95.2 % | 93.5 % |

By the joined count: pairs of crossings on one ray that have as many windings between them as there, if that puts 3 to 10, 10
to 25 or 25 to 50 between them, and in brackets the windings too many, on average. Near the rim (beyond winding 104): by how
many windings most points differ.

| setting | Paris 4: 3 to 10 | 10 to 25 | 25 to 50 | near the rim | 0139: 3 to 10 | 10 to 25 | 25 to 50 | near the rim |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| in use | 59 % (−0.2) | 37 % (−0.8) | 15 % (−1.8) | −5 | 77 % (+0.1) | 61 % (+0.3) | 34 % (+0.8) | +2 |
| A | 64 % (−0.1) | 48 % (−0.3) | 30 % (−0.8) | −2 | 67 % (+0.3) | 46 % (+0.9) | 20 % (+2.3) | +7 |
| B | 60 % (+0.1) | 44 % (+0.1) | 37 % (+0.1) | 0 | 66 % (+0.4) | 46 % (+1.0) | 18 % (+2.5) | +7 |
| C | 62 % (0.0) | 49 % (+0.1) | 39 % (+0.1) | 0 | 67 % (+0.3) | 46 % (+0.9) | 19 % (+2.4) | +7 |
| D | 63 % (−0.1) | 49 % (−0.3) | 32 % (−0.6) | −1 | 66 % (+0.3) | 46 % (+0.9) | 19 % (+2.4) | +7 |
| E | 60 % (−0.2) | 39 % (−0.7) | 17 % (−1.6) | −4 | 70 % (+0.3) | 50 % (+0.7) | 22 % (+1.8) | +5 |

How far the count is off near the rim hangs on small things. The released count of PHerc. Paris 4, from the whole scroll and
with its recounts, is two short there, the same weights on these 25 slabs alone five; the released count of PHerc. 0139 is
five too long, on these 38 slabs two.

Setting A looked like the repair. On PHerc. Paris 4 it loses two windings instead of five, counted rows and patches gain, and
all tests of the program pass. On PHerc. 0139 it counts seven too many instead of two. So do all others that trust the sheets
less, and E counts five too many. **So the weights stay as they are.** Had we asked one scroll only, we would have published A.

Also without gain:

- A second round of the last step, in which all numbers may still move: nothing changes.
- Weights learned from the balance of forces in 24,000 cells of both scrolls: the last step did not end within eleven minutes
  (in use: three).
- A small network that looks at the scan where a ray gives no answer, 135,637 gaps: 68.9 % right, against 65.8 % by the density
  alone.
- The weight of what lies between two crossings, as a second opinion on how many windings it is: it finds lost sheets, but where
  a ray gives no answer it adds nothing to the density, and from core to rim the weight of a sheet falls by a fifth.

What would help: marks made by people beyond winding 59 of PHerc. 0139, where the published windings end. Without them nobody
can tell there which count is right. Until then, trust the order of windings that lie close together, not a difference of
numbers across the belts in the first table.

