# Goal
Besides the mainstream method, use methods specialized for biography as auxiliary to extract relations.

# Auxiliary methods
## Use dependency grammar to extract relations
We found that in _Extended Taipei Gazetteers_ (maybe also other biography), often omit biographee's name in the text. So the base SVO structure in Chinese could become S V (O is biographee and omitted) or (S is biographee and omitted) V O, take biography of "王世慶" for example.

![ripgrep example](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/relation_sentence_structure.png)
  
Thus we can parse for dependency grammar and find these sentence structure, then we can get relation with biographee.

## Use regular expression to extract kinship
We found that in _Extended Taipei Gazetteers_ , it almost reference biographee's relatives in somehow the same pattern. Take children of biographee for example, one of reference form is `育有(number)子(number)女,(enumerate its children)`. We can every reference to biographee's children using [ripgrep](https://github.com/BurntSushi/ripgrep), like below.

![ripgrep example](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/relation_ripgrep_continuous_children.png)
(`rg` is the command of ripgrep, the first argument is regex we want to match, the second argument is the files we want to search)  
  
From the result of ripgrep, we can collect different reference form, and paste them to regex101, just like what we did in [[Preprocess]], and then observe them and develop regular expressions and scripts for them.
![regex101 example](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/relation_regex101_continuous_children.png)

# Difficult Points

## For the method based on sentence structure
+ heavily dependent on the special way of writing of biography  
  may be can't extend the implementation to other biography book
+ performance is decided by the effectiveness of dependency parsing tool

## For the method using regular expression
+ heavily dependent on the special way of writing of biography  
  may be can't extend the implementation to other biography book
+ need time and effort to develop regular expressions