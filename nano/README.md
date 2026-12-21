# Football.TXT, The Nano Edition - Reference Code (& Samples)


find the reference code
for the lexer
in  lib/lexer   (& lib/lexer.rb)


for the parser
in  lib/parser (& lib/parser.rb)


find football.txt nano samples, in [/samples-nano](../samples-nano)


[`premierleague.txt`](../samples-nano/premierleague.txt):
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


## Reference Code
### Lexer  (Tokenize)

to try the reference lexer (in /nano) use:

    $ ruby test/lexer.rb
    $ ruby test/lexer.rb   premierleague.txt

resulting in:

```
1@20  H1("English Premier League 2026/27")

2@1  BLANK

6@1  BLANK

7@1  BLANK

8@1  BLANK

9@29  ROUND_HEADER(["Matchday 1"])

10@3  DATE_HEADER({:y=>2026, :m=>8, :d=>21, :wday=>5})

11@5  TIME({:h=>20, :m=>0})
11@12  TEAM("Arsenal FC")
11@36  VS
11@38  TEAM("Coventry City FC")
11@63  SCORE_FULL({:ft=>[3, 0], :ht=>[2, 0]})
11@72  END
...
```


### Parser

to try the reference parser (in /nano) use:

    $ ruby test/parser.rb
    $ ruby test/parser.rb   premierleague.txt

resulting in:

```
100 matches(s):

[#<struct Nano::Match
  sects=[],
  round=["Matchday 1"],
  date=#<Date: 2026-08-21 ((2461274j,0s,0n),+0s,2299161j)>,
  time="20:00",
  team1="Arsenal FC",
  team2="Coventry City FC",
  score=#<struct Nano::Score result=nil, ft=[3, 0], ht=[2, 0], et=nil, p=nil>,
  geo=nil,
  status=nil>,
 #<struct Nano::Match
  sects=[],
  round=["Matchday 1"],
  date=#<Date: 2026-08-22 ((2461275j,0s,0n),+0s,2299161j)>,
  time="12:30",
  team1="Hull City AFC",
  team2="Manchester United FC",
  score=#<struct Nano::Score result=nil, ft=[2, 0], ht=[2, 0], et=nil, p=nil>,
  geo=nil,
  status=nil>,
  ...
```


### Export to JSON Format

to export (serialize) to the json format (in /nano) use:

    $ ruby test/export.rb
    $ ruby test/export.rb   premierleague.txt


``` json
{ "title": "English Premier League 2026/27",
  "matches": [
    {"round": "Matchday 1",
     "date": "2026-08-21",
     "time": "20:00",
     "team1": "Arsenal FC",
     "team2": "Coventry City FC",
     "score": {"ft": [3, 0], "ht": [2, 0]}},
   {"round": "Matchday 1",
    "date": "2026-08-22",
    "time": "12:30",
    "team1": "Hull City AFC",
    "team2": "Manchester United FC",
    "score": {"ft": [2, 0], "ht": [2, 0]}},
    ...
  ]
}
```





## Questions? Comments?

Yes, you can. More than welcome.
See [Help & Support »](https://github.com/openfootball/help)
