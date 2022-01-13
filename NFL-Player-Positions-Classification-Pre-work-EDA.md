

The data set provided by nflfastR and nflscrapR comes with a number of player names and player_ids. At the play-by-play level, these ids denote who passed the ball, who received the ball (if there was a pass,) and/or who rushed the ball (if there was a rush.) While this helps be clear with who took each action, it doesn't state specifically the position of the player who took that action. For example, did the Quarterback rush the ball? Did a Wide Receiver take an end-around hand off for 25 yards? Did the Running back catch a pass? 

In this project, I use play by play data from 1999 to 2009 and roster data from the same time frame to train a simple model that will help classify NFL Player Positions in the years 2010 and on. The reason those time frames were chosen is because the player_id (or passer/receiver/rusher_id) in the nflfastR data set is a different format for 2010+, and so can't be cleanly joined to the roster data. If we can accurately classify these player positions, we may be able to more cleanly join on name, team, and position where no player_id is available.



***

_The data & fields of interest_

**Roster data set:**
* Season
* player first name/last name/display name/suffix
* player position (specific and grouped)
* player nfl_id
* player esb_id
* player_gsis_id (this is the one used in play-by-play data until 2009)
* player height & weight
* player college information
* player team information (ex: team name, division, conference)

**nflfastR data set**
* Season
* passer/rusher/receiver name and id (mostly gsis id, but some are another format)
* binary flags for things like dropback, rush, pass, receiving TD, rushing TD, etc
* quantitative fields like yards gained, expected points added, and air yards
* descriptive fields like run gap and pass location (left/center/right)
* down, distance, and field position

***

_Methodology_

Summarize passing, receiving, and rushing metrics at the player level, as well as other fields mentioned above, and use roughly 80% of the training data to classify the other 20% and check accuracy. 

Once satisfied with the level of accuracy, the same methodology will be used on the data set for the years 2010 and beyond, then checked anecdotally and/or against other publicly available datasets


***
## A little exploratory analysis to get familiar with the data and process

First, we load in the data
```
##Nearly all of this analysis depends on having loaded the nflscrapR and nflfastR packages. See documentation to load those before moving on.

library(nflscrapR)
library(tidyverse)
library(dplyr)
library(na.tools)
library(ggimage)
library(nflfastR)

##Load up the play by play data by looping the seasons and reading the rds files that are kept on github for nflfastR
seasons <- 1999:2009
pbp <- purrr::map_df(seasons, function(x) {
  readRDS(
  	url(
    	glue::glue("https://raw.githubusercontent.com/guga31bb/nflfastR-data/master/data/play_by_play_{x}.rds")
    	)
    )
})

##Then load the roster data
roster <- readr::read_csv("https://raw.githubusercontent.com/guga31bb/nflfastR-data/master/roster-data/roster.csv.gz")
```
Our data is loaded, but there's quite a few fields that we really don't need. For now, lets simply check to see that the 'passer' player_id from the play-by-play matches up with the gsis player id from the roster data set. We'll shape these into smaller tables, then join them by their respective ids.

```
##Make smaller tables
pbp_playerid <- pbp %>%
  group_by(passer_id,passer_player_name,season) %>%
  summarise(plays = n()) %>%
  rename(id = passer_id) %>%
  drop_na(id) %>%
  drop_na(passer_player_name)
  

roster_playerid <- roster %>%
  group_by(teamPlayers.gsisId,teamPlayers.displayName,teamPlayers.positionGroup,team.season) %>%
  summarise() %>%
  rename(id = teamPlayers.gsisId,season = team.season)%>%
  drop_na(id)

##Join the tables together on the id field. The inner_join function will keep only those records that have a match in both datasets and returns all the columns from both
join_passerid <- inner_join(pbp_playerid,roster_playerid,by = c("id","season"))

```
Now lets take a look at the data itself - the head function gives us the first few records. remember, we're looking at players that were listed as the 'passer' on individual plays from 1999 to 2009

