## Key data sources
There are a number of amazing data sources available in R if you're interested in NFL Fantasy Football.
The packages I'll be including here are:

### ffverse
Found here https://github.com/ffverse | **created/curated by Tan Ho** 
Includes 3 packages

* **ffscrapr** - this package contains much of the key information we'll need to pull in first. It gives the ability to scrape league information from myfantasyleague.com, espn, sleeper, and fleaflicker. Information includes league settings, current rosters, past transactions, and even weekly player scoring according to your scoring settings

* **ffpros** - this package gives us a couple different useful dataframes, such as expert consensus rankings and projections from fantasypros.com

* **ffsimulator** - this package takes your league data and simulates possible outcomes. I will not be covering this piece for now, but definitely worth looking into if you're reading this!

### nflverse
Found here https://github.com/nflverse | **contributors include Ben Baldwin, Sebastian Carl, Lee Sharpe, and Tan Ho**

Includes half a dozen packages. Here are the few we will use below:

* **nflfastR** - contains NFL play-by-play, with more than 300 fields for each play

* **nfldata** - contains other summary data sets, such as rosters, game outcomes, and draft information


# Part 1: Retrieve League Data with ffverse

As shown in the vignette (for the mfl version) here _https://ffscrapr.ffverse.com/articles/mfl_basics.html_, the ff_connect() functions allow you to retrieve information from your league's site



```
library(ffscrapr)
library(dplyr)
library(tidyr)
library(ggplot2) ##for cool charts later
library(ggridges) ##other cool charts

##URL for My Personal Dynasty MFL league: https://www68.myfantasyleague.com/2021/home/24001#0

centaur <- mfl_connect(season = 2021, #could also use ff_connect()
                   league_id = 24001, # from the URL 
                   rate_limit_number = 3, 
                   rate_limit_seconds = 6)

centaur_summary <- ff_league(centaur)
str(centaur_summary)

tibble [1 × 17] (S3: tbl_df/tbl/data.frame)
 $ league_id        : chr "24001"
 $ league_name      : chr "SafeLeagues Best Ball Dynasty 002 - Centaur (SF)"
 $ season           : int 2021
 $ league_type      : chr NA
 $ franchise_count  : num 12
 $ qb_type          : chr "2QB/SF"
 $ idp              : logi FALSE
 $ scoring_flags    : chr "1_ppr"
 $ best_ball        : logi TRUE
 $ salary_cap       : logi FALSE
 $ player_copies    : num 1
 $ years_active     : chr "2018-2021"
 $ qb_count         : chr "1-2"
 $ roster_size      : num 28
 $ league_depth     : num 336
 $ draft_type       : chr "email draft"
 $ draft_player_pool: chr "Both"

## From this, we can tell it's a 12 team league, 28-man rosters, Superflex (non-IDP,) PPR, and (because it's the best format) it's bestball

centaur_rosters <- ff_rosters(centaur) ##this will be our key starting data set

# A tibble: 332 × 10
   franchise_id franchise_name player_id player_name   pos   team    age roster_status draft_year draft_round
   <chr>        <chr>          <chr>     <chr>         <chr> <chr> <dbl> <chr>         <chr>      <chr>      
 1 0001         Booze Hounds   13138     Hunt, Kareem  RB    CLE    26.4 ROSTER        2017       3          
 2 0001         Booze Hounds   13128     Cook, Dalvin  RB    MIN    26.4 ROSTER        2017       2          
 3 0001         Booze Hounds   12611     Goff, Jared   QB    DET    27.2 ROSTER        2016       1          
 4 0001         Booze Hounds   10276     Ingram, Mark  RB    NOS    32   ROSTER        2011       1          
 5 0001         Booze Hounds   10308     Cobb, Randall WR    GBP    31.4 ROSTER        2011       2          
 6 0001         Booze Hounds   13589     Allen, Josh   QB    BUF    25.6 ROSTER        2018       1          
 7 0001         Booze Hounds   12676     Henry, Hunter TE    NEP    27.1 ROSTER        2016       2          
 8 0001         Booze Hounds   13364     Carson, Chris RB    SEA    27.3 ROSTER        2017       7          
 9 0001         Booze Hounds   11516     Doyle, Jack   TE    IND    31.7 ROSTER        2013       NA         
10 0001         Booze Hounds   13146     Conner, James RB    ARI    26.7 ROSTER        2017       3          
# … with 322 more rows
```



