Each Hand object consists of
- self.numPlayers = 0
- self.seatToHoleCards = {}
- 4 Street objects

6
{'UTG+2': ('9s', '9d'), 'Dealer': ('4s', '5c'), 'Small Blind': ('7c', 'As'), 'Big Blind': ('3h', '5h'), 'UTG': ('7d', 'Kd'), 'UTG+1': ('Ts', 'Kh')}
board
['UTG : Raises $0.15 to $0.15', 'UTG+1 : Folds', 'UTG+2 : Raises $0.45 to $0.45', 'Dealer : Folds', 'Small Blind : Folds', 'Big Blind  [ME] : Folds', 'UTG : Calls $0.30 ']
['UTG', 'UTG+1', 'UTG+2', 'Dealer', 'Small Blind', 'Big Blind', 'UTG']
['Raise', 'Fold', 'Raise', 'Fold', 'Fold', 'Fold', 'Call']
[0.15, 0, 0.45, 0, 0, 0, 0.3]
*** FLOP *** [6h 7h 4d]
['UTG : Checks', 'UTG+2 : Bets $0.33 ', 'UTG : Calls $0.33 ']
['UTG', 'UTG+2', 'UTG']
['Check', 'Raise', 'Call']
[0, 0.33, 0.33]
*** TURN *** [6h 7h 4d] [2h]
['UTG : Checks', 'UTG+2 : Bets $0.78 ', 'UTG : Calls $0.78 ']
['UTG', 'UTG+2', 'UTG']
['Check', 'Raise', 'Call']
[0, 0.78, 0.78]
*** RIVER *** [6h 7h 4d 2h] [Jd]
['UTG : Checks', 'UTG+2 : Checks']
['UTG', 'UTG+2']
['Check', 'Check']
[0, 0]