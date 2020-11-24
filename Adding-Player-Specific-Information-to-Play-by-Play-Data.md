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

##Summarize the passer player information and standardize it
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
  group_by(season,posteam,player_name) %>% 
  summarise(count = n()) %>%
  filter(count > 1)
##it seems that, for the 5 years we're interested in, there are no duplicative names within each team each season.

##use anti-join to take away those players we found as duplicative - In this case, it won't drop anything off, but good to keep for process
ids_no_dup <- anti_join(ids,name_count, by = c("season","posteam","player_name"))
## this gives 3,099 records/players

```
Now we're confident that there won't be any duplication from the pbp side, what about the roster side? Again, filtering to just the last 5 years.

```
roster <- readr::read_csv("https://raw.githubusercontent.com/guga31bb/nflfastR-data/master/roster-data/roster.csv.gz")

roster_ids <- roster %>%
  select(team.season,team.abbr,teamPlayers.firstName,teamPlayers.lastName,teamPlayers.position,teamPlayers.gsisId) %>% 
  filter(teamPlayers.position %in% c("RB","WR","TE","QB")) %>%
  filter(team.season > 2014) %>%
  mutate(first = substring(teamPlayers.firstName,1,1), name = paste(first,teamPlayers.lastName,sep = "."))
##4,815 players in this list


name_count_roster <- roster_ids %>%
  group_by(team.season,team.abbr,name) %>% 
  summarise(count = n()) %>%
  filter(count > 1)

roster_ids_no_dup <- anti_join(roster_ids,name_count_roster, by = c("team.season","team.abbr","name"))
##4,797 players in this list - that means 18 times in the 5 year span, there was a case in which a team had multiple qb, wr, rb, or te's with the same first initial and last name
```
So we'll keep those 'exclusions' to the side for now and find a way to better match them later... but we're not done excluding just yet. 
How many players simply don't join on team/season/first initial & last name?

```
##an inner join will tell us where we got matches on both sets of data
clean_pbp_roster <- inner_join(ids_no_dup,roster_ids_no_dup,by = c("season"="team.season","posteam"="team.abbr","player_name"="name"))
##this table brings back 2,502 records - nearly 600 less than the full play by play table

##we'll want the names of the players that didn't join cleanly for later
pbp_ids_no_join <- anti_join(ids_no_dup,roster_ids_no_dup,by = c("season"="team.season","posteam"="team.abbr","player_name"="name"))
```
This is telling - we can get about 81% accuracy by just following the steps above. The 80/20 rule continues to hold true.

But now what do we do with the other 19%? Some of those players are genuinely important fantasy players, for example. 

*lets use the data*

## A small(ish?) data detour...
We can use summary information from the play-by-play data to classify players as QB, RB, WR, or TE. In order to do that, we'll need to use the gsis_id that I mentioned above. I use it to join some old data to the roster information and better understand what data tells us about QBs, RBs, and so on. We see those gsis_ids mostly in 2005 and earlier, so i'll use a chunk of data from that period.

```
seasons <- 1999:2005
pbp_early <- purrr::map_df(seasons, function(x) {
  readRDS(
    url(
      glue::glue("https://raw.githubusercontent.com/guga31bb/nflfastR-data/master/data/play_by_play_{x}.rds")
    )
  )
}
)

##If our goal is classification of players we might care about, it's unreasonable to use every player that ever pops up in the pbp data, so the following tables have a somewhat arbitrary threshold

#important passing metrics
pass_tbl <- pbp_early %>%
  filter(week <= 17, qb_dropback == 1, sack != 1, qb_spike != 1) %>%
  drop_na(passer_player_id) %>%
  group_by(season, posteam, passer_player_id, passer_player_name) %>%
  rename(ids = passer_player_id) %>%
  summarize(Passing.Yards = sum(yards_gained),
            Completions = sum(complete_pass),
            Total.Passes = n(),
            INTs = sum(interception), 
            Pass.TDs = sum(touchdown),
            Airyards = sum(air_yards), 
            aDoT = mean(air_yards),
            AvgYardsPerComp = mean(yards_gained),
            Attempts.Inside.10 = length(qb_dropback[yardline_100<=10]),
            Attempts.Inside.5 = length(qb_dropback[yardline_100<=5]),
            TD.Rate = Pass.TDs/Total.Passes,
            Completion.Rate = Completions/Total.Passes) %>%
  filter(Total.Passes >= 150)

