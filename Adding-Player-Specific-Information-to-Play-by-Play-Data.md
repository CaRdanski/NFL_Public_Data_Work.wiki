# Adding Player Specific Information to Play-by-Play Data

Intro: this is just offense for now, you'll have to wait for part 2 for defensive players

1) Why is roster info additive?
accurate player age (via birthday,) height, weight, and specific position, which could be used for fantasy breakouts and/or other projections
##maybe a quick summarise() and ggplot chart for avg age of some certain position?

2) why not just join on player_id?
different types of player_ids
-3 different kinds in the roster data set, but pbp has mostly the new nfl dealy: discuss typical syntax

3)How accurate can we get?
What about just joining on team, season, and player name? How awful is that exactly?
-teams with multiple people with the same name (how many?)
-cleanliness of join to team/season/f.last combo with roster data (what % don't join cleanly? - we can assume the ones that do join are good, so long as we've removed the duplicate names in the above step)
-using pbp data to classify the rest! (can we get accurate enough with a WR/TE designation? - do a quick decision tree, but only use it as a guide?)
What is our final measurable metric? % of how many players listed in pbp get roster data attached to them?


4)Here's some cool stuff to do with it
Age trends
Position trends around height/weight
Certain roster types and their performance

Part 2 will be defensive players!