# Rules and Gameplay

CLI Poker is a simplified, fixed-bet, heads-up Texas Hold’em game. It does not model blinds, raises, or side pots.

## A hand

Each player receives two private cards. The board is dealt as a three-card flop, then a turn and a river. The best five-card hand from a player's two cards and the five community cards wins at showdown. Standard poker hand categories apply, from high card through straight flush; ace can be low in a five-high straight.

## Betting

Each street has one fixed bet amount: pre-flop $10, flop $20, turn $30, and river $40. When no bet is outstanding, the player can check, bet the street amount, or fold. A player bet is either called or folded to by the machine. If the machine checks, the hand advances. If the machine bets after a player check, the player can call or fold. There are no additional raises on a street.

The pot display tracks contributions made during the hand; the game does not maintain a bankroll between hands.

## Results and fold review

A showdown compares both players' best five-card hands, including tie breakers. If a player folds, the game completes the board and reveals both hands as hindsight. Those remaining cards were not available at the time of the fold, so the review is not evidence that folding was a mistake.