#important receiving metrics
rec_tbl <- pbp_early %>%
  filter(week <= 17, qb_dropback == 1, sack != 1, qb_spike != 1) %>%
  drop_na(receiver_player_id) %>%
  group_by(season, posteam, receiver_player_id, receiver_player_name) %>%
  rename(ids = receiver_player_id)%>%
  summarize(Receiving.Yards = sum(yards_gained),
            Receptions = sum(complete_pass),
            Targets = n(),
            Rec.TDs = sum(touchdown),
            Rec.Airyards = sum(air_yards), 
            Rec.DoT = mean(air_yards), 
            AvgYardsPerRec = mean(yards_gained),
            Target.Inside.10 = length(qb_dropback[yardline_100<=10]),
            Target.Inside.5 = length(qb_dropback[yardline_100<=5]),
            Catch.Rate = Receptions/Targets,
            Rec.TD.Rate = Rec.TDs/Targets,
            Receiver.Fumbles = sum(fumble),
            Percent.Targets.Inside.5 = Target.Inside.5/Targets) %>%
  filter(Receptions > 10)

#important rushing metrics
rush_tbl <- pbp_early %>%
  filter(week <= 17, play_type == "run", penalty == 0) %>%
  drop_na(rusher_player_id) %>%
  group_by(season, posteam, rusher_player_id, rusher_player_name) %>%
  rename(ids = rusher_player_id) %>%
  summarize(Rushing.Yards = sum(yards_gained),
            Rushes = n(), 
            Rush.TDs = sum(touchdown),
            YardsPerCarry = mean(yards_gained),
            Rush.Inside.5 = length(rush_attempt[yardline_100<=5]),
            Rush.Inside.10 = length(rush_attempt[yardline_100<=10]),
            Rush.Inside.1 = length(rush_attempt[yardline_100<=1]),
            Rusher.Fumbles = sum(fumble_lost)) %>%
  filter(Rushes > 10)


pass_rush_tbl <- full_join(pass_tbl,rush_tbl,by = c("ids","season"))

all_tbl <- full_join(pass_rush_tbl,rec_tbl,by = c("ids","season"))


##lock in our grouped/summarized table as it's own dataframe
all.tbl <- as_tibble(all_tbl)

#add in fantasy points!
all.tbl <- all.tbl %>%
  mutate(FF.Standard.Points.Pass.6 = na.replace((Passing.Yards/25),0)+na.replace((Pass.TDs*6),0)-na.replace((INTs*2),0)+na.replace((Rushing.Yards/10),0)+
           na.replace((Rush.TDs*6),0)+na.replace((Receiving.Yards/10),0)+na.replace((Rec.TDs*6),0)-
           na.replace((Receiver.Fumbles*2),0)-na.replace((Rusher.Fumbles*2),0),
         FF.Standard.Points.Pass.4 = na.replace((Passing.Yards/25),0)+na.replace((Pass.TDs*4),0)-na.replace((INTs*2),0)+na.replace((Rushing.Yards/10),0)+
           na.replace((Rush.TDs*6),0)+na.replace((Receiving.Yards/10),0)+na.replace((Rec.TDs*6),0)-
           na.replace((Receiver.Fumbles*2),0)-na.replace((Rusher.Fumbles*2),0),
         FF.PPR.Points.Pass.6 = na.replace((Passing.Yards/25),0)+na.replace((Pass.TDs*6),0)-na.replace((INTs*2),0)+na.replace((Rushing.Yards/10),0)+
           na.replace((Rush.TDs*6),0)+na.replace(Receptions,0)+na.replace((Receiving.Yards/10),0)+na.replace((Rec.TDs*6),0)-
           na.replace((Receiver.Fumbles*2),0)-na.replace((Rusher.Fumbles*2),0),
         FF.PPR.Points.Pass.4 = na.replace((Passing.Yards/25),0)+na.replace((Pass.TDs*4),0)-na.replace((INTs*2),0)+na.replace((Rushing.Yards/10),0)+
           na.replace((Rush.TDs*6),0)+na.replace(Receptions,0)+na.replace((Receiving.Yards/10),0)+na.replace((Rec.TDs*6),0)-
           na.replace((Receiver.Fumbles*2),0)-na.replace((Rusher.Fumbles*2),0))

