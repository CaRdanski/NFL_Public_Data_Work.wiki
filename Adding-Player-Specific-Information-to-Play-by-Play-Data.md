The data set provided by nflfastR and nflscrapR comes with a number of player names and player_ids. At the play-by-play level, these ids denote who passed the ball, who received the ball (if there was a pass,) and/or who rushed the ball (if there was a rush.) While this helps be clear with who took each action, it doesn't state specifically the position of the player who took that action. For example, did the Quarterback rush the ball? Did a Wide Receiver take an end-around hand off for 25 yards? Did the Running back catch a pass?

Adding information from another dataset contained in nflfastR - the roster dataset - solves this issue! It also allows us to explore other compelling pieces of information too, such as player age, height, weight, and even college background.

For now, I'll just stick to QB, RB, WR, and TE, as those are the most discussed positions and the most relevant for fantasy sports

## Why is roster info additive?
To begin, the play by play data does not explicitly state the position of the player that threw, caught, or rushed the ball. Having player positions helps us to analyze things like target splits, QB rushing efficiency, running back pass catching efficiency and much more. 
Having accurate player age, weight, and height on all metrics then expands that analysis exponentially - For Dynasty Fantasy Football, when do players typically see a decline in production? For general football analysis, is it better for a running back to be young, short, and heavy, or older and taller? How important is height to WR production?
accurate player age (via birthday,) height, weight, and specific position, which could be used for fantasy breakouts and/or other projections


## The problem at hand...
### "Great!" You say, "Lets just join on player_id and get all the information!"
### _womp womp_

Unfortunately, there are a number of different player_ids, and the latest play-by-play data includes the newest NFL version... which is not included in the roster data.

the pbp data includes the new nfl_id, which is a set of 32 characters, broken by 4 dashes. Characters are a mix of numbers and letters

the roster data includes 
* nflId - (old version?) just a 7 digit number
* esbId - a combination of 3 letters and 6 numbers
* and gsis_id - 9 numbers, with a dash after the second character, almost always beginning with "00-" This will be important later, because some of the earlier years of play-by-play still include it.

So going forward, we can't cleanly join on any player_ids... But we've still got some options via player name, team, and season. And *maybe* we could even use player on-field stats to classify them as a certain position, which would give us a player position to join on as well.

## How accurate can we get?
So question 1) If we joined on team, season, and player first initial & last name, how many things would we get wrong?
Well, the first thing we need to do is make sure that the combination of information above is *unique* - if we had, say, multiple players with the same first initial and last name on a team in the same season, they might connect back to multiple different ages, weights, heights, etc from the roster data set. There's bound to be a few of these, so lets do some data blending and filter them out, making sure to keep track of what % of players that means we'd be excluding.

Since we'll be primarily concerned with classifying players going forward, we'll take a look at the last 5 years of play-by-play.

```
library(nflscrapR)
library(tidyverse)
library(dplyr)
library(na.tools)
library(ggimage)
library(nflfastR)

seasons <- 2015:2019 ##Grab the last 5 years
recent_w_ids <- purrr::map_df(seasons, function(x) {
  readRDS(
    url(
      glue::glue("https://raw.githubusercontent.com/guga31bb/nflfastR-data/master/data/play_by_play_{x}.rds")
    )
  )
} %>%
  select(play_id,season,posteam,game_id,passer_player_name,passer_player_id,rusher_player_name,rusher_player_id,receiver_player_name,receiver_player_id,play_type,play_type_nfl) ##only the fields we need for now
)

##summarize the passer player information and standardize it
qb_ids <- recent_w_ids %>%
  filter(!is.na(passer_player_id)) %>%
  select(-receiver_player_id,-rusher_player_id,-receiver_player_name,-rusher_player_name) %>%
  rename(player_id = passer_player_id, player_name = passer_player_name)

##Summarize the receiver and rusher player information and standardize it to match the passer player info
skill_ids <- recent_w_ids %>%
  mutate(player_id = ifelse(is.na(rusher_player_id),receiver_player_id,rusher_player_id),
         player_name = ifelse(is.na(rusher_player_name),receiver_player_name,rusher_player_name)) %>% 
  select(-receiver_player_id,-rusher_player_id,-passer_player_id, -receiver_player_name,-rusher_player_name,-passer_player_name) %>% 
  filter(!is.na(player_id))

##stack the two tables on top of each other - now we have a full list of players and IDs
ids<-bind_rows(qb_ids,skill_ids) %>%
  group_by(season,posteam,player_name,player_id) %>%
  summarize()

##check on how many player_names are duplicative within a team/season
name_count <- ids %>%
  group_by(team.season,team.abbr,name) %>% 
  summarise(count = n()) %>%
  filter(count > 1)

##need to include anti-join here
```
Now we're confident that there won't be any duplication from the pbp side, what about the roster side? Again, filtering to just the last 5 years.

