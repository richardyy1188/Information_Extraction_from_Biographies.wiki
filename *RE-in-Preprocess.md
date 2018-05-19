# Step-by-step demo
[Demo-Preprocess](https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/Demo-Preprocess.ipynb)

# Regular Expressions
There is problems described in next header
**1. Remove chapter and category** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-1.png|alt=octocat]]
  
**2. Find the spaces that don't want to clear out** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-2.png|alt=octocat]]
  
**3. Get footnote indices** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-3.png|alt=octocat]]
  
**4. Split into pages by page number**
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-4.png|alt=octocat]]
  
**5. find the first point footnote when there is a footnote continuous two pages and you want distinguish content part and footnote part of a page** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-5.png|alt=octocat]]

**6. Clear out footnote indices in content
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-6.png|alt=octocat]]
  
**7. Get and remove authors**  
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-7.png|alt=octocat]]
  
**8. Get and remove Alias, Birth, Death** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-8.png|alt=octocat]]

# Problems

## False Positive
**Aggressive segments paragraphs**  
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/error-1.png|alt=octocat]]
  
**Falsely Catch not footnote index number
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/error-4.png|alt=octocat]]

## False Negative
**Incorrect start point of footnote part in a page**
Haven't seen this case really, but we can imaginate it.
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/error-2.png|alt=octocat]]

## Others
**Broken English**
Haven't come up with a good idea to deal with it...
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/error-3.png|alt=octocat]]