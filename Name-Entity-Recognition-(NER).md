# Goal
Find out all names.
# Process
overview

![diagram of proposed NER method](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/proposed-NER-method-overview.png)

## 1. Use NER Tools to get names
Use as many NER tools as we can, to increase recall.  
+ Stanford CoreNLP: `PERSON` tag from NER output  
+ Jieba: `nr` tag from pos output  

## 2. Use regex to get names
we use regular expression to find the name of and relations with biographee's family at the same time.  
see [Use regex to extract kinship](https://github.com/richardyy1188/Information_Extraction_from_Biographies/wiki/Relation-Extraction#use-regex-to-extract-kinship)

## 3. filter the names
# Difficult Points & Possible Solutions
## The same name
## Valid surname but not name