After successfully connecting to our league roster information, we can now use data from the ffpros package to join in current expert valuations



```
player_values_csv <- dp_values("values-players.csv")

player_ids <- dp_playerids() %>% 
  select(mfl_id,fantasypros_id,gsis_id)
    ##Since we're looking at an MFL league, that's the main player ID that we care about. We also want
    ##fantasypros_id to connect it to fantasypros data as below
    ##and gsis_id to connect it to the nflfastR data table later

player_values <- player_values_csv %>% 
  left_join(player_ids, by = c("fp_id" = "fantasypros_id")) %>% 
  select(mfl_id,gsis_id,ecr_2qb,ecr_pos,value_2qb)

centaur_values <- centaur_rosters %>% 
  left_join(player_values, by = c("player_id"="mfl_id")) %>% 
  arrange(franchise_id,desc(value_2qb))

# A tibble: 332 × 14
   franchise_id franchise_name player_id player_name     pos   team    age roster_status draft_year draft_round gsis_id  
   <chr>        <chr>          <chr>     <chr>           <chr> <chr> <dbl> <chr>         <chr>      <chr>       <chr>    
 1 0001         Booze Hounds   13589     Allen, Josh     QB    BUF    25.6 ROSTER        2018       1           00-00348…
 2 0001         Booze Hounds   13128     Cook, Dalvin    RB    MIN    26.4 ROSTER        2017       2           00-00338…
 3 0001         Booze Hounds   14833     Jeudy, Jerry    WR    DEN    22.7 ROSTER        2020       1           00-00364…
 4 0001         Booze Hounds   15253     Etienne, Travis RB    JAC    23   ROSTER        2021       1           00-00369…
 5 0001         Booze Hounds   14841     Claypool, Chase WR    PIT    23.5 ROSTER        2020       2           00-00363…
 6 0001         Booze Hounds   14105     Brown, Marquise WR    BAL    24.6 ROSTER        2019       1           00-00356…
 7 0001         Booze Hounds   13138     Hunt, Kareem    RB    CLE    26.4 ROSTER        2017       3           00-00339…
 8 0001         Booze Hounds   15331     Freiermuth, Pat TE    PIT    23.2 ROSTER        2021       2           00-00368…
 9 0001         Booze Hounds   13146     Conner, James   RB    ARI    26.7 ROSTER        2017       3           00-00335…
10 0001         Booze Hounds   12611     Goff, Jared     QB    DET    27.2 ROSTER        2016       1           00-00331…
# … with 322 more rows, and 3 more variables: ecr_2qb <dbl>, ecr_pos <dbl>, value_2qb <int>
```


Here you can see all the rostered players now have an expert consensus value attached to them! 

Just as a quick aside, lets see the summary values of each team (I won't tell you which one is mine)



```
value_summary <- centaur_values %>% 
  group_by(franchise_id, franchise_name,pos) %>% 
  summarise(total_value = sum(value_2qb,na.rm = TRUE)) %>% 
  ungroup() %>% 
  group_by(franchise_id,franchise_name) %>% 
  mutate(team_value = sum(total_value)) %>% 
  ungroup() %>% 
  pivot_wider(names_from = pos, values_from = total_value) %>% 
  arrange(desc(team_value))

A tibble: 12 × 7
   franchise_id franchise_name                                          team_value    QB    RB    TE    WR
   <chr>        <chr>                                                        <int> <int> <int> <int> <int>
 1 0005         "Nathan Bennett"                                             50037 13132 18956  1086 16863
 2 0003         "new World order"                                            46455 14952  6920  1021 23562
 3 0012         "Wisconsin Beers"                                            45878 16606 17807   124 11341
 4 0009         "The Hogs"                                                   42442 10680 20324  3022  8416
 5 0011         "Bounty Plush"                                               40655  8532 10339  4554 17230
 6 0006         "Angel Pettitt"                                              34386  7199  9745  6935 10507
 7 0010         "Pathetic Use of Potential "                                 31190  5754  8655  4174 12607
 8 0001         "Booze Hounds"                                               29820 10350 11712  1500  6258
 9 0002         "Davante & DangeRuss"                                        27806  8069   815  2076 16846
10 0008         "CENTAUR'S"                                                  25799  7498 12811   221  5269
11 0007         "Hammer Time"                                                23740  6229  6263   581 10667
12 0004         "The Revengers"                                              17820  2200  4932  4606  6082

```


So this is a great start! 

We can tell the strengths and weaknesses of each dynasty team and who should be playing for better draft position (tanking) or making a few trades to take them over the edge for the 'ship!

**BUT** just knowing the consensus value of each of your players may not be enough to make all of the best decisions. An analytically-minded dynasty player knows that there are a few more key fields that could be added.

I'm basing a lot of this on the Dynasty Dominator: https://www.amazon.com/Dynasty-Dominator-Reloaded-Building-Beyond/dp/B09M5HL5NS
Which explains that things like peak performance age by position and a period of proven performance are important factors in who you should trade for and trade away. In the following section, I'll use the nflfastR package to transform play-by-play data into detailed weekly data, which will allow us to not only measure fantasy scoring (which is already available in the ffverse package) but also the points a player scored above or below the streaming option for the week at that position (I'll call these 'starter points') as well as things like EPA per play and count of weeks where they were starter-worthy.

