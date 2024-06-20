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
Visually the lobby won't appear any different. However, after you press balance, use lobby command: `$explain` to see the logs. New players (1 and 2 chevs will be drafted last).

## Details of the algo
In order to understand this algo, it's important to understand the default algo written by Teifion. Teifion's algo works like a draft. The team with the lowest total OS gets to pick from the list of unpicked players. It will simply consider the person with the highest OS to be the best player and choose that one.

My algo is also a draft. When it's your team's turn to pick, your team will try and pick a player based on these two criteria:
1. Always pick experienced (3Chev+) players over noobs (1-2Chevs).
1. Prefer higher OS for experienced players.
1. Prefer lower uncertainty for noobs.

Which team that gets to pick is also determined slightly differently than Teifion's algo: The team that gets to pick is the one with the least amount of players and only if tied do we use lowest team OS to be the tie breaker. This ensures that one chevs are distributed evenly amongst teams.

## Does it support parties?
No. In order to ensure even distribution of one chevs I could not support parties. However, in the future I plan to improve the code by making it call a balancer that does support parties when there are less than two 1Chevs in the lobby.
 
## Testing with past replays
Go here: https://balance-algo-web.web.app/
And enter a past replay. Change algorithm to Split One Chevs v2