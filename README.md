# Play Ball! (baseball league stats)

CSCI 160 project at SMCC. It reads a league file (`pdata1.txt`, 7 teams) and gives you a menu to look up a player, print a team's pitching or hitting stats, update a player, or print stats for the whole league.

The driver, the class outlines and the data file were starter code from David Briggs and Anne Applin. I wrote the classes: `Player` (abstract), `Pitcher` and `PositionPlayer` (they calculate ERA/WHIP and batting average/OBP), `Team`, which keeps the roster in a `TreeMap<Integer, Player>`, and `League`, which keeps the teams in a `TreeMap<String, Team>`.

```
javac -d out src/baseballdriver/*.java
java -cp out baseballdriver.BaseballDriver pdata1.txt
```

Example (L, team `redsox`, player 10):

```
The RedSox player number 10 is a catcher named Ryan with statistics
PA: 651 BB: 48 SO: 90 H: 231 AB: 447 BI: 105 HR: 32 HBP: 6 BA: 0.517 OBP: 0.438
```

The stats are random test data from the instructor, so they're not realistic.

Bugs that are still in this version:
- Look up (L) and pitching (P) only find a team if you type its name in lowercase (`redsox`, not `RedSox`).
- The throwing hand is compared to `" t "` with spaces, so every player is read as left-handed.
- Team earned runs add up to 0, so the team ERA is wrong.
