# 1. Step-by-step demo
[Demo-Preprocess.ipynb](https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/Demo-Preprocess.ipynb)  
Download it and open it with jupyter notebook~

# 2. Regular Expressions
There is problems described in next header
**2-1. Remove chapter and category** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-1.png|alt=octocat]]
  
**2-2. Find the spaces that don't want to clear out** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-2.png|alt=octocat]]
  
**2-3. Get footnote indices** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-3.png|alt=octocat]]
  
**2-4. Split into pages by page number**
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-4.png|alt=octocat]]
  
**2-5. find the first point footnote when there is a footnote continuous two pages and you want distinguish content part and footnote part of a page** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-5.png|alt=octocat]]

**2-6. Clear out footnote indices in content**
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-6.png|alt=octocat]]
  
**2-7. Get and remove authors**  
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-7.png|alt=octocat]]
  
**2-8. Get and remove Alias, Birth, Death** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-preprocess-8.png|alt=octocat]]

# 3. Problems

## 3-1. False Positive
**3-1-1. Aggressive segments paragraphs**  
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/error1.png|alt=octocat]]
  
**3-1-2. Falsely Catch not footnote index number**  
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/error4.png|alt=octocat]]

## 3-2. False Negative
**3-2-1. Incorrect start point of footnote part in a page**  
Haven't seen this case really, but we can imaginate it.  
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/error2.png|alt=octocat]]

## 3-3. Others
**3-3-1. Broken English**  
Haven't come up with a good idea to deal with it...  
I try to use dictionary to check every possible concatenation of broken english, but it's not possible to figure out what is we want,  
e.g. I want `Association` but I may get `As` first because `As` is also in dictionary and become `As socia...`   
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/error3.png|alt=octocat]]