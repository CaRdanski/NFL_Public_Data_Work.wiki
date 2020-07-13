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

##To Begin, lets just get the id's and see what joins cleanly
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

join_passerid <- inner_join(pbp_playerid,roster_playerid,by = "id")

join_passerid %>% head
```