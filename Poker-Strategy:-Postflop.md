# SRP
## IP vs Blinds
| Line Frequency | Donk or Lead | Check/Check | Bet/Call | Bet/Fold | Bet/Raise |
| --- | --- | --- | --- | --- | --- |
| Flop (7466) | 924 | 2113 | 2218 | 1819 (41.1%) | 392 |
| Flop Bet (2210) | 132 | 1034 | 507 | 435 (41.7%) | 102 |
| Flop Bet Turn Check (1034) | 492 | 379 | 54 | 98 (60.1%) | 11 |
| Flop Bet Turn Bet (504) | 56 | 231 | 99 | 106 (48.8%) | 12 |

River vs Double Barrel
| Sizing | Bet/Call | Bet/Fold | Bet/Raise |
| --- | --- | --- | --- |
| non All-in | 85 | 89 | 12 |
| (0, 1/7) | 5 | 0 | 5 |
| (1/7, 3/7) | 17 | 5 | 1 |
| (3/7, 4/7) | 13 | 18 | 3 |
| (4/7, 6/7) | 32 | 40 | 6 |
| (6/7, 8/7) | 15 | 17 | 1 |
| (8/7, 11/7) | 2 | 5 | 1 |
| (11/7, ) | 1 | 3 | 0 |

CBet sizing between 2/7 and 3/7 (e.g. 1/3)
| Line Frequency | Donk or Lead | Check/Check | Bet/Call | Bet/Fold | Bet/Raise |
| --- | --- | --- | --- | --- | --- |
| Flop (1419) | x | x | 812 | 467 (32.9%) | 140 |
| Flop Bet (812) | 46 | 403 | 152 | 171 (47.1%) | 40 |
| Flop Bet Turn Check (403) | 172 (42.7%) | 159 | 21 | 46 (63.9%) | 5 |
| Flop Bet Turn Bet (152) | 14 | 56 | 39 | 36 (43.9%) | 7 |

Turn sizing between 4/7 and 6/7 (e.g. 2/3 or 3/4)
| Line Frequency | Donk or Lead | Check/Check | Bet/Call | Bet/Fold | Bet/Raise |
| --- | --- | --- | --- | --- | --- |
| Flop Bet (212) | x | x | 85 | 106 (50.0%) | 21 |
| Flop Bet Turn Bet (85) | 8 | 36 | 16 | 22 (53.7%) | 3 |

Turn sizing between 8/7 and 11/7 (i.e. overbet)
| Line Frequency | Donk or Lead | Check/Check | Bet/Call | Bet/Fold | Bet/Raise |
| --- | --- | --- | --- | --- | --- |
| Flop Bet (32) | x | x | 10 | 18 (56.3%) | 4 |
| Flop Bet Turn Bet (10) | 3 | 1 | 3 | 1 (16.7%) | 2 |

# 3Bet Pots

# Blind vs Blind
The RFI range for the SB should generally be pretty close to the RFI for the BU. In response, the BB should be [3betting a polarized range](https://www.youtube.com/watch?v=a0a_rkvXgHU&list=PLGgzTB3h9N5xn7q3_EUkQ6Iq8qUp5H__p&t=113s). 

The sample range consists of 22.32% of hands. 

| GTOWizard | Sample Range | 
| --- | --- |
| <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/3Bet_BBvsSB_GTOWizard.png" width="400"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/3Bet_BBvsSB.png" width="400"> |

However, the population 3betting range is merged, so as a response from the SB, we can implement the following [exploits](https://www.youtube.com/watch?v=5vZySd9rhnM&list=PLGgzTB3h9N5xn7q3_EUkQ6Iq8qUp5H__p&t=97s):
- steal more from the SB
- overfold to BB 3bet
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