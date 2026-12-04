# Play Ball! (Baseball League Stats)

"Play Ball!" was a project in my CSCI 160 class at SMCC (spring 2023). The program reads a whole baseball league from a text file and gives you a menu to look up a player, print a team's pitching or hitting totals, update a player's stats, or print stats for the whole league split by left- and right-handed players.

The menu driver (`BaseballDriver`), the outline of each class, the UML diagram (`PlayBallFullUML.pdf`) and the data file came from the course (David Briggs wrote the original, Anne Applin updated it). The instructor's notes for the assignment are in `implementationNotes.txt`. I wrote the code inside the classes.

## Running it

```
javac -d out src/baseballdriver/*.java
java -cp out baseballdriver.BaseballDriver pdata1.txt
```

In NetBeans, put `pdata1.txt` in Project Properties > Run > Arguments. The menu letters are L, P, H, U, A and Q. Team names are one word, like `RedSox` or `Yankees` (see the bug about lowercase below).

## How I built it

`pdata1.txt` has 7 teams. Each team is its name followed by its players, and a player number of `-1` marks the end of the team. Every player has a number, name, position, throwing hand (`t` or `f`) and four common stats. Pitchers (position 1) then have innings pitched and earned runs, and everyone else has at bats, RBIs, home runs and hit by pitch.

- `Player` is abstract and holds what every player has.
- `Pitcher` and `PositionPlayer` extend it. A pitcher calculates ERA and WHIP, and a position player calculates batting average and on-base percentage. Each one has its own `toString()` for the lookup output.
- `Team` keeps its roster in a `TreeMap<Integer, Player>`, so finding a player by number is a map lookup instead of a loop, and it adds up the team's pitching and hitting totals.
- `League` reads the file with two nested loops (one for teams and one for the players in a team until `-1`) and keeps every team in a `TreeMap<String, Team>`.

Real output for player 10 on the Red Sox:

```
The RedSox player number 10 is a catcher named Ryan with statistics
PA: 651 BB: 48 SO: 90 H: 231 AB: 447 BI: 105 HR: 32 HBP: 6 BA: 0.517 OBP: 0.438
```

The numbers look crazy (a .517 batting average) because the instructor generated the test data randomly. The implementation notes say that too.

## Bugs in this version

This repo has my April 20, 2023 version. When I ran it again in 2026, I found these problems:

- `League` stores team names in lowercase, but `lookup()` and `calcPitchingStats()` don't lowercase what you type. So `RedSox` gives "No team named RedSox is in the league", and you have to type `redsox`. `calcHittingStats()` does it right, which is why only H works with the normal name.
- The file uses `t` and `f` for the throwing hand, but my code compares it to `" t "` with spaces around it. That never matches, so every player is read as left-handed and the league report says there are 0 right-handed pitchers.
- Earned runs add up to 0 for the team, so the team ERA comes out as 0.000, and a single pitcher's ERA prints "n/a".
- The notes say not to use `instanceof`, and I still used it in `League` for updates and the league report.

I kept working on it after this version. I have copies on my laptop from April 23 and May 7, 2023. In those, I fixed the throwing hand check (`"t"` instead of `" t "`), and the league report shows 79 right-handed and 34 left-handed pitchers instead of 0 and 113. But the report still adds every player into the same totals, so all four groups show the same numbers, and the lowercase lookup bug is still there.

The implementation notes suggest testing with small files first (an empty file, one team with no players, one team with one player, and so on) before using `pdata1.txt`. Looking back, that would have caught most of these bugs, because they're easy to miss when you only look at the output for the full league.
