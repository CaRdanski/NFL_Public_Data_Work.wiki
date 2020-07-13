# **Using Data to Classify NFL Player Positions**  - QB, WR, RB, and TE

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
* passer/rusher/receiver name and id
* binary flags for things like dropback, rush, pass, receiving TD, rushing TD, etc
* quantitative fields like yards gained, expected points added, and air yards
* descriptive fields like run gap and pass location (left/center/right)
* down, distance, and field position

***

_Methodology_

Summarize passing, receiving, and rushing metrics at the player level, as well as other fields mentioned above, and use roughly 80% of the training data to classify the other 20% and check accuracy. 

Once satisfied with the level of accuracy, the same methodology will be used on the data set for the years 2010 and beyond, then checked anecdotally and/or against other publicly available datasets


***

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
  group_by(passer_id,passer_player_name) %>%
  summarise(plays = n()) %>%
  rename(id = passer_id) %>%
  drop_na(id) %>%
  drop_na(passer_player_name)
  

roster_playerid <- roster %>%
  group_by(teamPlayers.gsisId,teamPlayers.displayName,teamPlayers.positionGroup) %>%
  summarise() %>%
  rename(id = teamPlayers.gsisId)%>%
  drop_na(id)

##Join the tables together on the id field. The inner_join function will keep only those records that have a match in both datasets and returns all the columns from both
join_passerid <- inner_join(pbp_playerid,roster_playerid,by = "id")

```
Now lets take a look at the data itself - the head function gives us the first few records. remember, we're looking at players that were listed as the 'passer' on individual plays from 1999 to 2009

```

join_passerid %>% head

  id         passer_player_name plays teamPlayers.displayName teamPlayers.positionGroup
  <chr>      <chr>              <int> <chr>                   <chr>                    
1 00-0000098 L.Aguiar               1 Louie Aguiar            SPEC                     
2 00-0000104 T.Aikman             774 Troy Aikman             QB                       
3 00-0000210 J.Allen                2 James Allen             RB                       
4 00-0000251 M.Alstott              1 Mike Alstott            RB                       
5 00-0000339 R.Anderson             3 Richie Anderson         RB                       
6 00-0000722 T.Banks             1193 Tony Banks              QB  
  
```

We find out a few things very quickly! For one, our join seems to work well - all the names seem to line up, and from what we know anecdotally, we can tell that 'T.Aikman' *is* a quarterback, which is the position that was brought in from the roster data. Also, we see that not all passers are Quarterbacks! While this may seem intuitive (ex: we all remember that trick play where the RB threw the ball after a handoff,) it's important for classification because we won't be able to simply say 'if they're ever listed as a passer, classify them as a QB'