```

join_passerid %>% head

  id         passer_player_name season plays teamPlayers.displayName teamPlayers.positionGroup
  <chr>      <chr>               <dbl> <int> <chr>                   <chr>                    
1 00-0000098 L.Aguiar             2000     1 Louie Aguiar            SPEC                     
2 00-0000104 T.Aikman             1999   498 Troy Aikman             QB                       
3 00-0000104 T.Aikman             2000   276 Troy Aikman             QB                       
4 00-0000210 J.Allen              2002     2 James Allen             RB                       
5 00-0000251 M.Alstott            2000     1 Mike Alstott            RB                       
6 00-0000339 R.Anderson           2002     1 Richie Anderson         RB  
  
```

We find out a few things very quickly! For one, our join seems to work well - all the names seem to line up, and from what we know anecdotally, 'T.Aikman' *is* a quarterback, which is the position that was brought in from the roster data. Also, we see that not all passers are Quarterbacks! While this may seem intuitive (We all remember a trick play or two where the RB threw the ball after a handoff,) it's important for classification because we won't be able to simply say 'if they're ever listed as a passer, classify them as a QB'

Luckily, Quarterback is probably the easiest to classify - they're the ones that throw the passes, so lets assume that there's a general threshold where we could say 'if they throw X number of passes in a season, they're probably a QB' - we could take that even farther and say 'if they're listed as the passer in Y % of snaps (read: the plays in which they're listed at all) then they're probably a QB' - we'll need a more robust data set for the latter, which we'll get to. For now, lets take our little joined table and filter to non-QB positions and see what the maximum number of plays any one of them may be listed as a passer for in any one season.

```

non_qb_passers <- join_passerid %>%
  filter(teamPlayers.positionGroup != "QB") %>%
  arrange(desc(plays))

head(non_qb_passers)

  id         passer_player_name season plays teamPlayers.displayName teamPlayers.positionGroup
  <chr>      <chr>               <dbl> <int> <chr>                   <chr>                    
1 00-0016683 T.Tupa               1999    15 Tom Tupa                SPEC                     
2 00-0021190 A.Randle El          2002    12 Antwaan Randle El       WR                       
3 00-0001477 M.Booker             2002     5 Marty Booker            WR                       
4 00-0007308 C.Hentrich           2003     5 Craig Hentrich          SPEC                     
5 00-0021190 A.Randle El          2005     5 Antwaan Randle El       WR                       
6 00-0007308 C.Hentrich           2004     4 Craig Hentrich          SPEC   

```

Looks like the famed Tom Tupa threw 15 passes back in 1999, Antwaan "he was a quarterback in college" Randel El threw 12 in 2002, and nobody else comes close. Without looking at rushing or receiving stats, it's probably a safe bet that anyone who is listed as passer more than 15ish times in a season is probably a Quarterback. 

BUT, you say, THERE ARE BACKUP QUARTERBACKS. THEY MIGHT NOT THROW MUCH BUT THEY SHOULD STILL BE CLASSIFIED AS QBS.

Fine, I concede - you are correct. Lets at least check how many players were listed as quarterbacks and threw less than 16 passes in a season.

```

passers_qb <- join_passerid %>%
  filter(teamPlayers.positionGroup == "QB") %>%
  filter(plays <= 15) %>%
  group_by(season)%>%
  summarise(count = n_distinct(teamPlayers.displayName))
  

passers_qb

   season count
    <dbl> <int>
 1   1999    13
 2   2000    15
 3   2001    16
 4   2002    10
 5   2003    13
 6   2004    10
 7   2005     8
 8   2006     8
 9   2007     6
10   2008    10
11   2009     5

```
looks like there are always a handful of quarterbacks that are listed as a passer in the play-by-play data less than 15 times a year. I'd say we're safe to leave these unclassified for now - we can use other metrics like receiving yards or rushing to further classify, but also - if we're only interested in starters and/or fantasy relevant players, we can generally ignore these QBs (sorry, 2003 Trent Dilfer.)

