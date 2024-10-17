# How to test
```
$balancealgorithm respect_avoids
```

After balancing use `$explain` to view logs. If the broken avoid penalty is 0, it means that all avoids considered were respected.

There is a limit to the number of avoids that will be considered. See below.

# Per lobby avoid limits
7v7 or more: The algo will pull the 7 oldest avoids from the database (that are relevant to this lobby - avoids related to people who are not in lobby do not count). However, for every two players in parties, the number avoids pulled will be reduced by one to a minimum of 1.

6v6 or less: No lobby limit (but there will still be per player avoid limits)

# Per player avoid limits
When pulling avoids from the database, only your oldest two avoids containing relevant players in the lobby will be pulled.

# Recent avoids are ignored
Avoids that are not older than 2 hours will be ignored to prevent people trying to manipulate balance in real time.