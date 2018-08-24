

# 1. Regular Expressions
There is problems described in next header
**1-1. Remove chapter and category** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/preprocess_regex_1.png|alt=octocat]]
  
**1-2. Find the spaces that don't want to clear out** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/preprocess_regex_2.png|alt=octocat]]
  
**1-3. Get footnote indices** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/preprocess_regex_3.png|alt=octocat]]
  
**1-4. Split into pages by page number**
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/preprocess_regex_4.png|alt=octocat]]
  
**1-5. find the first point footnote when there is a footnote continuous two pages and you want distinguish content part and footnote part of a page** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/preprocess_regex_5.png|alt=octocat]]

**1-6. Clear out footnote indices in content**
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/preprocess_regex_6.png|alt=octocat]]
  
**1-7. Get and remove authors**  
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/preprocess_regex_7.png|alt=octocat]]
  
**1-8. Get and remove Alias, Birth, Death** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/preprocess_regex_8.png|alt=octocat]]

# 2. Problems

## 2-1. False Positive
**2-1-1. Aggressive segments paragraphs**  
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/preprocess_regex_problem_1.png|alt=octocat]]
  
**2-1-2. Falsely Catch not footnote index number**  
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/preprocess_regex_problem_4.png|alt=octocat]]

## 2-2. False Negative
**2-2-1. Incorrect start point of footnote part in a page**  
Haven't seen this case really, but we can imaginate it.  
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/preprocess_regex_problem_2.png|alt=octocat]]

## 2-3. Others
**2-3-1. Broken English**  
Haven't come up with a good idea to deal with it...  
I try to use dictionary to check every possible concatenation of broken english, but it's not possible to figure out what is we want,  
e.g. I want `Association` but I may get `As` first because `As` is also in dictionary and become `As socia...`   
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/preprocess_regex_problem_3.png|alt=octocat]]