# Goal
To rank the depth of the cooccurrence relations.

# Process
## 1. Tag the position of names
We set the positions of sentences according to different delimiters (`，`  `。`  `。/n/n`) with their gap distances setted (`，`: a, `。`: b, `。/n/n`: c). Then tag the position of every name according to the position of sentence it locates. Take `a=1, b=2, c=3` for example

![position_tagging_example](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/coccourrence_position_tagging.png)

## 2. Count distances between every two names
![distances_example](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/cooccurrence_distance.png)

## 3. Calculate Score
Calculate the scores using this formula.
![formula](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/cooccurrence_formula.png)
+ We plus 1 to every distance because distance maybe 0
+ We use reciprocal to let shorter distance get higher score
+ When cooccurrence relation repeats (cooccurrences with the same two people), we depreciate the score of repeated cooccurrence and depreciate more when repeats more. So the score of cooccurrence of two people will increase due to repeated cooccurrence, but won't increase too more.
+ In repeated cooccurrence, the one with less score get more depreciation, because cooccurrence with less distance should be the main part of the relation of the two people.  
  
Take `α = 0.6, k = 4` for example, the result will be

！[coo_result](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/cooccurrence_result.png)

# Use of weighted cooccurrence rank
## 1. Know really important cooccurrences
If we have 28 different people in a biography, then we have 28 * 27 / 2 = 378 cooccurrences, but not every cooccurrence need our attention. By the rank, we can select only important cooccurrences.  
Take biography of "張詩經" for example, there are up to 210 cooccurrences, but if we look at cooccurrences that score > 1, we only need to take care of 27 cooccurrences.
![use1](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/cooccurrence_selection_use.png)

## 2. find not found relations
We can take cooccurences with higher scores as clues and maybe can find relations not found at relation extraction stage.  
Extend the previous example, if we take the first three rank, we can find that "李四" may have some kind of relation with "林五", "李四" may have some kind of relation with "張三", "林五" may have some kind of relation with "張三".

![use2](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/cooccurrence_find_relation_use.png) 

# Problem
## 1. Setting of the parameters
We still can't tell how should we set the parameters(a, b, c, k, α) to get the best or better result for someone's use.

## 2. Correctness of assumption
We assume that the depth or importance of cooccurrence is "only" based on distance in the article, but we may need to take more factors into account.