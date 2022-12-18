# Baseball Analysis Project with Park Factor


###  **Why?**
In this Project I tried Predicting Home Team wins using a cleaned 12,000 row dataset of regular season baseball games from 2007 to 2014. When I began BDA602 I was confused as to why our modeling projects where to predict if the home team wins a baseball game, a seemingly arbitrary statistic that should be a coin flip. I then thought about the only thing that separates equally skilled home teams, the home field. 
I analyzed all team statistics and used the Park Factor metric to adjust for contact that may have been, hits, outs, or Home runs. 

The data was cleaned to only include regular season games `(game.type ="R")` and removed null values that would negatively impact the 100 day rolling averages I gathered. An interesting observation in the data I found was that in 2008 a few regular season games were played in the Tokyo dome in the Japan. I initially thought this was a mistake until I did a little more [research](https://www.baseball-reference.com/boxes/OAK/OAK200803250.shtml). Once I had all the data I needed I made sure to organize by date so that when separating with a train test split, the newest data would be tested on historical data. 

###  **Features Used**
26 total features were used in this project, with 10 of them adjusted park factor features. Here is an example of features with column types 

<img width="544" alt="Screen Shot 2022-12-17 at 11 42 26 PM" src="https://user-images.githubusercontent.com/89876397/208287076-69653ab7-20b9-47fa-84d2-ab8c809dc099.png"> 

And here is the Park Features table that **may** or may not have taken me days to make. 

<img width="627" alt="Screen Shot 2022-12-18 at 12 36 53 AM" src="https://user-images.githubusercontent.com/89876397/208288916-d2a6878b-fa07-426f-9040-5b938c7d0e31.png">

Park Rank is the four features divided by 4 and multiplied by 100 to see which stadium had the biggest hitter friendly park features over all. It is no surprise that at the top is Colorado due to the high elevation. It should be noted that this may not be the same as [modern](https://www.espn.com/mlb/stats/parkfactor) park feature maps because of how stadiums will change their [dimensions](https://www.mlb.com/news/how-2022-camden-yards-changes-will-affect-hitters#:~:text=New%20dimensions%20likely%20to%20have%20prevented%20200%20home%20runs%20over%20past%20four%20years&text=In%20January%2C%20the%20Orioles%20announced,it%20nearly%20six%20feet%20taller) over time



###  **Features Analysis**
[Pearson's Correlation](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient) was used because all of features are continuous. 


<img width="460" alt="Screen Shot 2022-12-17 at 11 45 25 PM" src="https://user-images.githubusercontent.com/89876397/208287230-bb826695-1950-4227-9c3f-33e1d7153bc0.png">


The most correlated variables of BACON and Batting average make sense because Batting average makes up a part of BACON (Batting average on contact). 

Box plots were also used to compare features by the response. 
<img width="900" alt="Screen Shot 2022-12-17 at 11 51 11 PM" src="https://user-images.githubusercontent.com/89876397/208287312-6d189cf3-21f4-4d6b-8ab9-f031b6c33b0f.png">

These features make up a correlation matrix where it is clear to see the correlation between BACON and batting average.


<img width="900" alt="Screen Shot 2022-12-17 at 11 52 40 PM" src="https://user-images.githubusercontent.com/89876397/208287354-6c09685a-699e-4e1c-8e6b-6cb7285ec3be.png">


Brute force method was also used to find the difference in means of the response.

<img width="1432" alt="Screen Shot 2022-12-17 at 11 59 50 PM" src="https://user-images.githubusercontent.com/89876397/208287628-f6fca4cd-1eec-4a46-80f3-72f046559178.png">

As well as logistic regression which indicates the most important features when regressed on the the response (wins). Lower P values indicate a stronger relationship, with OPS at the top of the table. The feature with the strongest relationship looks to be [OPS](https://www.mlb.com/glossary/standard-stats/on-base-plus-slugging), which could be because it accounts for a tremendous amount of information (OBP + SLUG). The least important feature looks to be strikeout per at bat, could be because strikeouts do not amount to wins the same way hits and home runs could.



<img width="632" alt="Screen Shot 2022-12-18 at 12 00 34 AM" src="https://user-images.githubusercontent.com/89876397/208287646-6b3f44be-0856-448d-9358-a4a5d5ef1f0c.png">


###  **Results**

Running 4 Models on two datasets (one with adjusted park factors)

Led to results that improved upon a coin flip. But only barely. Four models were chosen due to their ability to use a categorical binomial predictor and quickness to run.

The four models used where
 * [Random Forest](https://en.wikipedia.org/wiki/Random_forest)
 * [Support Vector Machine](https://en.wikipedia.org/wiki/Support_vector_machine)
 * [Naive Bayes](https://en.wikipedia.org/wiki/Naive_Bayes_classifier)
 * [Logistic Regression](https://en.wikipedia.org/wiki/Logistic_regression)

The results display slightly better results when accounting for park factors. 

<img width="363" alt="Screen Shot 2022-12-18 at 12 01 24 AM" src="https://user-images.githubusercontent.com/89876397/208287843-52f7b85d-b503-45ba-b0ae-a8e401dc4403.png">

<img width="424" alt="Screen Shot 2022-12-18 at 12 01 29 AM" src="https://user-images.githubusercontent.com/89876397/208287846-5b63c7f5-89ed-4a98-a074-c34d7e1c0b8d.png">

* Logistic regression, one of the more simple models, was the most predictive on the test dataset. 
* It is interesting to note that the random forest had the same results when adjusting for park factor. 


Higher [recall](https://en.wikipedia.org/wiki/Precision_and_recall#:~:text=Higher%20precision%20means%20that%20an,irrelevant%20ones%20are%20also%20returned) scores almost across the board indicate that more relevant wins were accurately predicted. I wouldn't use these models to bet on home wins, but if I had to I would use one of these over a coin flip.



