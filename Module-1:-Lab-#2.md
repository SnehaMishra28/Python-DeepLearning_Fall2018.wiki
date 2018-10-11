Team: 14  
Professor: Yugyung Lee  

Name: Sneha Mishra  
Class ID: 19  
Email: smccr@mail.umkc.edu   
[MyGitHub](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/wiki/Module1---ICP%231) 

Technical Partner:  
Name: Raju Nekadi  
Class ID: 20  
Email: rn8mh@mail.umkc.edu   
[GitHub](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/tree/master/Lab2)  


YouTube Link explaining the Lab work can be found [here](https://youtu.be/XgF4QGfUoQ0)  
The report for the Lab work is  [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/mod1Lab2.pdf)  
The source code for this lab work can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/tree/master/Mod1_Lab2/Source/mod1_lab2)  
The available datasets formats can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/tree/master/Mod1_Lab2/Source/mod1_lab2)


# Objective  
This Lab work is divided into 4 sub-parts, to get familiar with python and Machine learning. Few of the topics covered in this lab work are listed below:    
1. Introduction to Machine Learning, terminology in Machine Learning, Regression, Clustering.   
1. Classification, Evaluating model.  
1. Natural Language Processing, Python NLTK package, Stemming, POS, Lemmatization, N-grams, Name Entity Recognition.  


# Features   
The four problem statements can be found below. All the Datasets used for this Lab assignment can be found as follows:   
* Cricket Dataset can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Source/mod1_lab2/cricket.txt)
* Wine Dataset can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Source/mod1_lab2/winedata.csv)
* Breast Cancer Dataset can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Source/mod1_lab2/bcdata.csv)


## Part 1:  
### Problem Statement:   
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/q1.png)

### Objective:  
This Program uses the Wine Data from UCI Machine Learning Repository. It has 13 attributes and 1 Class. The purpose of this program is to take Naive Bayes Classification and create Prediction Model and evaluate same and to plot the Count of Categories on map using seaborn and matplotlib.    

#### Dataset used is Wine Dataset      

The Code for the Naive Bayes problem can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Source/mod1_lab2/NaiveBayes-WineData.py)   

The Code for the Seaborn problem can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Source/mod1_lab2/seaborn-winedata.py)

### Code Snippet:   
Code snippet is attached below:
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/c1.1.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/c1.2.1.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/c1.2.2.png)

### Output/ Workflow:   
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o1.1.1.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o1.1.2.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o1.2.1.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o1.2.2.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o1.2.3.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o1.2.4.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o1.2.5.png)


### Parameter:   
We generated dependent and independent variable from dataset and also train and test datasets with test size of 20%.   

### Conclusion:  
Accuracy of Naive Bayes GaussianNB on train set is less than test set. Thus, the test data prediction is 97.2%.

## Part 2:  
### Problem Statement:   
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/q2.png)

### Objective:  
This Program uses the Wine Data from UCI Machine Learning Repository. The is having 13 attribute and 1 Class. The purpose of this program is to apply SVC with kernel “poly” degree =4 and with “rbf” kernel to see how the result change.  


#### Dataset used is Wine Dataset        

The Code for the problem can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Source/mod1_lab2/SupportVectorMachine-WineData.py)  

### Code Snippet:   
Code snippet is attached below:
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/c2.1.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/c2.2.png)

### Output/ Workflow:   
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o2.1.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o2.2.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o2.3.png)

### Parameter:   
None


### Conclusion:  
Accuracy of SVM Poly kernel & SVM RBF kernel with C=1 and gamma=0.1 is same for Train data, whereas for test data Poly kernel has better accuracy than rbf kernel.  


## Part 3:   
### Problem Statement:   
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/q3.png)

### Objective:  
The aim of this problem is to take input data file and use NLTK library to apply Lemmatization , bigram on text, find top 5 bigrams and find sentence which used to create top most repeated bigrams.   

### Solution/ Approach:   
To apply NLTK library function we used the sample text inputted from user at run time.The we uses various libraries like nltk.stem,Collection,inflect,string, and re to create word token, sentence token,Lemmatization, and bigrams and derive meaningful information from it.   

#### Dataset used is entered by User, in our case we gave 2 input texts - cricket.txt and bcdata.csv        

The Code for the problem can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Source/mod1_lab2/NLP-file.py)  

### Code Snippet:   
Code snippet is attached below:
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/c3.1.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/c3.2.png)

### Output/ Workflow:   
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o3.1.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o3.2.png)

### Parameter:   
None  

### Evaluation:   
The NLTK library produced the below results and generates Lemmatization,bigram.  
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o3.1.png)

### Conclusion:  
Looking at above results we can conclude that NLTK are very efficient in performing NLP functions and works very well with any kind of data.    
 

## Part 4:  
### Problem Statement:   
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/q4.png)

### Objective:  
The aim of this problem is to use KNN algorithm and perform evaluation using the  different value of K parameter.  

### Solution/ Approach:   
KNN (K nearest neighbor) is one of the simplest Supervised algorithm, mainly used for Classification. It classifies data points based on how its neighbors are classified. Its stores all cases/ data point and classify cases/data point based on similarity measures.     
To apply KNN algorithm we used the breast cancer dataset and generate the accuracy for train,test datasets and prediction.We used various sklearn libraries like pandas,matplot, model_selection,metrics,neighbor.    

Characteristics of a KNN Model are:   
* Fast to create model because it simply stores data
* Slow to predict because many distance calculations
* Can require lots of memory if data set is large

#### Dataset used is Breast cancer dataset      


The Code for the problem can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Source/mod1_lab2/KNN.py)    

### Code Snippet:   
Code snippet is attached below:    
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/c4.1.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/c4.2.png)


### Output/ Workflow:   
We import various sklearn libraries and imported the breast cancer data.   
We generated dependent and independent variable from dataset and also train and test datasets with test size of 20%.   
Next we fitted this data into KNN algorithm with value of K =10 and made prediction on test data.   
In order evaluate the KNN for different value of K we have used the cross_val_score to generate scores for the K=1 to 50. Then we calculated the misclassification error to  find the optimum value of K neighbors.   


### Evaluation:   
For evaluating the KNN for K = 1 to 50 we have used scores and misclassification error and generated the plot using seaborn and matplot.

As we can see that from below graph as value of K increases the accuracy of model decrease. The best value of k for breast cancer dataset is 7.

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o4.1.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod1_Lab2/Document/o4.2.png)

### Parameter:   
K from 1 to 50   

### Evaluation:   
For evaluating the KNN for K = 1 to 50 we have used scores and misclassification error and generated the plot using seaborn and matplot.    
As we can see that from below graph as value of K increases the accuracy of model decrease. The best value of k for breast cancer dataset is 7.   


### Conclusion:  
The Choice of K is very critical K =1 means noise will have higher influence on result . Large value of K makes computation expensive and higher misclassification error.   

# References:  
1. https://stackoverflow.com/questions/1936466/beautifulsoup-grab-visible-webpage-text
1. https://www.researchgate.net/post/how_to_scrape_text_from_webpage_using_beautifulsoup_python 
1. http://www.intelligent-d2.com/python/web-scraping-saving-file-using-python-beautifulsoup-requests/