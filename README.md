# Baseball League Management System

This is a Java console program I wrote for CSCI 160 at Southern Maine Community College (SMCC). The assignment was called "Play Ball!". It reads a file with teams and players and lets you look up players, see team pitching and hitting stats, update a player, and see stats for the whole league.

## What I built

The starter code gave us the menu (`BaseballDriver`) and the outline of each class. My job was to fill in the classes:

- `Player`: an abstract class with what every player has (number, name, position, which hand they throw with, plate appearances, walks, strikeouts, hits)
- `Pitcher` and `PositionPlayer`: extend `Player` and add their own stats. Pitchers have innings pitched and earned runs and calculate ERA and WHIP. Position players have at bats, RBIs, home runs and hit by pitch and calculate batting average and on-base percentage.
- `Team`: keeps the roster in a `TreeMap<Integer, Player>` so you can find a player by number, and adds up the team stats
- `League`: reads the whole file and keeps every team in a `TreeMap<String, Team>`

The data file `pdata1.txt` has 7 teams. Each team is a name followed by its players, and `-1` marks the end of a team.

## How to run it

Open the project in NetBeans and set the run argument to `pdata1.txt`, or from the command line:

```text
javac -d out src/baseballdriver/*.java
java -cp out baseballdriver.BaseballDriver pdata1.txt
```

You get a menu: L (look up player), P (pitching stats), H (hitting stats), U (update player), A (league stats), Q (quit).

## Example output

Real output from looking up two Red Sox players and the team's hitting stats:

```text
The RedSox player number 10 is a catcher named Ryan with statistics
PA: 651 BB: 48 SO: 90 H: 231 AB: 447 BI: 105 HR: 32 HBP: 6 BA: 0.517 OBP: 0.438

No player with number 999 is on the roster for the RedSox.

There are 14 hitters on the RedSox and their aggregated statistics are
 PA:10296 w:663 So:1407 H:2848 Rbi:1610 Hr:320 Hbp:45 BA:0.455 OBP:0.348
```

The numbers in the data file are random (our instructor generated them), so the stats look a bit crazy, like a .517 batting average.

## Known problems

I ran the program again while writing this README and found some bugs I never fixed. I'm leaving the code as it was turned in, but I want to be honest about them:

- Team names are saved in lowercase, but look up (L) and pitching stats (P) don't change what you type to lowercase. So `RedSox` says "No team named RedSox is in the league" and you have to type `redsox`. Hitting stats (H) does it right.
- The file uses `t` / `f` for which hand a player throws with, but my code compares it to `" t "` (with spaces), so it never matches. Every player ends up left-handed, and the league stats (A) show 0 right-handed players.
- Some pitching numbers are wrong. Earned runs add up to 0 for the team, so team ERA shows 0.000, and a single pitcher's ERA shows "n/a".
- The instructions said not to use `instanceof`, and I still used it in `League` for the update and league stats.

## What I learned

- Inheritance with an abstract class, and how subclasses add their own fields and `toString()`
- Using a `Map` to look things up by a key instead of looping through a list
- Reading a structured file with `Scanner` and nested loops with a sentinel value (`-1`)
- Formatting numbers with `String.format`
- That testing with small data files first, like the instructions said, would have caught these bugs. Running the full file only, a lot of mistakes are easy to miss.

## Credits

- Starter code, class outlines, the data file and the UML diagram (`PlayBallFullUML.pdf`): David Briggs, with formatting and JavaDoc by Anne Applin
- Class implementations: me, Joel Kalala
