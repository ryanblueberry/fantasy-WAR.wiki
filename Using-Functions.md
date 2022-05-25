Several functions are written into the code that retrieve some basic dataframes that make up the data that calculates WAR. This will instruct on how to get these dataframes and what is in them.

First I will discuss how the WAR class is used and what the settings mean. The easiest way to do this is to write out the code fully.

`war_2021_half = WAR(season = 2021,scoring = 0.5, teams = 12, qb = 1, rb = 2, wr = 2, te = 1, flex = 1, sflex = 1, k = 1, dst = 1)`

The season variable is which season the data is pulled from, and the scoring variable is how many points per reception there are which at this time can only be 0 for standard, 0.5 for half-PPR, or 1 for PPR scoring. The teams variable is how many teams are in the league, and each position variable is how many players at that position are being started per week. Flex positions include RB/WR/TE and sflex positions are superflex, which includes positions QB/RB/WR/TE.

`week = war_2021_half.get_week()`

This function returns the weekly outputs generated from the nflfastR database mostly using cooperdff's [nfl_data_py](https://github.com/cooperdff/nfl_data_py) program to retrieve the data.  This returns a dataframe with weekly data for each player, with columns as follows, ['player_id', 'player_name', 'recent_team', 'season', 'week','season_type', 'fantasy_points', 'fantasy_points_ppr', 'position', 'team', 'fantasy_points_half']. This dataframe only includes positions QB, RB, WR, and TE.

`espn_data = war_2021_half.get_espn_data()`

This function returns much of the same data as the get_week() function but this also includes the projected and actual half-PPR points scored according to the ESPN format.  Additionally, this dataframe also includes kickers and defense/special teams, whose scores are based upon ESPN standard fantasy scoring for those positions.

`top_proj = war_2021_half.get_proj(Top = True)`

`rep_proj = war_2021_half.get_proj(Top = False)`

This function returns a dataframe with the top or replacement level starters as projected by ESPN.  If Top is True in this function it will return the top x at each position for each week, with x being the number of teams designated multiplied by the number of starters on each team at that position.  I.e. in a 12-team league that starts 1 QB and 2 RBs, there will be the top 12 projected quarterbacks each week and the top 24 projected running backs.  

`ave, std = war_2021_half.get_team_ave()`

This function returns the combined score of each position's average starter multiplied by the number of starting spots that position has.  It also returns the standard deviation of that team of average starters scores.

`war_data = war_2021_half.get_war()`

This function returns a table with the WAR for each player for the season, along with some other win probability averages that go into WAR.

`war_2021_half.get_war_plot(numplayers = 50)`

This function returns a horizontal bar plot of the top players by WAR for the season entered in the settings.  The plot usually looks best with around 50 players, I would not try to go much larger than that but it can plot less players as well.














