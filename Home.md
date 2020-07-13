# **Using Data to Classify NFL Player Positions**  - QB, WR, RB, and TE

The data set provided by nflfastR and nflscrapR comes with a number of player names and player_ids. At the play-by-play level, these ids denote who passed the ball, who received the ball (if there was a pass,) and/or who rushed the ball (if there was a rush.) While this helps be clear with who took each action, it doesn't state specifically the position of the player who took that action. For example, did the Quarterback rush the ball? Did a Wide Receiver take an end-around hand off for 25 yards? Did the Running back catch a pass? 

In this project, I use play by play data from 1999 to 2009 and roster data from the same time frame to train a simple model that will help classify NFL Player Positions in the years 2010 and on. The reason those time frames were chosen is because the player_id (or passer/receiver/rusher_id) in the nflfastR data set is a different format for 2010+, and so can't be cleanly joined to the roster data. If we can accurately classify these player positions, we may be able to more cleanly join on name, team, and position where no player_id is available.



**The data & fields of interest**

Roster data set:
* 
