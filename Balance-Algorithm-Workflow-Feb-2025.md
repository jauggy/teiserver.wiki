The default balance algorithm `auto` will pick another algorithm based on the circumstance.

## There are no parties and no noobs
Balance algorithm chosen: `loser_picks`

The team with the lowest rating drafts the best player. Repeat until all players are drafted.

## There are no parties, no avoids, and at least one noob 
Balance algorithm chosen: `respect_avoids` or `split_noobs` (they both behave the same in this case)

First, set any noobs aside _(Noobs are defined [below](https://github.com/jauggy/teiserver/wiki/Balance-Algorithm-Workflow-Feb-2025#noob))_. The team with the least players (or lowest rating if tied) drafts the best player. Repeat until all experienced players are drafted. Finally, teams will draft the remaining noobs preferring lower uncertainty. 

## There is at least one OP party
Balance algorithm chosen: `split_noobs`

An OP party is defined as a party with that contains the two best players in the match.

First set aside any noobs not in a party. Next go through every combination and score it and pick the combination with the lowest score.
```
Score = Rating diff penalty + broken party penalty + standard deviation penalty + captain diff penalty

Rating diff penalty = difference in team ratings
Broken party penalty = num broken parties * party importance
Standard deviation penalty = difference in team s.d. * s.d. importance
Captain diff penalty = difference in captain ratings * captain importance
```

Values for importance can be viewed in the [code](https://github.com/beyond-all-reason/teiserver/blob/master/lib/teiserver/battle/balance/brute_force.ex).

Finally, draft remaining noobs preferring lower uncertainty.

_This algorithm will break parties if it cannot find a combination where team ratings, captain ratings, and team s.d. are close._

## There is at least one party or one avoid and no OP parties
Balance algorithm chosen: `respect_avoids`

First set aside any noobs not in a party. Next go through every combination and score it and pick the combination with the lowest score.

```
Score = Extreme rating diff penalty + Broken party penalty + Broken avoid penalty + Captain diff penalty + Rating diff penalty 

Extreme rating diff penalty = 0 if team ratings are within 10 points or 5%. Otherwise 10,000.
Broken party penalty = 1,000 * number of broken parties
Broken avoid penalty = 10 * number of broken avoids
Captain diff penalty = Difference of captain ratings
Rating diff penalty = Difference of team ratings
```

Finally, draft remaining noobs preferring lower uncertainty.

_This algorithm will break parties if it cannot find a combination where team ratings are close. But it doesn't care about team s.d._

# Definitions
## Noob
A player that is one, two or three chevs that has a high uncertainty. The cutoff is 6.65 uncertainty. 

## OP Party
Party that contains the two best players in the match.

## Avoids
You can avoid people via chobby or the website. There are some restrictions on what avoids will be pulled from the database. If you want a full explanation see [here](https://github.com/jauggy/teiserver/wiki/Respect-avoids-balancealgorithm).

# Appendix
## Combinations
`respect_avoids` and `split_noobs` will go through every possible combination if the number of players involved is <=14. If there are more than this number it will create a group of 14 players and set aside the rest. It will go through the combinations for the size 14 group then draft the remaining players. For creating the group of 14 players it will choose the most impactful players i.e. those in parties/avoids and have higher rating.