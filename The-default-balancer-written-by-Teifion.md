The default balancer acts like a draft. It doesn't actually try to make teams equals in terms of OS. 

For example imagine in a lobby we have OS numbers:

> 40,30,20,20,15,15

We can balance perfectly such that

> Team 1: 40,15,15= 70 team OS

> Team 2: 30,20,20 = 70 team OS

But that's not how it works. Teifion's draft means that the team with the lowest total OS gets to pick a player from a sorted pick list. The pick list is sorted by OS descending. With Teifion's drafting it will become:

> Team 1: 40, 20, 15 = 75

> Team 2: 30, 20, 15 = 65

## Parties
If there are any parties then the algo behaves differently. It will try and create a counter party comprised of solo players of equal number and roughly equal skill to any true parties. Use `$explain` to see the counter parties. Then after this the draft as above occurs. If there is a large deviation in total match rating between teams, it will disband all parties and do everything as if the lobby just had solo players.