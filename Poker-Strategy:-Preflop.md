# Opening Ranges
While it is okay to have a limping strategy from SB according to GTO, we opt for a raise/fold strategy from the SB due to the presence of high rake in addition to ease of implementation. According to GTO, we should be sizing down in EP and sizing up in CO and BU. However, it is also fine to just use a raise size of 2.5x for every position except the SB where we are always opening to 3x given that we are OOP to the BB.

| Position | Lojack | Hijack | Cutoff | Button | Small Blind | 
| --- | --- | --- | --- | --- | --- |
| [GTO Solve](https://forumserver.twoplustwo.com/15/poker-theory-amp-gto/quot-solved-quot-ranges-3bb-open-1801380/) (3x) | 16.2% | 20.2% | 26.6% | 39.2% | 44.3% | 
| GTOWizard (2.5x) | 18.0% | 22.1% | 29.2% | 42.5% | 43.6% | 
| [AlvinTeachesPoker](https://www.youtube.com/watch?v=uo1UzkmBMvw&list=PLGgzTB3h9N5xn7q3_EUkQ6Iq8qUp5H__p&t=981s) | 19% | 24% | 28% | 54% | 50% | 
| Sample Ranges | 18.85% | 22.93% | 29.41% | 52.04% | 52.04% | 

## Sample Ranges
| Lojack | Hijack | Cutoff | Button |  
| --- | --- | --- | --- |
| <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/RFI_LJ.png" width="200"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/RFI_HJ.png" width="200"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/RFI_CO.png" width="200"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/RFI_BU.png" width="200"> |

# Facing Opens
In general, we do not want to have a cold call range except when defending the BB. While it is fine to call IP from the BU according to GTO, we play a 3bet/fold strategy from the BU due to the presence of high rake in addition to ease of implementation.

Here are the ranges for the general population in comparison to GTO. Note that the most common open size among the population is 3x rather than a smaller sizing like 2.5x.

| Opening Ranges | Lojack | Hijack | Cutoff | Button | Small Blind | 
| --- | --- | --- | --- | --- | --- |
| Population Ranges (VPIP) | 20.22% | 22.46% | 27.08% | 35.91% | 41.43% | 
| Population Ranges (RFI) | 15.97% | 18.11% | 22.87% | 31.22% | 31.41% | 
| Population RFI (15% Inflation) | 18.37% | 20.83% | 26.30% | 35.90% | 36.12% | 
| [GTO Solve](https://forumserver.twoplustwo.com/15/poker-theory-amp-gto/quot-solved-quot-ranges-3bb-open-1801380/) (3x) | 16.2% | 20.2% | 26.6% | 39.2% | 44.3% | 
| GTOWizard (2.5x) | 18.0% | 22.1% | 29.2% | 42.5% | 43.6% | 

The population tends to raise their premiums about 85-90% of the time, so when we can inflate the RFI range by a factor between 1.1 and 1.2. We can see that the population has a wider range from EP, whereas from late positions and the SB, they are not stealing nearly enough.

## Defending OOP
| GTO (vs 2.5x Open) | Lojack | Hijack | Cutoff | Button | 
| --- | --- | --- | --- | --- |
| BB Call | 18.3% | 19.4% | 21.2% | 24.1% |
| BB 3Bet | 5.9% | 7.6% | 9.9% | 14.2% |
| SB 3Bet | 7.3% | 8.7% | 11.1% | 15.1% |

Note that a large percentage of the population opens to 3x instead of 2.5x, which gives us worse pot odds to call. Given that the population's opening ranges are also tighter than the GTO 2.5x opening ranges, we should generally be calling less from the BB against the population.

| Sample Ranges (Tighter) | Lojack | Hijack | Cutoff | Button | 
| --- | --- | --- | --- | --- |
| BB Defense | 16.1% | 18.3% | 21.6% | 27.3% |
| SB 3Bet | 7.84% | 8.90% | 11.16% | 12.22%-14.78% |

### Sample Ranges
Recall that the more callers there are, the tighter our ranges should be (don't fall for the concept of being "priced in") as you have to consider your equity against multiple people with decent strength ranges.

| GTOWizard | Sample Range | 
| --- | --- |
| <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/BB_Defense.png" width="200"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/3Bet_OOP_SB.png" width="200"> |


## 3Betting IP
| GTO (vs 2.5x Open) | HJ vs LJ | CO vs LJ | BU vs LJ | CO vs HJ | BU vs HJ | BU vs CO |
| --- | --- | --- | --- | --- | --- | --- |
| 3Bet | 8.3% | 8.7% | 9.2% | 10.2% | 11.1% | 13.2% |
| Sample Range | 8.75% | 8.75% | 9.50% | 9.80%-10.56% | 12.37% | 14.63% |

<img src="https://github.com/wjwang2001/ignition-documentation/blob/main/3Bet_IP.png" width="200">

# Facing 3Bets
## Defending OOP
| Facing Open OOP | HJ vs LJ | CO vs LJ | BU vs LJ | CO vs HJ | BU vs HJ | BU vs CO |
| --- | --- | --- | --- | --- | --- | --- |
| Population Call | 9.1% | 9.9% | 13.1% | 10.5% | 12.4% | 12.8% |
| Population 3Bet | 5.4% | 5.9% | 6.2% | 6.2% | 7.0% | 8.4% |
| Population 3Bet (30% Inflation) | 7.0% | 7.7% | 8.1% | 8.1% | 9.1% | 10.9% |
| GTO 3Bet | 8.3% | 8.7% | 9.2% | 10.2% | 11.1% | 13.2% |

The population tends to raise their premiums about 75-80% of the time, so when we can inflate the RFI range by a factor between 1.25 and 1.33. We can see that the population is 3Betting much tighter than GTO, so we should generally give them a lot of respect, especially when they size up over 3x.

In terms of how much respect we should be giving our opponents, consider the following GTO HJ vs LJ 3Bet defense charts where the LJ has a 3Bet frequency of 9.1%. Note that in all positions except BU vs CO 3Bet, our opponent's range is tighter than the LJ range, so we should be massively overfolding compared to GTO.
| 100BB Deep | 200BB Deep | 
| --- | --- |
| <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/4Bet_LJ_vs_HJ_100BB.png" width="400"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/4Bet_LJ_vs_HJ_100BB.png" width="400"> |

## Defending IP
| GTO (vs 2.5x Open) | Lojack | Hijack | Cutoff | Button | 
| --- | --- | --- | --- | --- |
| SB 3Bet | 7.3% | 8.7% | 11.1% | 15.1% |
| BB 3Bet | 5.9% | 7.6% | 9.9% | 14.2% |
| BB Call | 18.3% | 19.4% | 21.2% | 24.1% |

| Population | Lojack | Hijack | Cutoff | Button | 
| --- | --- | --- | --- | --- |
| SB 3Bet | 5.4% | 5.5% | 8.6% | 9.7% |
| SB Call | 12.5% | 12.3% | 13.0% | 12.8% |
| BB 3Bet | 4.7% | 5.0% | 7.9% | 7.5% |
| BB Call | 24.9% | 27.1% | 29.6% | 28.6% |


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