# Part 2: Blend NFL play-by-play data to add metrics that matter

In order to get to the metrics mentioned above, we'll need to summarize the data in a way that connects back to the table of league data we just pulled together. This means everything will need to be grouped by player, season, and week. The code below will pull in all records, then filter, group by, and summarize. 

Fields we're pulling:
* Fantasy Points
* Fantasy Rank for the week
* Starter Points (defined as points above the non-starters, given a 12 team league with typical roster construction)
* Binary Starter Yes/No for the week

And once we combine the two tables, we can also use date fields to calculate the age of the player at each weekly data point



```
library(nflfastR)
library(tidyverse)
library(na.tools)

###Load roster data
future:plan("multisession")
roster <- fast_scraper_roster(2009:2021)

roster_skinny <- roster %>% 
  filter(position %in% c("RB","WR","QB","TE")) %>% 
  select(season,team,position,full_name,gsis_id,birth_date,height,weight,headshot_url) %>% 
  filter(!is.na(team))

roster_skinny$team <- str_replace(roster_skinny$team,"OAK","LV")
roster_skinny$team <- str_replace(roster_skinny$team,"SD","LAC")
roster_skinny$team <- str_replace(roster_skinny$team,"STL","LA")


##future::plan("multisession")  ##Use this when loading more than 1 or 2 years
seasons <- 2012:2021 ##While the league info is just a snapshot in time, we want historical data (grabbing the last 10 years here) for our players 
pbp <- load_pbp(seasons)

pbp_skinny <- pbp %>% ##There's 300+ fields in this table, so lets shave that down a bit
  filter(season_type == "REG", ##Regular season games only
         penalty == 0) %>% 
  select(season,
         week,
         game_id,
         posteam,
         defteam,
         play_id,
         play_type,
         play_type_nfl,
         ##down,
         ##ydstogo,
         ##yardline_100,
         yards_gained,
         ##score_differential,
         desc,
         rusher_player_name,
         rusher_player_id,
         receiver_player_name,
         receiver_player_id,
         passer_player_name,
         passer_player_id,
         pass,
         rush,
         interception,
         touchdown,
         fumble_lost,
         game_date,
         fantasy_player_name,
         fantasy_player_id,
         passer_id,
         complete_pass,
         air_yards,
         epa,
         cpoe
  )

rusher_pbp <- pbp_skinny %>% 
  filter(play_type_nfl %in% c("RUSH"),
         !play_type %in% c("qb_kneel","qb_spike")) %>% 
  group_by(season,posteam,defteam,week,game_date,game_id,fantasy_player_name,fantasy_player_id) %>% 
  rename(player_id = fantasy_player_id) %>% 
  summarize(Rushing.Yards = sum(yards_gained),
            Rushes = n(), 
            Rush.TDs = sum(touchdown),
            Rusher.Fumbles = sum(fumble_lost),
            Rushing.EPA = sum(epa)
            )

rec_pbp <- pbp_skinny %>% 
  filter(play_type_nfl %in% c("PASS"),
         !play_type %in% c("qb_kneel","qb_spike")) %>% 
  group_by(season,posteam,defteam,week,game_date,game_id,fantasy_player_name,fantasy_player_id) %>%
  rename(player_id = fantasy_player_id) %>% 
  summarize(Receiving.Yards = sum(yards_gained),
            Targets = n(),
            Receptions = sum(complete_pass),
            Rec.TDs = sum(touchdown),
            Receiver.Fumbles = sum(fumble_lost),
            Rec.EPA = sum(epa),
            Rec.Airyards = sum(air_yards)
        )  

passer_pbp <- pbp_skinny %>% 
  filter(play_type_nfl %in% c("PASS"),
         !play_type %in% c("qb_kneel","qb_spike")) %>%
  group_by(season,posteam,defteam,week,game_date,game_id,passer_player_name,passer_id) %>%
  rename(player_id = passer_id) %>% 
  summarize(Passing.Yards = sum(yards_gained),
            Total.Passes = n(),
            INTs = sum(interception), 
            Pass.TDs = sum(touchdown),
            Pass.EPA = sum(epa),
            sum.CPOE = sum(cpoe)
            ) 

rec_rush_join_1 <- full_join(rec_pbp,rusher_pbp, by = c("player_id","season","week","game_id","game_date"))
player_data1 <- full_join(rec_rush_join_1,passer_pbp, by = c("player_id","season","week","game_id","game_date")) 

player_data2 <- player_data1 %>%
  mutate(FF.PPR.Points.Pass.4 = na.replace((Passing.Yards/25),0)+na.replace((Pass.TDs*4),0)-na.replace((INTs*2),0)+na.replace((Rushing.Yards/10),0)+
           na.replace((Rush.TDs*6),0)+na.replace(Receptions,0)+na.replace((Receiving.Yards/10),0)+na.replace((Rec.TDs*6),0)-
           na.replace((Receiver.Fumbles*2),0)-na.replace((Rusher.Fumbles*2),0)
  ) ##Can adjust this to your league's scoring settings, or even calculate multiple scoring types into multiple columns


player_data <- player_data2 %>% ##Clean up some of the messiness in the able and add 'total touches'
  mutate(player_name = ifelse(!is.na(fantasy_player_name.x), fantasy_player_name.x,
                              ifelse(!is.na(fantasy_player_name.y), fantasy_player_name.y, passer_player_name))) %>%
  mutate(team = ifelse(!is.na(posteam.x), posteam.x,
                       ifelse(!is.na(posteam.y), posteam.y, posteam)))%>% 
  mutate(def_team = ifelse(!is.na(defteam.x),defteam.x,
                           ifelse(!is.na(defteam.y),defteam.y,defteam))) %>% 
  select(-fantasy_player_name.x,-fantasy_player_name.y,-passer_player_name,-posteam.x,-posteam.y,-posteam,-defteam.x,-defteam.y,-defteam) %>%  
  select(player_name,team,season,everything()) %>% 
  mutate_if(is.numeric, funs(replace_na(., 0))) %>% 
  mutate(Total.Touches = Total.Passes+Targets+Rushes)


###Add roster data to player level
###First Check to see what falls off, fix if needed
falls_off_pbp <- anti_join(player_data,roster_skinny,by = c("season","team","player_id" = "gsis_id"))
x <- falls_off_pbp %>% 
  group_by(season,team) %>% 
  summarize(count = n()) ##All players that fall off are what we could consider 'backup players', but some are fantasy relevant for certain weeks, e.g. backup QBs
falls_off_roster <- anti_join(roster_skinny,player_data,by = c("season","team","gsis_id" = "player_id"))
z <- falls_off_roster %>% 
  group_by(season,team) %>% 
  summarize(count = n())
###reasonable amount fall off, assuming some rostered players never get a target, carry, or snap at QB


player_data_w_roster <- inner_join(player_data,roster_skinny,by = c("season","team","player_id" = "gsis_id"))

player_data_w_roster <- player_data_w_roster %>% 
  mutate(flex_position = case_when(
                          position %in% c("RB","WR","TE") ~ "FLEX",
                          TRUE ~ position
  ))

###blend to calculate fantasy points, weekly fantasy position ranks, and annual fantasy position ranks
player_data_pos_ranks <- player_data_w_roster %>% 
  arrange(season, week, position, desc(FF.PPR.Points.Pass.4)) %>%
  group_by(season, week, position) %>%
  mutate(weekly_fantasy_rank_ppr_4 = rank(desc(FF.PPR.Points.Pass.4), ties.method = "first")) %>% 
  arrange(season, week, flex_position, desc(FF.PPR.Points.Pass.4)) %>%
  group_by(season, week, flex_position) %>%
  mutate(weekly_flex_rank_ppr_4 = rank(desc(FF.PPR.Points.Pass.4), ties.method = "first"))  

# A tibble: 5,281 × 37
# Groups:   season, week, flex_position [81]
   player_name team  season  week game_date  game_id         player_id  Receiving.Yards Targets Receptions Rec.TDs Receiver.Fumbles
   <chr>       <chr>  <dbl> <int> <chr>      <chr>           <chr>                <dbl>   <dbl>      <dbl>   <dbl>            <dbl>
 1 A.Hooker    TEN     2021     1 2021-09-12 2021_01_ARI_TEN 00-0035632               6       1          1       0                0
 2 M.Farley    TEN     2021     1 2021-09-12 2021_01_ARI_TEN 00-0032496               0       0          0       0                0
 3 A.Ingold    LV      2021     1 2021-09-13 2021_01_BAL_LV  00-0035125              22       4          4       0                0
 4 K.Smith     ATL     2021     1 2021-09-12 2021_01_PHI_ATL 00-0030968              18       3          3       0                0
 5 P.Ricard    BAL     2021     1 2021-09-13 2021_01_BAL_LV  00-0033376              15       3          2       0                0
 6 C.Ham       MIN     2021     1 2021-09-12 2021_01_MIN_CIN 00-0032918               9       2          2       0                0
 7 M.Burton    KC      2021     1 2021-09-12 2021_01_CLE_KC  00-0031595               0       0          0       0                0
 8 G.Nabers    LAC     2021     1 2021-09-12 2021_01_LAC_WAS 00-0035908               0       0          0       0                0
 9 A.Janovich  CLE     2021     1 2021-09-12 2021_01_CLE_KC  00-0032956               0       1          0       0                0
10 J.Cabinda   DET     2021     1 2021-09-12 2021_01_SF_DET  00-0034171               0       1          0       0                0
# … with 5,271 more rows, and 25 more variables: Rec.EPA <dbl>, Rec.Airyards <dbl>, Rushing.Yards <dbl>, Rushes <dbl>,
#   Rush.TDs <dbl>, Rusher.Fumbles <dbl>, Rushing.EPA <dbl>, Passing.Yards <dbl>, Total.Passes <dbl>, INTs <dbl>,
#   Pass.TDs <dbl>, Pass.EPA <dbl>, sum.CPOE <dbl>, FF.PPR.Points.Pass.4 <dbl>, def_team <chr>, Total.Touches <dbl>,
#   position <chr>, full_name <chr>, birth_date <date>, height <chr>, weight <chr>, headshot_url <chr>,
#   flex_position <chr>, weekly_fantasy_rank_ppr_4 <int>, weekly_flex_rank_ppr_4 <int>
  
```