***


## We'll need more data to go further - let the real data blending begin

As you've probably figured out, we won't be able to classify WRs, RBs, and TEs using only who has been listed as a passer. In this section, we'll summarize a bunch of information and join it together so that each record/row shows one player and lists out their relevant stats, such as receptions, rushes, and average depth of target.

Lets create the tables for passing stats, receiving stats, and rushing stats separately, then rename fields to properly join them into one large table

```

pass_tbl <- pbp %>%
  filter(week <= 17, qb_dropback == 1, sack != 1, qb_spike != 1) %>%
  drop_na(passer_player_id) %>%
  filter(grepl("00-",passer_player_id)) %>%
  group_by(season, posteam, passer_player_id, passer_player_name) %>%
  rename(ids = passer_player_id) %>%
  summarize(passing.yards = sum(yards_gained),completions = sum(complete_pass),total.passes = n(),
            ints = sum(interception), airyards = sum(air_yards), aDoT = mean(air_yards))

rec_tbl <- pbp %>%
  filter(week <= 17, qb_dropback == 1, sack != 1, qb_spike != 1) %>%
  drop_na(receiver_player_id) %>%
  filter(grepl("00-",receiver_player_id)) %>%
  group_by(season, posteam, receiver_player_id, receiver_player_name) %>%
  rename(ids = receiver_player_id)%>%
  summarize(receiving.yards = sum(yards_gained),receptions = sum(complete_pass),targets = n(),
            rec_airyards = sum(air_yards), rec_aDoT = mean(air_yards))

rush_tbl <- pbp %>%
  filter(week <= 17, play_type == "run", penalty == 0) %>%
  drop_na(rusher_player_id) %>%
  filter(grepl("00-",rusher_player_id)) %>%
  group_by(season, posteam, rusher_player_id, rusher_player_name) %>%
  rename(ids = rusher_player_id) %>%
  summarize(rushing.yards = sum(yards_gained),rushes = n())

```
Now we'll join the tables with a full outer join so that we keep any players from either table which may not have joined. Since there's 3 tables and (with as much R as i've learned so far) we can only join them two at a time, I did this in two steps.

```

pass_rush_tbl <- full_join(pass_tbl,rush_tbl,by = c("ids","season"))

all_tbl <- full_join(pass_rush_tbl,rec_tbl,by = c("ids","season"))

```
Now we clean up the table a bit - I use some 'if na' functionality to make nice, clean columns for player name and team. We won't have to do that with ids or season because those were used as key fields in the join 

```

all_tbl <- all_tbl %>%
  mutate(player_name = ifelse(!is.na(rusher_player_name), rusher_player_name,
                              ifelse(!is.na(receiver_player_name), receiver_player_name, passer_player_name))) %>% 
  mutate(team = ifelse(!is.na(posteam.x), posteam.x,
                              ifelse(!is.na(posteam.y), posteam.y, posteam))) %>% 
  select(-passer_player_name,-rusher_player_name,-receiver_player_name,-posteam,-posteam.y,-posteam.x) %>%  
  select(player_name, team, everything())
##apparently it won't let me deselect the posteam.x field because it's being used in a groupby, we'll save to a tibble later to rectify this

##check for nulls
all_tbl %>%
  group_by() %>% 
  summarise(name_na = sum(is.na(player_name)), team_na = sum(is.na(team)), id_na = sum(is.na(ids)))

  name_na team_na id_na
    <int>   <int> <int>
1       0       0     0
  
##looks good - lastly, in order to do classification training, we'll need to add in the 'classes' which is where the roster data comes in
roster_g <- roster %>% 
  group_by(teamPlayers.gsisId,team.season,team.abbr,teamPlayers.displayName,teamPlayers.positionGroup) %>% 
  summarise() %>% 
  rename(ids = teamPlayers.gsisId, season = team.season, team = team.abbr)

full_tbl <-  inner_join(all_tbl,roster_g, by = c("ids","season","team"))
full_tbl <- full_tbl %>% 
  select(teamPlayers.displayName,player_name,teamPlayers.positionGroup,everything()) %>%
##there are some player positions in here that we don't care about! filter to just 'fantasy relevant' positions
  filter(teamPlayers.PositionGroup %in% c("QB","WR","RB","TE"))

```

Next we need to split up our data - one table to learn from and inform our classification choices, and one table to apply what we've learned and *test* them against accurate answers

```
##sample_frac() allows you to take a random % of records
train <- sample_frac(all.table,.80)

##Using an anti_join gives us all the records that *aren't* in the initial table, giving us a randomized, mutually exclusive tables
test <- anti_join(all.table, train, by = c('ids','season'))

```

The next steps need some more 'true' statistical methodology - we're going to use a decision tree to tell us what the likely splits are for our four position groups. Think of the methodology like this - R is going to look at our data and make decisions on the 'purest' split of classifications (say, first based on number of passes they've attempted,) then it will use another measure to split that even further (say, number of receptions they caught) and so on, until it has it's best guess for classifications given the information it has. Our initial analysis that told us "call it a QB if it made more than 15 passes in a season" is a version of one of these steps.

