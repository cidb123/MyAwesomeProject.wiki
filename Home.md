# Baseball Analysis Project with Park Factor


###  **Why?**
In this Project I tried Predicting Home Team wins using a cleaned 12,000 row dataset of regular season baseball games from 2007 to 2014. When I began BDA602 I was confused as to why our modeling projects where to predict if the home team wins a baseball game, a seemingly arbitrary statistic that should be a coin flip. I then thought about the only thing that separates equally skilled home teams, the home field. 
I analyzed all team statistics and used the Park Factor metric to adjust for contact that may have been, hits, outs, or Home runs. 

The data was cleaned to only include regular season games `(game.type ="R")` and removed null values that would negatively impact the 100 day rolling averages I gathered. An interesting observation in the data I found was that in 2008 a few regular season games were played in the Tokyo dome in the Japan. I initially thought this was a mistake until I did a little more [research](https://www.baseball-reference.com/boxes/OAK/OAK200803250.shtml). Once I had all the data I needed I made sure to organize by date so that when separating with a train test split, the newest data would be tested on historical data. 

###  **Features Used**
