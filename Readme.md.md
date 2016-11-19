# Homework3    
### Word Sense Disambiguity
<br/>
Abstract
-----------------------
In this assignment, we need to use machine learning technique to do the word sense disambiguity task. At the part A, we collect the words in the windows and regard them as the training data. Next, we format each window's words as the feature of each lexicon. Finally, we use linear SVM and K-nearest neighborhood algorithm to train the classifier. In part B, we try to improve the performance of the WSD system. In this implementation, I just remove the words which are neither alphabetic nor numeric.       
<br/>
<br/>
Modify
-----------------------
You can revise the contain of the variable ```testStr``` in the main.py. However, you should remember the sentence can only composite by the existing word in training data. Otherwise, keyError would occure.    