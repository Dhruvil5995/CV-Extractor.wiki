
***
### CV-Extractor ###

***

> Extract useful information from CVs, resume
> HR or company receives multiple CVs in a day, it is a time-consuming and very slow process to  review each CV one by one
> CV-extractor helps to review multiple CVs at one time.
> it is a time-saving and very fast process.

**Extract information from CVs according to company requirements.**
e.g.* Name, Address, Education, experience, etc.

## 1)extract Name:
> use Spacy library
> load ('en_core_web_lg') model -- large model for English.
> convert CV(PDF) into a text string.
> Apply English model on CV(PDF) text.
> create a custom rule to extract the name
> First name and Last name are always Proper Nouns
> create a pattern for PROPN in POS
> add pattern which searches PROPN in POS
> put all PROPN words in the list and take the first PROPN, Name of person in CV always written at starting 

## 2)extract education, experience, addresses:
  ### Extract the Whole section of education, experience, addresses from CV
  ### by doing extract whole section you get: 
                                           1) university name (So no need to extract separately )
                                           2) Field of Study
                                           3)  

> use nltk    
> create a list and write education and similar words of education.
* e.g.- edu=['Bildung','Ausbildung','AUSBILDUNG','BILDUNG','EDUCATION','Education','Hochschul','HOCHSCHUL','Studium','STUDIUM',qualification]
            ## for English and German language ## 

> convert CV text into words(tokenization)
  words= nltk.word_tokenize(CV_text)
### find Education or similar word from CV words and take starting index of that word.
                                                                                      for variable in words:
                                                                                          if variable in edu:
                                                                                             start=words.index(variable)
                                                                                             st=start+1 

    
> take randomly 30 to 25 words from the start index. 
*   end= st+25
    for item in words[st:end]:
      education_list.append(item)* 






