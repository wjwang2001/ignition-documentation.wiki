Each HandData consists of
- two floats _sb_, _bb_ corresponding to the size of the blinds
- an int _numPlayers_ indicating how many players were dealt cards
- a dictionary _seatToStackSizes_ from position to stack sizes
- a dictionary _seatToHoleCards_ from position to hole cards
- 4 Streets corresponding to preflop, flop, turn, and river

Each Street consists of
- a string _board_
- an array _history_
- an array _position_
- an array _action_
- an array _sizing_
- a float _pot_

Here is an example HandData:
- 0.02 0.05
- 6
- {'UTG+2': 4.94, 'Dealer': 1.21, 'Small Blind': 3.04, 'Big Blind': 5.0, 'UTG': 6.18, 'UTG+1': 3.59}
- {'UTG+2': ('9s', '9d'), 'Dealer': ('4s', '5c'), 'Small Blind': ('7c', 'As'), 'Big Blind': ('3h', '5h'), 'UTG': ('7d', 'Kd'), 'UTG+1': ('Ts', 'Kh')}
- STREET
    - [board](preflop: no community cards yet)
    - ['UTG : Raises $0.15 to $0.15', 'UTG+1 : Folds', 'UTG+2 : Raises $0.45 to $0.45', 'Dealer : Folds', 'Small Blind : Folds', 'Big Blind  [ME] : Folds', 'UTG : Calls $0.30 ']
    - ['UTG', 'UTG+1', 'UTG+2', 'Dealer', 'Small Blind', 'Big Blind', 'UTG']
    - ['Raise', 'Fold', 'Raise', 'Fold', 'Fold', 'Fold', 'Call']
    - [0.15, 0, 0.45, 0, 0, 0, 0.3]
    - 0.97
- STREET
    - *** FLOP *** [6h 7h 4d]
    - ['UTG : Checks', 'UTG+2 : Bets $0.33 ', 'UTG : Calls $0.33 ']
    - ['UTG', 'UTG+2', 'UTG']
    - ['Check', 'Raise', 'Call']
    - [0, 0.33, 0.33]
    - 1.63
- STREET
    - *** TURN *** [6h 7h 4d] [2h]
    - ['UTG : Checks', 'UTG+2 : Bets $0.78 ', 'UTG : Calls $0.78 ']
    - ['UTG', 'UTG+2', 'UTG']
    - ['Check', 'Raise', 'Call']
    - [0, 0.78, 0.78]
    - 3.19
- STREET
    - *** RIVER *** [6h 7h 4d 2h] [Jd]
    - ['UTG : Checks', 'UTG+2 : Checks']
    - ['UTG', 'UTG+2']
    - ['Check', 'Check']
    - [0, 0]
    - 3.19