I created this balance mode because I was frustrated with games where new players (one chevs) would be distributed unevenly, creating lopsided games. 

<img src="https://github.com/beyond-all-reason/teiserver/assets/1305569/c3b9bb36-75ee-405e-9a30-85407ca30ec0" width="300">

## How to run
You need to be boss to enable it. Type these commands in lobby:
```
!boss <yourname>
$balancemode split_one_chevs
```

From here on, whenever you press the balance button it will use my algo to balance players. You can also see what is the current algo in a lobby by the lobby command: `$status`. You can see logs after a balance by the lobby command: `$explain`.

Even if you unboss my balancer will remain. It will only reset to default when everyone leaves the lobby.

## How do I know if it worked?
Visually the lobby won't appear any different. However, after you press balance, use lobby command: `$explain` to see the logs. Check to see that the one chevs were drafted last. It will look similar to the second picture [this comment](https://github.com/beyond-all-reason/teiserver/pull/235#issuecomment-2054098017).

## Details of the algo
In order to understand this algo, it's important to understand the default algo written by Teifion. Teifion's algo works like a draft. The team with the lowest total OS gets to pick from the list of unpicked players. It will simply consider the person with the highest OS to be the best player and choose that one.

My algo also considers the highest OS to be the best player, with the exception of one chevs which it considers to be the worst players in the lobby. Another difference is that the team that gets to pick is decided differently. The team that gets to pick is the one with the least amount of players and only if tied do we use lowest team OS to be the tie breaker. This ensures that one chevs are distributed evenly amongst teams.

It also handles negative match rating better since under Teifion's algo if a team drafted a negatively rated player that team would pick again.

## Testing the algo using past replays
https://balance-algo-web.web.app/

## Does it support parties?
No. In order to ensure even distribution of one chevs I could not support parties. However, in the future I plan to improve the code by making it call a balancer that does support parties when there are no one chevs in the lobby.

## Obvious flaws and future improvements
This balancer treats one chevs as the worst players in the lobby. However, two chevs are treated the same as the default balancer. They might be overrated as they have not yet had enough games to calibrate. As an improvement I plan to implement provisional ratings, borrowing ideas from [MatchPoker](https://matchpoker.com/the-app/ifmp-ratings). They also use OpenSkill but give new players a provisional rating that starts at 0 and converges to their true rating over the course of 30 matches. We don't have number of matches stored in any of our tables so it would require an expensive calculation going through the match history table. Instead, we can use chevron hours (playtime + 50% spectime) which we do store in a table. Start players with a provisional rating of 0 that converges to their true rating once they hit 3 chevs.

```
target_chevron_hours = 15 #The amount of chevron hours to hit 3 chevs
chevron_hours = 0.5 * spec_hours + playtime_hours
adjusted_rating = min(1, chevron_hours/target_chevron_hours ) * match_rating
```
When your team picks it will use these criteria to select the best player

1. Never choose one chevs if possible.
2. Higher adjused_rating is better.