##clean up the table fields and make things more reasonable
all.tbl <- all.tbl %>%
  mutate(player_name = ifelse(!is.na(rusher_player_name), rusher_player_name,
                              ifelse(!is.na(receiver_player_name), receiver_player_name, passer_player_name))) %>%
         mutate(team = ifelse(!is.na(posteam.x), posteam.x,
                              ifelse(!is.na(posteam.y), posteam.y, posteam)))%>% 
  select(-passer_player_name,-rusher_player_name,-receiver_player_name) %>%  
  select(player_name,team,season,everything())

##in order to cleanly join to the roster dataset, lets just pick the ones that we know will join
gsis.tbl <- all.tbl %>%
  filter(grepl("00-",ids))

##lets add in other data that may help to identify TEs..
holding_pens <- pbp_early %>%
  filter(penalty == 1) %>%
  filter(grepl("Offensive Holding",desc)) %>% 
  group_by(penalty_player_id,posteam,season) %>% 
  summarise(holding_penalties = n()) %>% 
  filter(grepl("00-",penalty_player_id)) ##only using gsis ids

fs_pens <- pbp_early %>%
  filter(penalty == 1) %>%
  filter(grepl("False",desc)) %>% 
  group_by(penalty_player_id,posteam,season) %>% 
  summarise(fs_penalties = n()) %>% 
  filter(grepl("00-",penalty_player_id)) ##only using gsis ids

pens <- pbp %>%
  filter(penalty == 1) %>%
  group_by(penalty_player_id,posteam,season) %>% 
  summarise(penalties = n()) %>% 
  filter(grepl("00-",penalty_player_id)) ##only using gsis ids


all_table2 <- left_join(all.tbl,holding_pens,
                         by = c("ids" = "penalty_player_id","season" = "season"))

all_table2 <- left_join(all_table2,fs_pens,
                        by = c("ids" = "penalty_player_id","season" = "season"))

all_table2 <- left_join(all_table2,pens,
                        by = c("ids" = "penalty_player_id","season" = "season"))

all_table2 <- all_table2 %>%
  select(-posteam.x,-posteam.x.x,-posteam.y,-posteam.y.y,-posteam.x.x.x,-posteam.y.y.y) %>%
  mutate(holding_fs_pens = na.replace(holding_penalties,0) + na.replace(fs_penalties,0))

all.tbl2 <- as_tibble(all_table2)
##2,912 rows/players

roster_gsis_id <- roster %>%
  group_by(teamPlayers.gsisId,teamPlayers.displayName,teamPlayers.positionGroup,team.season) %>%
  summarise() %>%
  rename(id = teamPlayers.gsisId,season = team.season)%>%
  drop_na(id) %>%
  filter(teamPlayers.positionGroup %in% c("WR","TE","QB","RB")) %>%
  filter(season < 2006 & season > 1998)
##4,677 rows/players! there's a lot more rostered players than players who show up in the play-by-play. This makes sense - backups waiting for their turn

pos.tbl <- inner_join(all.tbl2,roster_gsis_id, by = c("ids" = "id","season" = "season"))
##2,097 rows/players - a full 83% of the original table. Not perfect, but we know these are all clean joins and now we can do some analysis

