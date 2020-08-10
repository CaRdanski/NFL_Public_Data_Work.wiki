The data set provided by nflfastR and nflscrapR comes with a number of player names and player_ids. At the play-by-play level, these ids denote who passed the ball, who received the ball (if there was a pass,) and/or who rushed the ball (if there was a rush.) While this helps be clear with who took each action, it doesn't state specifically the position of the player who took that action. For example, did the Quarterback rush the ball? Did a Wide Receiver take an end-around hand off for 25 yards? Did the Running back catch a pass?

Adding information from another dataset contained in nflfastR - the roster dataset - solves this issue! It also allows us to explore other compelling pieces of information too, such as player age, height, weight, and even college background.

For now, I'll just stick to QB, RB, WR, and TE, as those are the most discussed positions and the most relevant for fantasy sports

## Part 1 - Why is roster info additive?
To begin, the play by play data does not explicitly state the position of the player that threw, caught, or rushed the ball. Having player positions helps us to analyze things like target splits, QB rushing efficiency, running back pass catching efficiency and much more. 
Having accurate player age, weight, and height on all metrics then expands that analysis exponentially - For Dynasty Fantasy Football, when do players typically see a decline in production? For general football analysis, is it better for a running back to be young, short, and heavy, or older and taller? How important is height to WR production?
accurate player age (via birthday,) height, weight, and specific position, which could be used for fantasy breakouts and/or other projections

..maybe a quick summarise() and ggplot histogram for age, weight, and height - facet by season or postion?

## Part 2 - The problem at hand...
### "Great!" You say, "Lets just join on player_id and get all the information!"
### _womp womp_

Unfortunately, there are a number of different player_ids, and the latest play-by-play data includes the newest NFL version... which is not included in the roster data.

the pbp data includes the new nfl_id, which is a set of 32 characters, broken by 4 dashes. Characters are a mix of numbers and letters

the roster data includes 
* nflId - (old version?) just a 7 digit number
* esbId - a combination of 3 letters and 6 numbers
* and gsis_id - 9 numbers, with a dash after the second character, almost always beginning with "00-"

So we can't cleanly join on any player_ids... But we've still got some options via player name, team, and season. And *maybe* we could even use player on-field stats to classify them as a certain position, which would give us a player position to join on as well.

## Part 3 - How accurate can we get?
So question 1) If we joined on team, season, and player first initial & last name, how many things would we get wrong?
Well, the first thing we need to do is make sure that the combination of information above is *unique* - if we had, say, multiple players with the same first initial and last name on a team in the same season, they might connect back to multiple different ages, weights, heights, etc from the roster data set. There's bound to be a few of these, so lets do some data blending and filter them out, making sure to keep track of what % of players that means we'd be excluding.

```
add code here
```
Now we're confident that there won't be any duplication from the pbp side, what about the roster side?

```
code
```
So we'll keep those 'exclusions' to the side for now and find a way to better match them later... but we're not done excluding just yet. 
How many players simply don't join on team/season/first initial & last name?

```
code
```
This is telling - we can get about X% accuracy by just following the steps above. The 80/20 rule continues to hold true, roughly.

But now what do we do with the other Y%? Some of those players are genuinely important fantasy players, for example. 

*lets use the data*

We can use summary information from the play-by-play data to classify players as QB, RB, WR, or TE

```
classification project
```

We could sit and tweak the model further, but I think we have enough to go off of, if we're only worried (for now) about fantasy-relevant QB/RB/WR/TE



4)Here's some cool stuff to do with it
Age trends
Position trends around height/weight
Certain roster types and their performance

Part 2 will be defensive players!