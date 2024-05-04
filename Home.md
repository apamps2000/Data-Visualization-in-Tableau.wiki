Welcome to the Data-Visualization-in-Tableau wiki!

Visual Analytics
Tableau is a data visualization software application that allows for quick exploration and analysis of Twitter data once it is cleansed and uploaded on the platform. Tableau Professional (version 2018.2) was used for the analysis of the data. Any other version of Tableau works with Twitter data except for Tableau Public. A graph of the numbers of unique tweets versus the time frame (figure 2) revealed that the highest number of tweets (6, 247 tweets) was recorded on the 25th of March 2018 at approximately 1PM local time. This spike in tweets came a day after the orgainised “March for Our Lives” rally in Washington DC, in the United States by student activists from Parkland High School, Florida.

 
Figure 2: Trends in the numbers of unique tweets over 100 days 

To determine the numbers of unique (original) tweets, retweets (@RT) and mentions (@mentions), the variable “Text” in Dimensions is converted into Tweet Type by first turning it into a “Calculated Field”, followed by some lines of code instructing it on how to distinguish tweet types, and then dragging it onto color. Below are the said lines of code:

IF CONTAINS([Text], "RT @") THEN "retweet"
ELSEIF CONTAINS([Text], "@") THEN "@mention"
ELSE "original tweet" END
Figure 3 below distinguished between original tweets, retweets and mentions.

 
Figure 3: Original tweets, retweets (@RT) and mentions (@mentions)

A cross tabulation of tweet id and the texts in the tweets yielded a graph of the most prominent tweets in our twitter data. As observed from figure 4 the most prominent tweets consist mainly of retweets (‘’RT@user”). 
 
Figure 4: The number of tweets over time for the #NeverAgain campaign

Retweets could be messy, especially when users introduce small variations in the text manually. Tableau will interpret these variations as different tweets due to the inability to cognitively distinguish such variations in the text. One way to tackle this problem in Tableau is to group the tweets together by sorting in alphabetic order such that tweets (or retweets) from same users follow each other on the graph. 

User Activity and User Visibility
Figure 5 below is a depiction of the activity pattern in our dataset. Original tweets were depicted in the colour orange, red for retweets (RT@user) and blue for @mentions. It is obvious from the graph that there were user accounts that were focused entirely on retweets, other accounts are more focused on original tweets, while many others combine retweets with original tweets and @mentions in varying combinations. For instance, the user with the username NayaramAseye in figure 5 has a combination of 271 retweets, 40 original tweets and three mentions. There are also bots (programs that generate automated tweets), news organization such as Miami papers (178 retweets) in the graph below, social advocacy such as usgunviolence6 (48 original tweets, and 80 @mention). 



 
Figure 5: User Activity 


Manipulating the “Text” under Dimensions in Tableau as a “Calculated Field“ and using the REGEXP_EXTRACT function allows for the determination of user visibility as indicated in figure 6 below. Detailed information about the most retweeted and @mentioned users in our #NeverAgain dataset were revealed. In our dataset, Emma Gonzalez (@emma4change) was found to be the most visible amongst the student activist from Stoneman Douglas High School. Emma had 3,067 retweets (in red) and 323 @mentions as indicated in blue in graph below in figure 5. Other student activists such as Cameron Kasky had 1,448 retweets and 183 @mention, David Hogg had 171 retweets and 801 @mention, Ryan Deitsch had 1, 141 retweets and 41 @mention. The Cable News Network (@CNN) had 1,507 retweets and 144 @mention, while United States President (@realdonaldtrump) had 161 retweets and 793 @mention of his original tweets on the Stoneman Douglas High School shooting within the first 100 days after the incidence occurred. These were all indicators of how wide the #NeverAgain campaign travelled across the twitter universe.
When the graph of User Activity is compared to that of User Visibility, we realize that the number of retweets is not related to the frequency of tweets by specific accounts, the number of retweets is rather correlated with the contents and messages in the tweets.


 
Figure 6: User Visibility

User Followers
Computing the “User follower” metric in Tableau is not straightforward. The cross-tabulation of “From User” and “User Followers Count” yielded the present status of the number of follows with respect to each User account in our dataset. To achieve our aim, we drag the ID Str (Count (Distinct)) into “Labels” in Marks in Tableau worksheet. This manipulation yielded a list of prominent Twitter users as a measure of the number of followers they have, which also revealed the actual number of tweets they have contributed to our dataset. Figure 7 showed that CNN has the highest number of followers in our dataset with 40, 225, 393 followers. The duo of Teen Vogue and Marie Claire magazine also registered notable presence with 3, 535, 576 and 2, 338, 190 followers respectively. Surprisingly Jake Tapper (host of State of the Union on CNN) with just a tweet also had a sizeable number of followers (1, 706, 632) with respect to the #NeverAgain campaign. Emma Gonzalez (@Emma4Change) had the highest number of followers amongst the student activists with 1, 624, 761 followers to her credit within the first 100 days of the #NeverAgain campaign on Twitter. The other closest student activist was David Hogg (@davidhogg111) with 804, 190 followers as of May 2018.
 
