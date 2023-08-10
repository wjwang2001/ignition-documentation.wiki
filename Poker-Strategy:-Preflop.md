# Opening Ranges
When opening, we employ a raise/fold strategy from all positions. While it is okay to have a limping strategy from SB according to GTO, we still opt for a raise/fold strategy from the SB due to the presence of high rake in addition to ease of implementation. According to GTO, we should be sizing down from EP and sizing up from LP. Sizing down from EP allows us to steal more cheaply, minimize the size of OOP pots when we get cold called, and save money when we fold to 3bets.

For our sample ranges, we will be opening to 2.2x from every position except the BU where we raise to 2.5x, and the SB where we raise to 3x.

| GTO Opening Ranges | Lojack | Hijack | Cutoff | Button | Small Blind | 
| --- | --- | --- | --- | --- | --- |
| [GTO Solve](https://forumserver.twoplustwo.com/15/poker-theory-amp-gto/quot-solved-quot-ranges-3bb-open-1801380/) (3x) | 16.2% | 20.2% | 26.6% | 39.2% | 44.3% | 
| GTOWizard* | 19.7% | 24.2% | 29.5% | 41.6% | 43.7% | 
| [AlvinTeachesPoker](https://www.youtube.com/watch?v=uo1UzkmBMvw&list=PLGgzTB3h9N5xn7q3_EUkQ6Iq8qUp5H__p&t=981s) | 19% | 24% | 28% | 54% | 50% | 
| Sample Ranges | 18.85% | 22.93% | 29.41% | 52.04% | 52.04% | 

*The GTOWizard solves we look at generally have the following parameters:
- 100BB deep (simple solutions)
- PokerStars 50NL rake structure (6BB Cap)
- GTO open sizes (2x, 2x, 2.3x, 2.5x, 3x)
- Smaller 3bet sizing (as opponents generally don't size up enough)

Keep in mind that [Ignition rake](https://www.ignitioncasino.eu/poker/poker-rake) is 5% up to $2.00 for 25NL and under (and a cap of $4.00 for 50-200 NL). This means that the max rake for 5NL is an absurd 40BB per pot (5% on any pot under 800BB) and the max rake for 25 and 50 NL is 8BB per pot (5% on any pot under 160BB), which is notably higher than the 50NL rake on PokerStars used for the GTOWizard solves.

## Sample Ranges
| Lojack | Hijack | Cutoff | Button |  
| --- | --- | --- | --- |
| <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/Sample_Ranges/RFI_LJ.png" width="200"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/Sample_Ranges/RFI_HJ.png" width="200"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/Sample_Ranges/RFI_CO.png" width="200"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/Sample_Ranges/RFI_BU.png" width="200"> |

# Facing Opens
When facing opens, we employ a 3bet/fold strategy except when defending the BB. While it is fine to call IP from the BU according to GTO, we play a 3Bet/fold strategy from the BU due to the presence of high rake in addition to ease of implementation.

Here are the opening ranges for the 5NL population in comparison to GTO. Note that the most common open size among the population is 3x rather than a smaller sizing like 2.5x. Note that against larger open sizes, we should play a 3bet/fold strategy from the BB as well.

The population tends to raise their premiums about 85-90% of the time, so we can inflate the RFI range by a factor of around 1.1 - 1.2. The population has a wider range from EP, whereas from late positions and the SB, they are not stealing enough.

| Population Opening Ranges | Lojack | Hijack | Cutoff | Button | Small Blind | 
| --- | --- | --- | --- | --- | --- |
| Population Ranges (VPIP) | 20.22% | 22.46% | 27.08% | 35.91% | 41.43% | 
| Population Ranges (RFI) | 15.97% | 18.11% | 22.87% | 31.22% | 31.41% | 
| Population RFI (15% Inflation) | 18.37% | 20.83% | 26.30% | 35.90% | 36.12% | 
| [GTO Solve](https://forumserver.twoplustwo.com/15/poker-theory-amp-gto/quot-solved-quot-ranges-3bb-open-1801380/) (3x) | 16.2% | 20.2% | 26.6% | 39.2% | 44.3% | 
| GTOWizard (2.5x) | 17.8% | 21.8% | 29.0% | 41.6% | 43.6% | 


## Defending OOP
Recall that the more callers there are, the tighter our ranges should be (don't fall for the concept of being "priced in") as you have to consider your equity against multiple people with decent strength ranges. 

| Facing Opens OOP (vs 2.5x) | Lojack | Hijack | Cutoff | Button | 
| --- | --- | --- | --- | --- |
| BB Call (GTOWizard) | 18.3% | 19.4% | 21.2% | 24.1% |
| BB 3Bet (GTOWizard) | 5.9% | 7.6% | 9.9% | 14.2% |
| SB 3Bet (GTOWizard) | 7.4% | 8.9% | 11.3% | 15.5% |


### Sample Ranges
Note that a large percentage of the population opens to 3x instead of 2.5x, which gives us worse pot odds to call. Given that the population's opening ranges are also tighter than the GTO 2.5x opening ranges, we should exploitatively be calling less from the BB against the population.

| Facing Population Opens OOP | Lojack | Hijack | Cutoff | Button | 
| --- | --- | --- | --- | --- |
| BB Defense (Tighter than GTO) | 16.14% | 18.25% | 21.57% | 27.30% |
| SB 3Bet | 7.84% | 8.90% | 11.16% | 12.22 - 14.78% |

| BB Defense | SB 3Bet | 
| --- | --- |
| <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/Sample_Ranges/BB_Defense.png" width="200"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/Sample_Ranges/3Bet_OOP_SB.png" width="200"> |




## 3Betting IP
| Facing Opens IP (vs 2.5x) | HJ vs LJ | CO vs LJ | BU vs LJ | CO vs HJ | BU vs HJ | BU vs CO |
| --- | --- | --- | --- | --- | --- | --- |
| 3Bet (GTOWizard) | 8.2% | 8.7% | 9.3% | 10.1% | 11.1% | 13.1% |
| Sample Range | 8.75% | 8.75% | 9.50% | 9.80 - 10.56% | 12.37% | 14.63% |

### Sample Range
<img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/Sample_Ranges/3Bet_IP.png" width="200">

# Facing 3Bets
In general, we want to have much tighter calling and 4Bet ranges against the population compared to GTO ranges. This is because the population has a tendency to overcall from every position when facing open raises. The population puts a lot of the GTO 3Betting range into their calling range, which mean their 3Betting range is much tighter than GTO.
| Facing Opens IP | HJ vs LJ | CO vs LJ | BU vs LJ | CO vs HJ | BU vs HJ | BU vs CO |
| --- | --- | --- | --- | --- | --- | --- |
| Population IP Call | 9.1% | 9.9% | 13.1% | 10.5% | 12.4% | 12.8% |

| Facing Opens OOP | Lojack | Hijack | Cutoff | Button | 
| --- | --- | --- | --- | --- |
| Population SB Call | 12.5% | 12.3% | 13.0% | 12.8% |
| Population BB Call | 24.9% | 27.1% | 29.6% | 28.6% |

## Defending OOP
The population tends to 3Bet their premiums about 75-80% of the time, so we can inflate the 3Bet range by a factor between 1.25 and 1.33. Even after inflation, the population is 3Betting much tighter than GTO, so we should generally give them a lot of respect, especially when they size over 3x.

| Facing 3Bets OOP | HJ vs LJ | CO vs LJ | BU vs LJ | CO vs HJ | BU vs HJ | BU vs CO |
| --- | --- | --- | --- | --- | --- | --- |
| Population 3Bet | 5.4% | 5.9% | 6.2% | 6.2% | 7.0% | 8.4% |
| Population 3Bet (30% Inflation) | 7.0% | 7.7% | 8.1% | 8.1% | 9.1% | 10.9% |
| GTOWizard 3Bet | 8.2% | 8.7% | 9.3% | 10.1% | 11.1% | 13.1% |

In terms of how much respect we should be giving our opponents, consider the following GTO LJ vs HJ 3Bet defense charts where the HJ has a 3Bet frequency of 8.2%, which is tighter than all but the HJ/CO vs BU 3Bet ranges. Given how strong our opponents' 3Betting ranges are, we should consider folding hands as strong as AQo, ATs, and TT.
| 100BB Deep | 200BB Deep | 
| --- | --- |
| <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/GTO_Ranges/4Bet_LJvsHJ_100BB.png" width="400"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/GTO_Ranges/4Bet_LJvsHJ_200BB.png" width="400"> |

## Defending IP
Again, the population tends to 3Bet their premiums about 75-80% of the time, so we inflate the 3Bet range by 30%. 

| Facing 3Bets IP | Lojack | Hijack | Cutoff | Button | 
| --- | --- | --- | --- | --- |
| Population SB 3Bet | 5.4% | 5.5% | 8.6% | 9.7% |
| Population BB 3Bet | 4.7% | 5.0% | 7.9% | 7.5% |

The population is generally pretty close to GTO in terms of frequency, although they don't 3Bet enough against HJ and especially against BU.

| Facing 3Bets IP | Lojack | Hijack | Cutoff | Button | 
| --- | --- | --- | --- | --- |
| Population SB 3Bet (30% Inflation) | 7.0% | 7.2% | 11.2% | 12.6% |
| GTOWizard SB 3Bet | 7.4% | 8.9% | 11.3% | 15.5% |
| Population BB 3Bet (30% Inflation) | 6.1% | 6.5% | 10.3% | 9.8% |
| GTOWizard BB 3Bet | 5.9% | 7.6% | 9.9% | 14.2% |

Since the population's 3Bet range from both the SB and BB is mostly linear, we can look at the responses of the LJ and CO against the linear GTO SB 3Bet ranges (in contrast to the GTO BB 3Bet range which has more polarization). Given how strong our opponents' 3Betting ranges are against EP, we should consider flatting hands as strong as AKo and QQ.

| LJ vs SB (7.4% SB 3Bet Range) | CO vs SB (11.3% SB 3Bet Range) | 
| --- | --- |
| <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/GTO_Ranges/4Bet_LJvsSB.png" width="400"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/GTO_Ranges/4Bet_COvsSB.png" width="400"> |

# Blind vs Blind
The RFI range for the SB should generally be pretty close to the RFI for the BU. In response, the BB should be [3Betting a polarized range](https://www.youtube.com/watch?v=a0a_rkvXgHU&list=PLGgzTB3h9N5xn7q3_EUkQ6Iq8qUp5H__p&t=113s). The sample range 3Bets 20.81% of hands and calls with 27.60% of hands. 

| GTOWizard | Sample Range | 
| --- | --- |
| <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/GTO_Ranges/3Bet_BBvsSB.png" width="400"> | <img src="https://github.com/wjwang2001/ignition-documentation/blob/main/Images/Sample_Ranges/3Bet_BBvsSB.png" width="400"> |

Note that the population's calling range is reasonable (about 32.7% of hands). However, the population 3Betting range is merged (about 10.5% of hands, 13.7% after 30% inflation) and not polarized. As a response from the SB, we can implement the following [exploits](https://www.youtube.com/watch?v=5vZySd9rhnM&list=PLGgzTB3h9N5xn7q3_EUkQ6Iq8qUp5H__p&t=97s):
- steal more from the SB
- overfold to BB 3Bets
- given our much wider range, we should also adjust postflop by checking more