```
roster <- readr::read_csv("https://raw.githubusercontent.com/guga31bb/nflfastR-data/master/roster-data/roster.csv.gz")

roster_ids <- roster %>%
  select(team.season,team.abbr,teamPlayers.firstName,teamPlayers.lastName,teamPlayers.position,teamPlayers.gsisId) %>% 
  filter(teamPlayers.position %in% c("RB","WR","TE","QB")) %>%
  mutate(first = substring(teamPlayers.firstName,1,1), name = paste(first,teamPlayers.lastName,sep = "."))

name_count <- roster_ids %>%
  group_by(team.season,team.abbr,name) %>% 
  summarise(count = n()) %>%
  filter(count > 1)
```
So we'll keep those 'exclusions' to the side for now and find a way to better match them later... but we're not done excluding just yet. 
How many players simply don't join on team/season/first initial & last name?

```
code
```
This is telling - we can get about X% accuracy by just following the steps above. The 80/20 rule continues to hold true, roughly.

But now what do we do with the other Y%? Some of those players are genuinely important fantasy players, for example. 

*lets use the data*

We can use summary information from the play-by-play data to classify players as QB, RB, WR, or TE. In order to do that, we'll need to use the gsis_id that I mentioned above. I use it to join some old data to the roster information and better understand what data tells us about QBs, RBs, and so on. We see those gsis_ids mostly in 2005 and earlier, so i'll use a chunk of data from that period.

```
classification project
```

We could sit and tweak the model further, but I think we have enough to go off of, if we're only worried (for now) about fantasy-relevant QB/RB/WR/TE.

* If passes > 5 and receptions <5, we can be reasonably sure it's a QB.
* If passes <5 and rushes >10, then we can be reasonably sure it's a Running Back.
* If passes <5, rushes <10, holding penalties/false start penalties > 1, and targets inside the 5 > 20%, then TE
* otherwise, WR

the specificity/sensitivity matrix tells us we're about X% accurate on true positives - or Y% if we're mushing together TE/WR! and remember, while this might not be 100% accurate, we only have to use it for about 15% of incoming players, so it's adding incremental value.

In order to truly be helpful, we need to check how many players 'fall off' the join when joining on team, season, *position* and first initial.last name

```
code
```

## Total Accuracy
Pulling everything together, we now have a fully automated process that gets us A out of B#, or X% of players properly matched! Lets check in on the people that are still left out and see what impact that might have, on a scale of fantasy points. We're checking to see if there were any players left off that might be above replacement level, for example.

```
code
```
As we go forward, it may make sense to keep a manual document to fill in the cracks - a little bit of typing in an excel file and saving it for later can be tedious now, but is great to get us to 100%

That's it for the methodology! Lets go through some dataviz to show how useful this information can be

## Analysis

Age Trends - EPA per play by position vs age
```
code w/viz
```
 
What is the average weight of the RB1 on each team (by fantasy points) by year?
```
code w/viz
```


What is the average height of the WR1 on each team (by fantasy points) by year?
```
code w/viz
```

Certain roster types and their performance (this one is cheating because we didn't need to join any player_ids!)
```
code w/viz
performance of rosters that keep 5+ RBs, for example
```

Part 2 will be defensive players!