# SRP
## IP vs Blinds
| Line Frequency | Donk or Lead | Check/Check | Bet/Call | Bet/Fold | Bet/Raise |
| --- | --- | --- | --- | --- | --- |
| Flop (7466) | 924 | 2113 | 2218 | 1819 (41.1%) | 392 |
| Flop Bet (2210) | 132 | 1034 | 507 | 435 (41.7%) | 102 |
| Flop Bet Turn Check (1034) | 492 | 379 | 54 | 98 (60.1%) | 11 |
| Flop Bet Turn Bet (504) | 56 | 231 | 99 | 106 (48.8%) | 12 |

### Flop CBet
Often times, we would like to range CBet the flop for a small sizing. Not only is this GTO approved for certain board textures, but CBetting 1/3 pot is an auto-profit as it generates over 30% fold equity when it only needs 25%.

| Line Frequency | Donk or Lead | Check/Check | Bet | Bet/Call | Bet/Fold | Bet/Raise |
| --- | --- | --- | --- | --- | --- | --- |
| Flop (1571) | x | x | 1571 | 878 | 537 (34.2%) | 156 |
| Flop Bet (878) | 49 | 436 | 393 | 163 | 188 (47.8%) | 42 |
| Flop Bet Turn Check (436) | 186 (42.7%) | 168 | 82 | 26 | 51 (62.2%) | 5 |
| Flop Bet Turn Bet (163) | 17 | 60 | 86 | 40 | 39 (45.3%) | 7 |

In general, most CBet sizings are auto-profits as the OOP opponent who is calling wider than they are supposed to has to overfold the flop, or will be run over on future streets.

| Sizing | Bet/Call | Bet/Fold | Bet/Raise |
| --- | --- | --- | --- |
| non All-in | 2375 | 1967 | 428 |
| (0, 2/7) | 100 | 41 (24.7%) | 25 |
| (2/7, 3/7) | 878 | 537 (34.2%) | 156 |
| (3/7, 4/7) | 830 | 671 (41.0%) | 136 |
| (4/7, 6/7) | 448 | 502 (48.4%) | 87 |
| (6/7, 8/7) | 114 | 199 (59.2%) | 23 |
| (8/7, 11/7) | 3 | 11 | 0 |
| (11/7, ) | 1 | 4 | 0 |

### Turn CBet
If we compare the following turn CBet sizings after betting small on the flop, we see that sizing to 2/3 or 3/4 is an auto-profit, with a 2/3 CBet generating over 50% fold equity when it only needs 40%. On the other hand, an overbet does not necessarily generate the required fold equity to be an auto-profit. 

Turn sizing between 4/7 and 6/7 (e.g. 2/3 or 3/4)
| Line Frequency | Donk or Lead | Check/Check | Bet | Bet/Call | Bet/Fold | Bet/Raise |
| --- | --- | --- | --- | --- | --- | --- |
| Flop Bet (230) | x | x | 230 | 91 | 117 (50.9%) | 22 |
| Flop Bet Turn Bet (91) | 9 | 38 | 44 | 17 | 24 (54.5%) | 3 |

Turn sizing between 8/7 and 11/7 (i.e. overbet)
| Line Frequency | Donk or Lead | Check/Check | Bet/Call | Bet/Fold | Bet/Raise |
| --- | --- | --- | --- | --- | --- |
| Flop Bet (38) | x | x | 12 | 22 (57.9%) | 4 |
| Flop Bet Turn Bet (12) | 4 | 2 | 3 | 1 (16.7%) | 2 |

### River Barrelling
River vs Double Barrel
| Sizing | Bet/Call | Bet/Fold | Bet/Raise |
| --- | --- | --- | --- |
| non All-in | 92 | 97 | 13 |
| (0, 1/7) | 5 | 0 | 5 |
| (1/7, 3/7) | 18 | 5 | 1 |
| (3/7, 4/7) | 15 | 20 | 4 |
| (4/7, 6/7) | 33 | 43 | 6 |
| (6/7, 8/7) | 18 | 19 | 1 |
| (8/7, 11/7) | 2 | 6 | 1 |
| (11/7, ) | 1 | 3 | 0 |

# 3Bet Pots
| Line Frequency | Donk or Lead | Check/Check | Bet/Call | Bet/Fold | Bet/Raise |
| --- | --- | --- | --- | --- | --- |
| Flop (1496) | 144+15 | 288 | 18+513 | 7+370 (35.9%) | 106+35 |
| Flop Bet (513) | 27+6 | 198 | 9+114 | 8+103 (39.4%) | 26+22 |
| Flop Bet Turn Check (198) | 78+9 | 84 | 1+11 | 0+14 (51.9%) | 1 |
| Flop Bet Turn Bet (114) | 12+8 | 43 | 8+15 | 9+14 (45.1%) | 5 |

# Blind vs Blind
- start with more checking postflop

Since our range is much wider than the BB in addition to being OOP, we should frequently check instead of CBet the flop. However, assuming that the population is unaware and won't adjust to our wider range, CBetting can still be an auto-profit line. 

Here is the action distribution over the 1546 SB vs BB SRP hands in our sample data (as of 02/27/23): 
- Check (707)
- CBet (833)
- All-in (6)

Here is the sizing distribution over the 833 CBets:
| Size Interval | Primary Size | Fold | Call | Raise | All-in | Total |
| --- | --- | --- | --- | --- | --- | --- |
| All |  | 300 (~36%) | 443 | 89 | 1 | 833 |
| (0, 2/7)   | Min Bet | 7 (~18.4%) | 22 | 9 | 0 | 38 |
| (2/7, 3/7) | 1/3 Pot | 72 (~30%) | 136 | 31 | 1 | 240 |
| (3/7, 4/7) | 1/2 Pot | 138 (~37%) | 206 | 29 | 0 | 373 |
| (4/7, 5/7) | 2/3 Pot | 20 (~39%) | 28 | 3 | 0 | 51 |
| (5/7, 6/7) | 3/4 Pot | 34 (~40%) | 35 | 15 | 0 | 84 |
| (6/7, 8/7) |     Pot | 24 (~58.5%) | 15 | 2 | 0 | 41 |
| (8/7,    ) | Overbet | 5 (~83%) | 1 | 0 | 0 | 6 |

From the table above, betting 1/3 pot, 1/2 pot, and 3/4 pot seem to be auto-profits. It seems that for bet sizes ranging from 1/2 to 3/4 that the population's BB calling range is relatively static to the point that 2/3 pot and 3/4 pot are not auto-profits. 