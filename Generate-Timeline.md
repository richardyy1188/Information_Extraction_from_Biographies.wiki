# Goal
Generate biographee's timeline to know the spread of his/her activities on time.

# Process
## Complete Timeline
Catch every A.D year in the article, and simply fetch the sentences after A.D year until period or next A.D year. And notice if there is "至" between two A.D. year, you should these two A.D. year as a whole.  
For example:
![timeline_complete_fetch_example](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/timeline_complete_fetch.png)

## Simple Timeline
A complete meaningful sentence structure usually is `S V O`, and as mentioned in [[Relatin Extraction]], often omit biographee's name in _Extended Taipei Gazetteers_ , so also maybe `V O` or `S V`.  
So base on result of complete timeline, we fetch only words needed in sentence structure mentioned above according dependency grammar, to simplify the timeline.  
For example:  
![timeline_complete_and_simple](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/timeline_complete_and_simple.png)

# Problem
+ the event is environment event, may not have direct relation with biographee.
+ the event is about other people in biography but not biographee.
![timeline_complete_and_simple](https://github.com/richardyy1188/Information_Extraction_from_Biographies/blob/master/Explanation-Material/timeline_complete_and_simple.png)