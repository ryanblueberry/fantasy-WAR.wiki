Several functions are written into the code that retrieve some basic dataframes that make up the data that calculates WAR. This will instruct on how to get these dataframes and what is in them.

First I will discuss how the WAR class is used and what the settings mean. The easiest way to do this is to write out the code fully.

`war_2021_half=WAR(season = 2021,scoring = 0.5, teams = 12, qb = 1, rb = 2, wr = 2, te = 1, flex = 1, k = 1, dst = 1`

The season variable is which season the data is pulled from, and the scoring variable is how many points per reception there are which at this time can only be 0 for standard, 0.5 for half-PPR, or 1 for PPR scoring. The teams variable is how many teams are in the league, and each position variable is how many players at that position are being started per week.  Currently, only the slots above are available but I do plan to add a superflex spot at some point.  