This data set we now have is pretty powerful - weekly fantasy points and positional rankings as well as a large number of other metrics that may be fantasy relevant. Especially in dynasty, we may be interested in metrics that are more stable year-over-year, such as EPA and airyards.

Before we join the two data sets together, let's go through the steps to add 'starter points' below. We'll create a table that filters to just to those weekly values, then join that back to the core data source via position. We can then subtract the difference from any one player's weekly performance and get their 'starter points.' You'll see I've used the typical 12 team league standard roster settings - the way the math works out, if a WR scored more than the 25th ranked WR for the week, they've gained positive starter points (since each team must start 2 WRs, so we care about the top 24) 

Though obviously the league and team owners may never perfectly start the top starters, this is a good way to get at the data to understand what better moves they could have made. More importantly, it helps us analyze player relevance for dynasty.



```
replacement_level <- player_data_pos_ranks %>% 
  filter(position == "RB" & weekly_fantasy_rank_ppr_4 == 25
          | position =="WR" & weekly_fantasy_rank_ppr_4 ==25
          | position =="QB" & weekly_fantasy_rank_ppr_4 ==13
          | position == "TE" & weekly_fantasy_rank_ppr_4 == 13) %>% 
  select(season,week,position,FF.PPR.Points.Pass.4) %>% 
  rename(rep_lvl_pos_FF_points = FF.PPR.Points.Pass.4)

replacement_flex <- player_data_pos_ranks %>% 
  filter(flex_position == "FLEX" & weekly_flex_rank_ppr_4 == 61) %>% 
  select(season,week,flex_position,FF.PPR.Points.Pass.4) %>% 
  rename(rep_lvl_flex_FF_points = FF.PPR.Points.Pass.4)

player_data_w_replacement_lvl1 <- full_join(player_data_pos_ranks,replacement_level, by = c("season","week","position","flex_position"))
player_data_w_replacement_lvl2 <- full_join(player_data_w_replacement_lvl1,replacement_flex, by = c("season","week","flex_position"))

ff_player_weekly_data <- player_data_w_replacement_lvl2 %>% 
  filter(position %in% c('QB','RB','WR','TE')) %>% 
  mutate(starter_points = FF.PPR.Points.Pass.4 - rep_lvl_pos_FF_points,
         flex_starter_points = FF.PPR.Points.Pass.4 - rep_lvl_flex_FF_points,
         pos_starter_boolean = ifelse(FF.PPR.Points.Pass.4 > rep_lvl_pos_FF_points, 1, 0),
         flex_starter_boolean = ifelse(FF.PPR.Points.Pass.4 > rep_lvl_pos_FF_points,1,
                                       ifelse(FF.PPR.Points.Pass.4 > rep_lvl_flex_FF_points,1,0))
         )

# A tibble: 14,832 × 43
# Groups:   season, week, flex_position [104]
   player_name team  season  week game_date  game_id         player_id  Receiving.Yards Targets Receptions Rec.TDs Receiver.Fumbles
   <chr>       <chr>  <dbl> <int> <chr>      <chr>           <chr>                <dbl>   <dbl>      <dbl>   <dbl>            <dbl>
 1 S.Watkins   KC      2019     1 2019-09-08 2019_01_KC_JAX  00-0031325             198      11          9       3                0
 2 C.McCaffrey CAR     2019     1 2019-09-08 2019_01_LA_CAR  00-0033280              81      11         10       0                0
 3 A.Ekeler    LAC     2019     1 2019-09-08 2019_01_IND_LAC 00-0033699              96       7          6       2                0
 4 D.Jackson   PHI     2019     1 2019-09-08 2019_01_WAS_PHI 00-0026189             154       9          8       2                0
 5 J.Ross III  CIN     2019     1 2019-09-08 2019_01_CIN_SEA 00-0033460             158      12          7       2                0
 6 D.Hopkins   HOU     2019     1 2019-09-09 2019_01_HOU_NO  00-0030564             111      13          8       2                0
 7 M.Brown     BAL     2019     1 2019-09-08 2019_01_BAL_MIA 00-0035662             147       5          4       2                0
 8 T.Hilton    IND     2019     1 2019-09-08 2019_01_IND_LAC 00-0029608              87       9          8       2                0
 9 E.Engram    NYG     2019     1 2019-09-08 2019_01_NYG_DAL 00-0033881             116      14         11       1                0
10 D.Henry     TEN     2019     1 2019-09-08 2019_01_TEN_CLE 00-0032764              75       2          1       1                0
# … with 14,822 more rows, and 31 more variables: Rec.EPA <dbl>, Rec.Airyards <dbl>, Rushing.Yards <dbl>, Rushes <dbl>,
#   Rush.TDs <dbl>, Rusher.Fumbles <dbl>, Rushing.EPA <dbl>, Passing.Yards <dbl>, Total.Passes <dbl>, INTs <dbl>,
#   Pass.TDs <dbl>, Pass.EPA <dbl>, sum.CPOE <dbl>, FF.PPR.Points.Pass.4 <dbl>, def_team <chr>, Total.Touches <dbl>,
#   position <chr>, full_name <chr>, birth_date <date>, height <chr>, weight <chr>, headshot_url <chr>,
#   flex_position <chr>, weekly_fantasy_rank_ppr_4 <int>, weekly_flex_rank_ppr_4 <int>, rep_lvl_pos_FF_points <dbl>,
#   rep_lvl_flex_FF_points <dbl>, starter_points <dbl>, flex_starter_points <dbl>, pos_starter_boolean <dbl>,
#   flex_starter_boolean <dbl>

```