Figure 7: Most followed users


An estimate of the number of followers that each tweet could have potentially reached during the first 100 days of the #NeverAgain campaign was computed by using a cross-tabulation of “Text groups” in rows versus “User Follower Counts” in column. This is rather simplistic, as it assumes that all the followers received and read the tweets. This analysis is hardly the case in real life, thus the analysis was further refined by introducing a probability factor of 0.1 using the “Edit in Shelf” option. This assumed that only 10% of the followers will receive and read the tweets. This is about the least significant number statistically. The result put the number of tweet reach at a conservative estimate of 89, 276, 185 followers (figure 8 below).

 
Figure 8: Tweet Reach in numbers of followers




Hashtags
Manipulating the Text field in our data using the REGEXP_EXTRACT function from “Calculated field” in Tableau yielded the “Hashtag” field, from where the trending hashtags in the dataset were discovered. With the program below, we can determine the Hashtags in our Text data:

IF(LOWER(REGEXP_EXTRACT_NTH([text],'\#([a-zA-Z0-9_]+)',1)) = 'neveragain') THEN
LOWER(REGEXP_EXTRACT_NTH([text],'\#([a-zA-Z0-9_]+)',2)) ELSE
LOWER(REGEXP_EXTRACT_NTH([text],'\#([a-zA-Z0-9_]+)',1)) END


 
Figure 9: Number of Secondary hashtags in the dataset

Manipulating our dataset further by placing the Hashtag field in the Filter and replacing it with Id_Str in rows and Time in column yielded a graph of how the 20 most popular hashtags used trended over the 100 days period under investigation. It is noteworthy that the dataset was scrapped of twitter weekly starting from February 20 till the end of May. The hashtag #marchforourlives was found to have peaked on the 25th of March 2018 after a steady increase in twitter activity during the weeks before the rally in Washington D.C. The rally was held on the 24th of March 2018. figure 10 is an uncluttered display of how the secondary hashtags trended during the first 100 days of the #NeverAgain campaign.




 
Figure 10: Trending secondary hashtags per day


User Visibility per Day
When the graph of user visibility is duplicated and manipulated in Tableau it yielded a graph of user visibility per day. This is a useful indicator of how and when tweets from certain prominent individuals have gone viral through retweets over the 100 days period being investigated. For instance, on April 28, 2018, the student activist Cameron Kasky was found to have 830 retweets, the highest during the period.







 
Figure 11: User visibility per day

We can also glance through the interrelationships between users and followers viz-a-viz their original tweets, retweets and @mention. Table 1 below depicts this interrelationship. The #NeverAgain data was prepared and exported into notepad on Windows 10 operating system using the (.tsv) file extension for further analysis.

Table 1: Network edges
 



Social Network Analysis 
We use Gephi for analyzing the inter-relationships formed during the first 100 days of the #NeverAgain campaign on Twitter. Gephi is a data visualization application that is suitable for analyzing social networks. We use Gephi 0.9.2 for Windows in our analysis. We can observe the network edges in our dataset in Gephi as shown in Table 2 below:


Table 2: Network Edges in Gephi
 

Similarly, table 3 revealed in detail the characteristics of the nodes in our network. The account @funder is ranked highest (weighted degree = 8931.0), followed by @Emma4Change (the twitter account of student activist Emma Gonzalez) with a weighted degree of 3326.0.

Network visualization is a profoundly subjective matter in Gephi. There are many ways to visualize a network using any of the available algorithms, it all boils down to choose and preference. Force Atlas 2 is a user-friendly algorithm popular amongst social media analysts, was used for the analysis of our network. It has quality graphical representation that reveals in the detail the strength of the relationships between users (nodes) in a given social network. 






Table 3: Network Nodes in Gephi
 

To speed up the processing of our network data we filter out all the nodes that do not have at least a weighted degree of two. That is, all accounts that have been observed not to interact with one another twice through incoming and/or outgoing @mentions or retweets. We now have 26, 577 nodes with 27.62% visible, and 75, 685 edges with 53.36% visible. Checking the LinLog box and setting the Tolerance level to 1000 under the Force Atlas 2 algorithm yielded a depiction of the network for the #NeverAgain campaign on Twitter. by reducing the value of the scaling from 2.0 to 0.005.

 Figure 12:  Network of the #NeverAgain campaign in colour and with no overlaps
