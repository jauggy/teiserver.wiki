I created this balance mode because I was frustrated with games where new players (one chevs) would be distributed unevenly, creating lopsided games. 
![1](https://github.com/jauggy/teiserver/assets/1305569/d565aea8-6de7-4431-b9c2-20dccfbf1a98)

## How to run
You need to be boss to enable it. Type these commands in lobby:
```
!boss <yourname>
$balancemode split_one_chevs
```

From here on, whenever you press the balance button it will use my algo to balance players. You can also see what is the current algo in a lobby by using `$status`

## What does it do?
One chevs will be evenly distributed across teams. If there is an odd number of one chevs, then one team will have one less new player, but will have the lowest rated player to balance things.

## Details of the algo

