## 3)extract Skills, Hobbie, language:
* convert CV text into words(tokenization)
* create a list for Computer or other skills(manually)
###       computer_s## kills =
                          ['ABAP','ActionScript','Ada','ALGOL','Alice','APL','ASP','ASP.NET','Assembly Language',
                          'Awk','BBC Basic','C','C++','C','C#','COBOL','Cascading Style Sheets','D','Delphi',
                          'Dreamweaver','Erlang and Elixir','F#','FORTH','FORTRAN','Functional Programming',
                           'Go','Haskell','HTML','IDL','INTERCAL','Java','Javascript','Node','Bootstrap',
                           'jQuery','LabVIEW','Lisp','Logo','MetaQuotesLanguage','ML','Modula-3','MS Access',
                          'MySQL','NXT-G','Object-Oriented Programming','OOP','Objective-C','OCalm','Pascal',
                          'Perl','PHP','PL/I','PL/SQL','PostgreSQL','PostScript','PROLOG','Pure Data',
                          'Python','R','RapidWeaver','RavenDB','Rexx','Ruby on Rails','S-PLUS','SAS','SAP',
                          'Scala','Sed','SGML','Simula','Smalltalk','SMIL','SNOBOL','SQL','SQLite','SSI',
                          'Stata','Swift','Tcl/Tk','Tex','LaTex','Unified Modeling Language','Unix Shell','Verilog',
                          'VHDL','Visual Basic','Visual FoxPro','VRML','WAP/WML','XML','XSL','Git','Github','Ubuntu',
                          'Microsoft Word','Word','Microsoft Excel','Excel','Microsoft Powerpoint','Powerpoint',
                          'Microsoft Outlook','Outlook','Microsoft Publisher','Publisher','Microsoft Access',
                          'Access','Microsoft OneNote','OneNote','Microsoft Project','Photoshop','Numpy',
                          'Pandas','Matplotlib','Scikit-Learn','Scipy','PyTorch','TensorFlow','Keras','theano',
                          'NLTK','Spark','Elm','TypeScript','Scala','Go','Swift','Objective C','Rust',
                          'Unity','Angular','elixir','Android','iOS','RIM','Symbian','Lua','Dart','Flutter',
                          'React','ML','Machine Learning','Linear Regression','Logistic Regression','Decision Tree',
                          'SVM','Support Vector Machine','Naive Bayes','GP','Gaussian Processes','kNN','K-Means',
                          'Random Forest','Convolution Neural Network','Neural Networks','Ensemble','Deep Learning','Microsoft Office','Office',
                          'Keynote','Google Spreadsheets','Slack','Skype','MacOS','G Suite','QuickBooks',
                           'FreshBooks','Xero','Tableau','Tello','Matlab','Julia','OpenOffice']:
* if any skill present in CV and it matches with CV text then it extracts that skill.

## 4)extract email and phone number:
* use regex library
* (r'[\w\.-]+@[\w\.-]+') - for find email address from CVs
 > Where, [\w\.-]- find all character from  A to Z and all digits 0 to 9
          @-  search @
          [\w\.-]+  - search (.) 
* (r'[\+\(]?[1-9][0-9 .\-\(\)]{8,}[0-9]')
 > use to find + and two digits for country code

## 5) create functions:
* create Functions for each information and put all functions in one main function for better view.

## 
    def all_CV_information(cv):  # create another function....which contain all other functions
       name= extract_name(cv)
       Dob=place_date_birth(cv)
       language=extract_language(cv)
       skill= extract_computer_skill(cv)
       hobbie=extract_hobbies(cv)
       educ=extract_education(cv)
       exp=extract_experience(cv)
       mail=extract_email_addresses(cv)
       cell=extract_phone_numbers(cv)
       ad=extract_Address(cv)
    
    return  name,Dob,language, skill, hobbie, educ, exp, mail, cell,ad**

## main function
            final_list= all_CV_information('020.pdf') # Pdf file (CV)# input

##  create latex file
* write and save result into latex file 

 

 
    with open("final_doc.tex", "w") as f:  # create latex file and write
    f.write(result)    # result store in latex file**
   