There are a number of R packages that will do this - I'm using one called rpart. You'll see that the function asks for a few things, including which metrics to use when splitting the branches, and how many observations need to go into any one branch before it can split (minsplit.) Here I'm simply using total passes, rushes, and receptions and letting it tell me how it expects things to split out. 

```

tree.train <- rpart(teamPlayers.positionGroup~total.passes + rushes + receptions, 
      data=train, control = rpart.control("minsplit" = 5))

rpart.plot(tree.train)

```
![Decision Tree (No TEs??)](https://user-images.githubusercontent.com/57805733/88127811-95684300-cba2-11ea-9caa-9b4e3970f3a5.png)

Cool - we see that the first thing it does is split by 'rushes >=4': you can see the yes/no on either side to where everything splits. As you follow the branch to the left, it splits at passes >=3, then buckets everything that fell in all the 'yes' categories for those logical splits is being called a QB, and this accounts for 8% of the training data. If we follow the branches on the right, we also find that it's categorizing any player with less than 4 rushes and 2 or more passes as a QB (4% of the data) and so on. 

Now, more importantly, we want to check to see how that classification works on our test data - the 20% of the data we left out. This step ensures that we're not overfitting the data. Because you want to be able to use this classification methodology on future data, and the future is never precisely the same as the past, you never want to optimize your model to 100% of the past data. Best practice is to do the training/testing split multiple times and have R choose the best model.

```

##The predict function using the model we just saved and the 'class' argument will give us what we need
tree.predict <- predict(tree.train,test,type = "class")

##a quick table will show us how we did, in a matrix
with(test,table(tree.predict,teamPlayers.positionGroup))

            teamPlayers.positionGroup
tree.predict  QB  RB  TE  WR
          QB  89   0   0   3
          RB   2 225   0  10
          TE   0   0   0   0
          WR   4  61 129 239
```

Looks like it did pretty well. It correctly identified 89 of the 95 QBs in the test data and 225 of the 286 RBs. Not bad for using nothing but passes, rushes, and receptions.

But there's one important thing to note: it didn't classify anyone as a Tight End! In retrospect, this makes sense - how can a computer possibly know the difference between a WR and a TE using only receptions, rushes, and pass attempts? We're going to have to go back to the drawing board to find more data points. We'll need to better explore our data and the best tool for that is one of my guilty passions: data viz.


***
## Data Exploration to Find the TEs


* receptions
* aDoT
* Avg YpC
* % of Catches in Left/Center/Right of field
* % of targets inside the 20 yard line, 10 yard line, goal line
* penalties (holding??)
