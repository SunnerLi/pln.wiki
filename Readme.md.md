# Homework1
### N-gram Model
<br\>
<br\>
Abstract
----------------------------    
This assignment is much related to the N-gram model which we learned in the lecture 6. I show the front process with the vertibi algorithm.      
<br\>
<br\>
Result & Discussion    
----------------------------    
I suffered from the function of the start symbol and the stop symbol. In the unigram model (N = 1), the order of the context isn't considered. As the result, we don't need to add the two symbol to construct the model. On the other hand, the bigram model (N = 2) would consider this relationship. To be notice, the trigram model (N = 3) should add **two** start symbol since we just consider one word in the front. For example, the sentence is ```I love you .``` Since we should consider one word at each time, so we would see the relation toward 'I'. Then the corresponding window is ```[start_symbol, start_symbol, I]```     
<br\>
<br\>
Usage    
---------------------------    
```
* trainAll.py - train the whole three model at one time    
* test.py     - the evaluation code
* parser.py   - show the dependency for the specific sentence
```
<br\>
<br\>
Notice    
---------------------------    
If you're the student of the class, **DONT COPY THE CODE TO GET THE ACCEPTION TOWARD THE CLASS !!!** The purpose of this project is remain the code. Furthermore, it shows for the people who is interested but curious about the meaning of the question.     