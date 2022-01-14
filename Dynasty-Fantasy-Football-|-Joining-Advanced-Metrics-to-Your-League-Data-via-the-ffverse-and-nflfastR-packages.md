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

``library(ffscrapr)
library(dplyr)
library(tidyr)

##URL for My Personal Dynasty MFL league: https://www68.myfantasyleague.com/2021/home/24001#0

centaur <- mfl_connect(season = 2021, #could also use ff_connect()
                   league_id = 24001, # from the URL 
                   rate_limit_number = 3, 
                   rate_limit_seconds = 6)

centaur_summary <- ff_league(centaur)
str(centaur_summary)

centaur_rosters <- ff_rosters(centaur)``






