# Difficulty Modes

All modes use the same deck, hand rankings, and betting rules. The opponent's choices are heuristics, not a poker solver.

- **Easy** makes more randomized calls and bets. It folds to a bet 25% of the time and bets after a check 45% of the time.
- **Medium** considers its own hole cards and the best hand it can make against the visible board. It uses a 0.24 calling threshold and a 0.68 betting threshold.
- **Hard** uses the same estimate with stricter thresholds: 0.32 to call and 0.58 to bet.

These values are implementation thresholds, not percentages of winning. Medium and Hard do not calculate equity by enumerating future cards.

## Information boundary

The decision function receives only the machine's two private cards and community cards visible so far. It is not passed the player's private cards. The player's cards are used to compare results after the hand ends.
