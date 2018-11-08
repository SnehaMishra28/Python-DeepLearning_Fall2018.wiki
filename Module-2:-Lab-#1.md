Team: 14  
Professor: Yugyung Lee  

Name: Sneha Mishra  
Class ID: 19  
Email: smccr@mail.umkc.edu   
[MyGitHub](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/tree/master/Mod2_Lab1) 

Technical Partner:  
Name: Raju Nekadi  
Class ID: 20  
Email: rn8mh@mail.umkc.edu   
[GitHub](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018)  


YouTube Link explaining the Lab work can be found [here](https://www.youtube.com/watch?v=L3WPYVqMYWc)  
The report for the Lab work is  [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/Mod2Lab1.pdf)  
The source code for this lab work can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/tree/master/Mod2_Lab1/Source/DeepLearning_Lesson2)  


# Objective  
Linear  regression  uses  the  general  linear  equationY=b0+b1*X where Y is  a continuous dependent variable(for example predicting the prices of houses). Logistic regression is another generalized linear model procedure using the same  basic  formula,  but  instead  of  the  continuousY,  it  is  regressing  for  the  probability  of  a categorical outcome (for example predicting Email as spam or NOT spam. Also, another example can be using MNIST dataset in which the  labels of  the  dataset  are  10  different  categories.  So,  the  problem  will  be  predicting  the  correct  category  of  the input dataset).    


# Features   
* Implement the Linear Regression.  
* Implement Logistic Regression.  
* Show the graph in TensorBoard.  
* Report the accuracy changes, by changing the hyper parameter.  
* Understanding the difference between Linear Regression and Logistic Regression.  

# Steps:  
## Part 1:  
### Problem Statement:  
Implement the Linear Regression with any data set of your choice except the datasets being discussed in the class   
a. Show the graph in TensorBoard   
b. Plot the loss and then change the below parameter and report your view how the result changes in each case     
* a.learning rate
* b.batch size
* c.optimizer
* d.activation function

### Objective:
The objective for the first problem is analyse the Linear Regression Model on any Sample given Dataset.

Show the graph in TensorBoard Plot the loss and then change the below parameter and report your view how the result changes in each case a.learning rate b.batch size c.optimizer d.activation function

### Approach:
In order to implement the Linear Regression model we have take Abalone Dataset from UCI Data Repository. Using this dataset we can predict the age of abalone from physical measurement. We have used the various Deep Learning libraries and packages like Keras,Tensorboard, optimizer and Activation functions to evaluate the model.

More details are given in workflow section.

### Dataset used 
Dataset can be found [here](https://archive.ics.uci.edu/ml/datasets/abalone)

### Code:
The source code can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Source/DeepLearning_Lesson2/mod2_Lab1_1.py)

### Output/ Workflow:
A. Loaded the dataset and creating the Panda dataframe.
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/w1.png)

B.Created the Age Column in abalone_data panda dataframe.
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/w2.png)

C. Feature Statistic on given dataset
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/w3.png)

As we can see all the Features are Numeric except Sex. No Missing Data present.


D. Creating X,Y train and validation dataframe.
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/w4.png)

E. Normalizing the train and validation dataframe.
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/w5.png)

F. Model Definition 
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/w6.png)

G. Defining the Number Epoch , batch size and defining tensorboard logic for graph.
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/w7.png)

H. Fit the Model and calculating the Train and validation score .
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/w8.png)

I.At the last we have plotted the loss graph
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/w9.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/w10.png)


### Evaluation:
In order to evaluate the we run our programme ate get the train loss statistics. As we can see below for RMSprop optimizer, epoch=800 and batch size=128 and learning rate of 0.004 we got the minimum train loss. 
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/eval1.png)


Similarly changed the optimizer ,batch size activation function and learning rate and evaluated the train loss as shown below. 
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/al2.png)


### Tensorboard Graph:
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/tensorGraph.png)

### Loss Graph:
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/o1.png)

### Evaluation Sheet Path:
https://docs.google.com/spreadsheets/d/1vfn5EH3dsXHxFmImskFtaC3yfTK6_Q_qc6txYm_RevE/edit#gid=0


### Parameter:

### Conclusion:
Using the evaluation above we can see that the RMSprop gives the better training loss as compared to Adam optimizer and also Epoch and learning rate playes very significant role in same.

## Part 2:  
### Problem Statement:  
Implement Logistic Regression with any data set of your choice.  
a. Show the graph in TensorBoard  
b. Show the Loss in TensorBoard  
c. use score=model.evaluate(x_text, y_test)and then print(‘test accuracy’, score[1])to print the accuracy  
c. Change three hyper parameter and report how the accuracy changes


### Objective:
Linear regression uses the general linear equationY=b0+b1*X where Y is a continuous dependent variable(for example predicting the prices of houses). Logistic regression is another generalized linear model procedure using the same basic formula, but instead of the continuousY, it is regressing for the probability of a categorical outcome (for example predicting Email as spam or NOT spam.

### Dataset used 
MNIST dataset is used for this problem, in which the labels of the dataset are 10 different categories.  


### Code Snippet:
The source code can be found [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/tree/master/Mod2_Lab1/Source/DeepLearning_Lesson2)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/c2.1.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/c2.2.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/c2.3.png)

![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/c2.4.png)


### Output/ Workflow:
The output generated by the code can be found here [part1](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/out_mod2_Lab1_2.1.pdf) , [part 2](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/out_mod2_Lab1_2.2.pdf) , [part 3](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/out_mod2_lab1_2.3.pdf) , [part 4](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/out_mod2_lab1_2.4.pdf)

The code snippet of output generated are as follows:
![](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab1/Documents/o1.png)

### Parameter:
#### Part 1 of the problem:   
batch_size = 128   
nb_classes = 10   
nb_epoch = 100   
Optimizer='SGD'   

#### Part 2 of the problem:   
batch_size = 128   
nb_classes = 10   
nb_epoch = 100   
Optimizer='RMSprop'   

#### Part 3 of the problem:   
batch_size = 50   
nb_classes = 10   
nb_epoch = 20   
Optimizer='SGD'   

#### Part 4 of the problem:   
batch_size = 50     
nb_classes = 10   
nb_epoch = 100   
Optimizer='SGD'   

### Conclusion:
#### part 1- 
accuracy = 0.92 and loss = 0.28 (over test dataset)   

#### part 2- 
accuracy = 0.93 and loss = 0.3 (over test dataset)   

#### part 3- 
accuracy = 0.92 and loss = 0.3 (over test dataset)   

#### part 4- 
accuracy = 0.92 and loss = 0.27 (over test dataset)   

Thus it is observed that we get slightly more accuracy when epoch is 100, optimizer is SGD, less batch size and nb class is 10 compared to others.

# References:  
1. https://stackoverflow.com/questions/12146914/what-is-the-difference-between-linear-regression-and-logistic-regression
1. https://towardsdatascience.com/building-a-logistic-regression-in-python-step-by-step-becd4d56c9c8