```
Now using our pos.tbl as our clean and tidy data set, we'll use a decision tree model to tell us what factors are important for classifying positions. Once we have a generally accurate model, it will incrementally help us join the play by play information to the roster information.

```

##Need a package that will create and visualize our decision trees for us

library(rpart)
library(rpart.plot)

train <- sample_frac(pos.tbl,.80) #split the table into train and test datasets

test <- anti_join(pos.tbl, train, by = c('ids','season'))

#train the model on the 80%...
tree.train <- rpart(teamPlayers.positionGroup~ Completions + Percent.Opp.Rushes + Percent.Opp.Targets + 
                       holding_fs_pens + Percent.Targets.Inside.5, 
                    data=train, control = rpart.control("minsplit" = 3))


rpart.plot(tree.train)

```

picture of D Tree 1

```

#test the model on the leftover 20%...
tree.predict <- predict(tree.train,test,type = "class")

with(test,table(tree.predict,teamPlayers.positionGroup))
            teamPlayers.positionGroup
tree.predict  QB  RB  TE  WR
          QB  35   0   0   0
          RB   4 128   0   0
          TE   0   2  23   7
          WR   0  12  27 140
```

Not bad! 52 wrong answers out of 378 (86% accuracy) Lets prune a bit - we'll try including rushes/receptions as a percent of their total work rather than absolute numbers

```

tree.train2 <- rpart(teamPlayers.positionGroup~ Completions + Rushes + Percent.Opp.Rushes + Percent.Opp.Targets + 
                       holding_penalties + Percent.Targets.Inside.5 + Catch.Rate + AvgYardsPerRec + Rec.TD.Rate, 
                     data=train, control = rpart.control("minsplit" = 3))

rpart.plot(tree.train2)

tree.predict2 <- predict(tree.train2,test,type = "class")

with(test,table(tree.predict2,teamPlayers.positionGroup))
tree.predict2  QB  RB  TE  WR
           QB  35   0   0   0
           RB   4 135   3   2
           TE   0   3  22  11
           WR   0   4  25 134
```
Interestingly, still 52 incorrect as well (83% accuracy) though there were some shifts. We could attempt to tweak the model further and further, but for this project I think we've gone far enough.

So we're left with some heuristics from the decision tree, and we can use those to assign classifications, including leaving an 'unknown' category for those that we're not quite sure about

##General Rules...
## RB : Percent of Opportunity that is Rushes > 0.24 (or 0.2??)
## QB : Percent of Opp that is rushes < 0.2 and Completions > 25
##WR and TE are harder
## TE : Percent of Opp that is rushes < 0.2 and Completions < 25 and catch rate < 0.63 (0.6?) and percent targets inside 5 > 0.025
## WR : Percent of Opp that is rushes < 0.2 and Completions < 25 and catch rate > 0.63 (0.6?) and percent targets inside 5 > 0.047 (0.04?)
## What does that leave us as undecided?


##Lets assign what we can
```

pos.tbl$position <- "Unknown"
pos.tbl$position[pos.tbl$Percent.Opp.Rushes > 0.24 & pos.tbl$Completions < 30] <- "RB"
pos.tbl$position[pos.tbl$Percent.Opp.Rushes < 0.24 & pos.tbl$Completions > 30] <- "QB"
pos.tbl$position[pos.tbl$Percent.Opp.Rushes < 0.24 & pos.tbl$Completions < 30 & pos.tbl$Catch.Rate > 0.63 & pos.tbl$AvgYardsPerRec > 5.9 & pos.tbl$Percent.Targets.Inside.5 > 0.025] <- "TE"
pos.tbl$position[pos.tbl$Percent.Opp.Rushes < 0.24 & pos.tbl$Completions < 30 & pos.tbl$Catch.Rate < 0.63] <- "WR"

#show accuracy matrix
table(pos.tbl$teamPlayers.positionGroup, pos.tbl$position)
prop.table(table(pos.tbl$teamPlayers.positionGroup, pos.tbl$position),1)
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