# Football.TXT Format, The Nano Edition

_also known as Nano Football.TXT_


the idea - like tiny (or micro) BASIC - this is a nano subset of
the football.TXT format  (yes, even simpler than tiny!)

<!--
for some background, see the tiny football.txt readme/docu
-->



## (a nano) format

```
= PREMIER LEAGUE 2026/27

  ▪ Matchday 1
    2026-08-15
      13:30  Everton v Aston Villa  1-2   @ Goodison Park
      16:00  Arsenal v Chelsea      2-1   @ Emirates Stadium
    2026-08-16
      18:30  Liverpool v Man City         @ Anfield

```

> [!TIP]
> try the online football.txt (nano edition) lexer @ <https://openfootball.github.io/spec/nano/lexer>



line oriented:
- (document) heading line (starting with `=` or `==` or `===` depending on heading level, that is, h1, h2, h3, etc.)
- round (header) line (starting with `▪`)
- date (header) line
- match line

note - all lines other than match lines are optional


match line rules:
- one match per line
- v separates the (home and away) teams
- scores, dates, times, venue (geo tree), and (match) status are optional


note - comment lines starting with `#` get stripped / auto-removed / ignored


```
# Simple match fixtures
Arsenal v Chelsea
Liverpool v Everton

# Scores
Arsenal v Chelsea 2-1
Arsenal v Chelsea 2-1 (1-0)

# Extra time and penalties
Arsenal v Chelsea 2-2 aet
Arsenal v Chelsea 2-2 aet (1-1, 0-0)
Arsenal v Chelsea 2-2 aet (1-1, 0-0), 5-4 pen

# Dates and kickoff times
2025-08-15 Arsenal v Chelsea
2025-08-15 20:00 Arsenal v Chelsea 2-1
```



and the grammar


```
document       := line*

line           := blank
                | heading          # incl. competition
                | round            # incl. stage / group / zone / round / etc.
                | date             # (stand-alone) date header / line (note - date only; no time allowed)
                | match

heading        := "=" text      # e.g.   = Permier League 2026/27
round          := "▪" text      # e.g.   ▪ Round 1
                                #    or  ▪ Quarterfinals
                                #    or  ▪ Playoffs, Matchday 1


match          := date? time? home " v " away score? geo? status?

date           := YYYY-MM-DD
time           := HH:MM
home           := team
away           := team

score          := SCORE | SCORE_FULL
```


score details format:

(I) SCORE

```
Arsenal v Chelsea   1-1             # (reported) result - might be FT or AET or awarded or ??
```
<!--
   use  1-1 FT        to confirm (known) full-time score duration to parser
                        instead of keeping duration unkown/undecided - why? why not?
-->



(II) SCORE_FULL

```
## with half time
Arsenal v Chelsea   1-1 (0-1)        # FT (HT)

## with (after) extra time
Arsenal v Chelsea   1-1 aet                      # ET
Arsenal v Chelsea   1-1 aet (1-1)                # ET (FT)
Arsenal v Chelsea   1-1 aet (1-1, 0-0)           # ET (FT, HT)

## with penalty shootout
Arsenal v Chelsea   1-1 aet, 3-4 pen             # ET,          PEN
Arsenal v Chelsea   1-1 aet (1-1), 3-4 pen       # ET (FT),     PEN
Arsenal v Chelsea   1-1 aet (1-1, 0-0), 3-4 pen  # ET (FT, HT), PEN
Arsenal v Chelsea   3-4 pen                      #              PEN

Arsenal v Chelsea   1-1, 3-4 pen                 #     FT,      PEN - no extra time!
Arsenal v Chelsea   1-1 (0-1), 3-4 pen           #     FT (HT), PEN - no extra time!
```

<!--

check  for adding  HT/FT e.g.
1-1 (HT 0-1)                       # FT (HT)
1-1 aet (FT 1-1), 3-4 pen          # ET (FT),     PEN
1-1 aet (FT 1-1, HT 0-0), 3-4 pen  # ET (FT, HT), PEN

-->



note:
- for `aet` (accepted) variants include `a.e.t.` or `a.e.t`
- for `pen` variants include `p` or  `pen.`



venue / ground (geo tree) format:

uses `@` e.g. `@ Camp Nou, Barcelona`.

note - allows a geo tree (hierarchy), that is,
more than one geo name separated by comma.


match note/status format:

uses status / note enclosed in square brackets (`[]`)
e.g. `[cancelled]` or `[abandoned at 64']`


```
# Normal match
Arsenal v Chelsea 2-0

# Match abandoned
Arsenal v Chelsea 1-0 [abandoned]

# Match suspended
Arsenal v Chelsea 1-0 [suspended]

# Match postponed
Arsenal v Chelsea [postponed]

# Match cancelled
Arsenal v Chelsea [cancelled]

# Match awarded
Arsenal v Chelsea 3-0 [awarded]

# Walkover
Arsenal v Chelsea 3-0 [walkover]

# Match declared void
Arsenal v Chelsea 2-1 [void]
```




## (more) nano football.txt samples


```
= Champions League

▪ Quarter-finals - 1st Leg
2024-04-01
  20:45   FC Barcelona        v Atlético Madrid    1-1  @ Camp Nou, Barcelona
          Manchester United   v Bayern München     1-1  @ Old Trafford, Manchester
2024-04-02
  20:45   Real Madrid         v Borussia Dortmund  3-0  @ Santiago Bernabéu, Madrid
          Paris Saint-Germain v Chelsea FC         3-1  @ Parc des Princes, Paris

...
```


bonus:
- allow alternate (more human) date format (e.g. `Fri Aug 21 2026` for `2026-08-21`)
- allow alternate (ascii-style) round header format (e.g. `-- Matchday 1 --` for `▪ Matchday 1 ▪`)


```
                   = English Premier League 2026/27 =

# Date       Fri Aug 21 2026 - Sun May 30 2027 (282d)
# Teams      20
# Matches    380


                           -- Matchday 1 --
  Fri Aug 21 2026
    20:00  Arsenal FC              v Coventry City FC         3-0 (2-0)
  Sat Aug 22
    12:30  Hull City AFC           v Manchester United FC     2-0 (2-0)
    15:00  Ipswich Town FC         v Sunderland AFC           2-1 (1-1)
           Nottingham Forest FC    v Leeds United FC          0-1 (0-0)
           Everton FC              v Crystal Palace FC        2-0 (1-0)
    17:30  Brentford FC            v Tottenham Hotspur FC     3-0 (2-0)
  Sun Aug 23
    14:00  Manchester City FC      v AFC Bournemouth          2-1 (0-1)
           Brighton & Hove Albion FC v Aston Villa FC           4-0 (4-0)
    16:30  Newcastle United FC     v Liverpool FC             2-2 (1-0)
  Mon Aug 24
    20:00  Fulham FC               v Chelsea FC               2-3 (1-2)

...
```




for more, see [/samples-nano »](https://github.com/openfootball/spec/tree/master/samples-nano)


for the reference lexer & parser code (less than 1000 lines), see [/nano »](https://github.com/openfootball/spec/tree/master/nano)
