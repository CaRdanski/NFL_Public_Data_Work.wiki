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
  select(mfl_id,fantasypros_id) 
    ##Since we're looking at an MFL league, that's the main player ID that we care about. We also want
    ##fantasypros_id to connect it to fantasypros data as below

player_values <- player_values_csv %>% 
  left_join(player_ids, by = c("fp_id" = "fantasypros_id")) %>% 
  select(mfl_id,ecr_2qb,ecr_pos,value_2qb)

centaur_values <- centaur_rosters %>% 
  left_join(player_values, by = c("player_id"="mfl_id")) %>% 
  arrange(franchise_id,desc(value_2qb))

A tibble: 332 × 13
   franchise_id franchise_name player_id player_name     pos   team    age roster_status draft_year draft_round ecr_2qb
   <chr>        <chr>          <chr>     <chr>           <chr> <chr> <dbl> <chr>         <chr>      <chr>         <dbl>
 1 0001         Booze Hounds   13589     Allen, Josh     QB    BUF    25.6 ROSTER        2018       1               2.9
 2 0001         Booze Hounds   13128     Cook, Dalvin    RB    MIN    26.4 ROSTER        2017       2              20  
 3 0001         Booze Hounds   14833     Jeudy, Jerry    WR    DEN    22.7 ROSTER        2020       1              64.7
 4 0001         Booze Hounds   15253     Etienne, Travis RB    JAC    22.9 ROSTER        2021       1              67.9
 5 0001         Booze Hounds   14841     Claypool, Chase WR    PIT    23.5 ROSTER        2020       2              74.8
 6 0001         Booze Hounds   14105     Brown, Marquise WR    BAL    24.6 ROSTER        2019       1              78.4
 7 0001         Booze Hounds   13138     Hunt, Kareem    RB    CLE    26.4 ROSTER        2017       3              84.4
 8 0001         Booze Hounds   13146     Conner, James   RB    ARI    26.7 ROSTER        2017       3             119  
 9 0001         Booze Hounds   12611     Goff, Jared     QB    DET    27.2 ROSTER        2016       1             130  
10 0001         Booze Hounds   15261     Hubbard, Chuba  RB    CAR    22.6 ROSTER        2021       4             142  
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
 1 0005         "Nathan Bennett"                                             49097 13251 18931     0 16915
 2 0012         "Wisconsin Beers"                                            45848 16631 17840     0 11377
 3 0003         "new World order"                                            45337 14945  6764     0 23628
 4 0009         "The Hogs"                                                   39178 10660 20124     0  8394
 5 0011         "Bounty Plush"                                               36066  8389 10355     0 17322
 6 0001         "Booze Hounds"                                               28361 10332 11722     0  6307
 7 0006         "Angel Pettitt"                                              27596  7172  9751     0 10673
 8 0010         "Pathetic Use of Potential "                                 26904  5714  8563     0 12627
 9 0002         "Davante & DangeRuss"                                        25610  7887   795     0 16928
10 0008         "CENTAUR'S"                                                  25273  7457 12599     0  5217
11 0007         "Hammer Time"                                                23229  6269  6300     0 10660
12 0004         "The Revengers"                                              13339  2225  4927     0  6187

```

So this is a great start! 

(except the tight ends all show as zero which we will need to fix and/or re-run the data when fantasypros is properly updated)

We can tell the strengths and weaknesses of each dynasty team and who should be playing for better draft position (tanking) or making a few trades to take them over the edge for the 'ship!

**BUT** just knowing the consensus value of each of your players may not be enough to make all of the best decisions. An analytically-minded dynasty player knows that there are a few more key fields that could be added.

I'm basing a lot of this on the Dynasty Dominator: https://www.amazon.com/Dynasty-Dominator-Reloaded-Building-Beyond/dp/B09M5HL5NS
Which explains that things like peak performance age by position and a period of proven performance are important factors in who you should trade for and trade away