I'm happy with this data set, but our data set from part one is summarized to the player level, not the individual-week level. If we want to join the two, we'll need to do some further summarizing. 

I also took the liberty of paring down the fields to just a few interesting ones - you could certainly pull in all the sums, season averages, and weekly averages of all the metrics, but for this example, lets focus on a handful.

```
ff_player_season_data <- ff_player_weekly_data %>% ##grouping at season first, for szn avgs, count of games, etc
  mutate(games = 1) %>% 
  group_by(player_name, player_id,season) %>% 
  summarise_if(is.numeric,list(sum=sum,weekly_avg = mean),na.rm = TRUE) %>% 
  select(-week_sum,-week_weekly_avg,-weekly_fantasy_rank_ppr_4_sum,-weekly_flex_rank_ppr_4_sum)

ff_player_data <- ff_player_season_data %>% 
  group_by(player_id) %>% ##removing player_name because it causes some dups, e.g. 'Jos.Allen' vs 'J.Allen' even though they have the same id
  select(-season) %>% 
  summarise_if(is.numeric,list(sum = sum,szn_avg = mean),na.rm = TRUE)

player_data_skinny <- full_join(ff_player_data,centaur_values, by = c("player_id"= "gsis_id")) %>% 
  mutate(starter_percent = pos_starter_boolean_sum_sum/games_sum_sum
         ,flex_starter_percent = flex_starter_boolean_sum_sum/games_sum_sum
         ,years_in_league = as.numeric(format(Sys.Date(),format="%Y"))-as.numeric(draft_year)) %>% 
  select(dynasty_franchise = franchise_name
         ,franchise_id
         ,player_name
         ,pos
         ,nfl_team = team
         ,age
         ,draft_year
         ,years_in_league
         ,draft_round
         ,sf_dynasty_value = value_2qb
         ,games_played = games_sum_sum ##defined as games with a pass, rush, or target
         ,total_fantasy_points = FF.PPR.Points.Pass.4_sum_sum ##scoring settings of PPR and pass TD = 4 pts
         ,starter_weeks = pos_starter_boolean_sum_sum
         ,flex_starter_weeks = flex_starter_boolean_sum_sum
         ,starter_percent
         ,flex_starter_percent
         ,total_starter_points = starter_points_sum_sum
         ,total_flex_starter_points = flex_starter_points_sum_sum
         ,total_touches = Total.Touches_sum_sum ##defined as a pass, rush, or target
         ,avg_weekly_starter_points = starter_points_weekly_avg_szn_avg
         ,avg_szn_touches = Total.Touches_sum_szn_avg) %>% 
  arrange(desc(sf_dynasty_value))

# A tibble: 6 × 21
  dynasty_franchise         franchise_id player_name   pos   nfl_team   age draft_year years_in_league draft_round sf_dynasty_value games_played total_fantasy_po…
  <chr>                     <chr>        <chr>         <chr> <chr>    <dbl> <chr>                <dbl> <chr>                  <int>        <dbl>             <dbl>
1 The Hogs                  0009         Mahomes, Pat… QB    KCC       26.3 2017                     5 1                      10018           46             1017.
2 Nathan Bennett            0005         Taylor, Jona… RB    IND       23   2020                     2 2                       9948           32              629.
3 Booze Hounds              0001         Allen, Josh   QB    BUF       25.6 2018                     4 1                       9831           49             1068.
4 Wisconsin Beers           0012         Murray, Kyler QB    ARI       24.4 2019                     3 1                       9098           46              980.
5 Nathan Bennett            0005         Jefferson, J… WR    MIN       22.6 2020                     2 1                       8721           33              589 
6 <font color='ffffff'>new… 0003         Chase, Ja'Ma… WR    CIN       21.9 2021                     1 1                       8680           17              306.
# … with 9 more variables: starter_weeks <dbl>, flex_starter_weeks <dbl>, starter_percent <dbl>, flex_starter_percent <dbl>, total_starter_points <dbl>,
#   total_flex_starter_points <dbl>, total_touches <dbl>, avg_weekly_starter_points <dbl>, avg_szn_touches <dbl>
```


# Part 3: Visualize to tell the story

(googles ggplot cheat sheet)

### Exploratory Analysis

### Takeaways and Ongoing Use 



