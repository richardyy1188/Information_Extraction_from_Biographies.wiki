**Use [Online regex tester](https://regex101.com/) to test these regular expressions !!**  
(remember to set unicode flag before you use it to test)
# [ConvertAndExtract](https://github.com/frankie8518/Summarize_People/blob/master/ConvertAndExtract.py)
**1. Extract Indexes: to know categories, names and their start page** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-extract-1.png|alt=octocat]]
  
**2. Identify categories: from names and categories** 
[[https://github.com/frankie8518/Summarize_People/blob/master/Explanation-Material/re-extract-2.png|alt=octocat]]

# [Preprocess](https://github.com/frankie8518/Summarize_People/blob/master/Preprocess.py)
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