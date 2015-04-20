[discuss the value of !stats] [need more valuable commands]

[discussion w/ stephen about more interesting commands] [ check skype for gold ] [My first feature request](https://github.com/jhgaylor/StatBot/issues/32)

[replacing irelia with https://github.com/claudiowilson/LeagueJS] [had to fork it to patch seasons] - [irelia wasn't complete enough or easily extendable to handle the static data routes.]

[minimist - option parser] - [evolved beyond regex]

[casing issue - comparing names]

[decision to push off launch day] - [afraid it's going to be viral enough that not being polished/giving good errs/not scaling will be an issue] [not waiting forever, just enough to know when things are going wrong and to avoid 80% of the issues for 20% of the work]

[added first command that uses web scraping - counters]

[outgrew the 512mb DO node. let's try the 1gb instance]

Below is a snapshot of the help readout for posterity

```
[4:15] StatBot: Help:
counter - Reply with a url to championselect.net

free - Reply with a list of free champions from NA

free <region> - Reploy with a list of free champions for a given region. Valid regions include br, eune, euw, kr, lan, las, na, oce, ru, tr

help - Displays all of the help commands that StatBot knows about.

help <query> - Displays all help commands that match <query>.

links <champion_name> - Reply with useful urls

ping - Reply with pong

rules - Make sure StatBot still knows the rules.

stats <handle> [<champion>] - return the win/loss ratio for a player [and champion]. 
Options:
  --season: one of [2015, 2014, 3]
  --region: country code

All available commands: 
counter, free, help, links, ping, rules, stats
```