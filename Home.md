Welcome to the Machine-learning-Tutorial wiki!

Machine Learning Tutorial: 

 **Unsupervised Learning: **
1) It learns from test data that has not been labeled, classified or categorized. 
2) Unsupervised learning identifies commonalities in the data and reacts based on the presence or absence of such commonalities in each new piece of data.

Example : For instance, suppose that an image having both dogs and cats which have not seen ever.
Thus the machine has no idea about the features of dogs and cat so we can’t categorize it in dogs and cats. But it can categorize them according to their similarities, patterns, and differences i.e., we can easily categorize the above picture into two parts. First first may contain all pics having dogs in it and second part may contain all pics having cats in it. Here you didn’t learn anything before, means no training data or examples.

Example : 
Let's, take the case of a baby and her family dog.She knows and identifies this dog. A few weeks later a family friend brings along a dog and tries to play with the baby.
Baby has not seen this dog earlier. But it recognizes many features (2 ears, eyes, walking on 4 legs) are like her pet dog. She identifies a new animal like a dog. This is unsupervised learning, where you are not taught but you learn from the data (in this case data about a dog.) Had this been supervised learning, the family friend would have told the baby that it's a dog.

***
Why Unsupervised Learning?
1) Unsupervised methods help you to find features which can be useful for categorization.
2) Unsupervised machine learning finds all kind of unknown patterns in data.
3) It is easier to get unlabeled data from a computer than labeled data, which needs manual intervention.

***
Unsupervised learning classified into two categories of algorithms:

Clustering: Clustering is an important concept when it comes to unsupervised learning. It mainly deals with finding a structure or pattern in a collection of uncategorized data. Clustering algorithms will process your data and find natural clusters(groups) if they exist in the data. You can also modify how many clusters your algorithms should identify. It allows you to adjust the granularity of these groups.

A clustering problem is where you want to discover the inherent groupings in the data, such as grouping customers by purchasing behavior.

Usage examples: market segmentation, social networks analysis, organize computing clusters, astronomical data analysis, image compression, etc.

# 
Association: An association rule learning problem is where you want to discover rules that describe large portions of your data, such as people that buy X also tend to buy Y.

We can use Association Rules in any dataset where features take only two values i.e., 0/1. Some examples are listed below:
Market Basket Analysis is a popular application of Association Rules.
People who visit webpage X are likely to visit webpage Y
People who have age-group [30,40] & income [>$100k] are likely to own home
The measures of effectiveness of the rule are as Follows:
   Support
   Confidence
   Lift
   Others: Affinity, Leverage