Clusters are identified communities or sub-networks within the main network. Gephi has built in algorithms to identify and analyze the modularity of a network; that is the tendency of a network to separate into clusters. By setting the parameters to “No Overlap” still using the Atlas 2 algorithm and setting up the colour scheme we have our #NeverAgain network as depicted in figure 11 below. It is noteworthy that edges are all curved in the graph below. Curved edges are typically read in a clockwise direction in network analysis. Edges were indicated by the purple lines in the graph below, edges connect user in a community, sub-network or network. The edge colour was set to black with an opacity of 50% to allow better readability (figure 12).


 
Figure 13: Network edges (in black) for the #NeverAgain campaign


Conclusion 
It is clear from the results obtained from the visual and network analyses that the #NeverAgain campaign on Twitter did influence the civil society such that laws were enacted prohibiting the use of bump-stocks and the legal age for the acquisition of firearm was increased from 18 to 21 in the State of Florida. Also, politicians were forced to take a stand on the gun control issue, and propose ways to make schools safe for students. All of these might not have come to light were it not for the social media campaigns embarked upon by students of the Stoneman Douglas High School, in Parkland Florida. 
While it’s is difficult to prove scientifically of the direct correlation between causes and effects. It should be borne in mind that social media advocacy through what is now commonly refer to as data activism does influence the civil society and the formulation of policies that affect citizens data collection and other social-political issues.


References 
Atefeh, F. and Khreich, W. (2013). A Survey of Techniques for Event Detection in Twitter. Computational Intelligence, Volume 0, Number 0. Wiley Periodicals, Inc.
Association of Internet Research (2012). Ethical Decision Making and Internet Research. Available at: http://aoir.org/reports/ethics2.pdf
Bruns, A., Burgess, J., and Highfield, T. (2014). A ‘Big Data’ Approach to Mapping the Australian Twittersphere. In Arthur, Paul Longley & Bode, Katherine (Eds.) Advancing Digital Humanities: Research, Methods, Theories. Palgrave Macmillan, Houndmills, pp. 113-129.
Bryer, T. A., & Zavattaro, S. M. (2011). Social Media and Public Administration: Theoretical Dimensions and Introduction to the Symposium. Administrative Theory & Praxis, 33, 325-340. http://dx.doi.org/10.2753/ATP1084-1806330301
Digital Humanities Initiative – Collecting social media data for research. Rutgers University. Available at: http://dh.rutgers.edu/collecting-social-media-data-for-research/
Ediger, D., Jiang, K., Reidy, J., Bader, D., Corley, C., Farber, R., Reynolds, W.N. (2010). 39th International Conference on Parallel Processing 
Hawksey, M. TAGS. Available at: https://mashe.hawksey.info/category/tags/ 
Jenders, M., Kasneci, G., and Naumann, F. (). Analyzing and predicting viral tweets. International World Wide Web Conference Committee (IW3C2). WWW 2013 Companion, May 13–17, 2013, Rio de Janeiro, Brazil. ACM 978-1-4503-2038-2/13/05. DOI: 10.1145/2487788.2488017. Available at: https://www.researchgate.net/publication/262166912 

Kietzmann, J. H., Hermkens, K., McCarthy, I. P., & Silvestre, B. S. (2011). Social media? Get serious! Understanding the functional building blocks of social media. Business Horizons , 54 (3), 241–251.
Milan, S. and Guteirrez (2015). Citizens’ media meets big data: the emergence of data activism. ENERO – June 2015.
Milan, S. and Van der Velden, L. (2016). The Alternative Epistemologies of Data Activism. Digital Culture and Society, Vol. 2, Issue 2.
Pew Research Center (2016). Social Media Update 2016: Usage and demographics of social media platforms. Available at:  http://www.pewinternet.org/2016/11/11/social-media-update-2016/ 
Pigott, F. (2018). Do more with twitter data. Available at: https://twitterdev.github.io/do_more_with_twitter_data/finding_the_right_data.html
Renzi, A., and Langlois, G. (2015): “Data Activism.” In: Greg Elmer/ Ganaele Langlois/Joanna Redden (eds.), Compromised Data: From Social Media to Big Data, London: Bloomsbury, pp. 202–25.
TAGs 1.6 by Martin Hawksey. Available at: https://tags.hawksey.info/get-tags/
Vinodhini, G. and Chandrasekaram, R.M. (2012). Sentiment analysis and opinion mining: a survey. International Journal of Advanced Research in Computer Science and Software Engineering (IJARCSSE). Volume 2, Issue 6, June 2012. ISSN: 2277 128X. available at: www.ijarcsse.com
Wikipedia (2018). Stoneman Douglas High School shooting: Available at: https://en.wikipedia.org/wiki/Stoneman_Douglas_High_School_shooting
Wikipedia (2018). #NeverAgain MSD: Available at: https://en.wikipedia.org/wiki/Never_Again_MSD
Wisdom, V. and Gupta, R. (2016). An introduction to Twitter Data Analysis in Python. Available at: https://www.researchgate.net/publication/308371781



