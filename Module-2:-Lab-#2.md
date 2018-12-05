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
[GitHub](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018)  


YouTube Link explaining the Lab work can be found [here](https://youtu.be/KUsG7yV8oz0)  
The report for the Lab work is  [here](https://github.com/SnehaMishra28/Python-DeepLearning_Fall2018/blob/master/Mod2_Lab2/Document/Python%20and%20Deep%20Learning%20Programming%20Lab%204.pdf)  
The source code for this lab work can be found [here]()  
The available datasets formats can be found [here](http://www.cs.cornell.edu/people/pabo/movie-review-data/)


# Objective  
To be familiar with TensorFlow Deep Learning and Deep Learning algorithms library. To apply CNN, LSTM and RNN models on text and image datasets for Text and Image Classification.   



# Problems/ Questions:   
## Part 1:   
### Objective:
Implementing the Text Classification using the CNN Model on text dataset.


### Approach:
For Text Classification using CNN we have used the Positive and Negative Polarity datasets. First of all we have loaded pre-processed polarity data from files, split the data into words and generate labels and returns vectors, labels, vocabulary, and inverse vocabulary.     

Split the processed data into train and test for our model.    

The setup the CNN Model using Embedding of Size 256 using the vocabulary we created. We have set 3 convolutional layers of filter size 3 4 5 ,3 MaxPool layer, Relu activation function and then compile our model using Adam optimizer. Perform Model fitting on train data and evaluated the model score and accuracy.    

Also plotted the Loss and Accuracy on graph. The detailed explanation given below in workflow section.   

### Workflow:
Fist of all loaded the preprocessed file and extracted the input vectors, labels, vocabulary, and inverse vocabulary using the data_helprs.py file.



Train and Test Data Creation



Creating Model , adding the Embedding CONV2D,MaxPool and Compile the model.



Fitting the Model on train data and train it . Calculated the accuracy and score and plot loss and accuracy on graph.



This concludes our workflow.

### Dataset:
http://www.cs.cornell.edu/people/pabo/movie-review-data/

### Parameters:
None

### Evaluation:
After running the model for the for 20 Epochs, batch size of 80 and dropout of 50% we got the got the score and accuracy of 72% and 75% respectively.



### Conclusion:
CNN Model is very good for Text Classification.
 

## Part 2:    
### Objective:
Implementing the Text Classification using the LSTM Model on text dataset.

### Approach:
For Text Classification using CNN we have used the Positive and Negative Polarity datasets.First of all we have loaded preprocessed polarity data from files, split the data into words and generate labels and returns vectors, labels, vocabulary, and inverse vocabulary.

Split the processed data into train and test for our model.

The setup the LSTM Model using Embedding. Add the LSTM layer of 100 with dropout 20% .Added the Dense of size 2 and activation used is sigmoid . Compile model using adam optimizer Perform Model fitting on train data and evaluated the model score and accuracy.

Also plotted the Loss and Accuracy on graph. The detailed explanation given below in workflow section.

### Workflow:
Fist of all loaded the preprocessed file and extracted the input vectors, labels, vocabulary, and inverse vocabulary using the data_helprs.py file.



Train and Test Data Creation



Creating model, Embedding, Adding LSTM Layer Dense layer and compiling using adam optimizer.



We fitted the model on train data and train it . Calculated the accuracy and score and plot loss and accuracy on graph.



This Concludes our workflow.

### Dataset:
http://www.cs.cornell.edu/people/pabo/movie-review-data/

### Parameters:
None

### Evaluation:
After running the model for the for 20 Epochs, batch size of 80 and dropout of 50% we got the got the score and accuracy of 69% and 50% respectively. 

### Conclusion:
LSTM Model gives average performance for Text Classification as compared to CNN. 


## Part 3:    
### Objective:
Comparing the LSTM and CNN Model Using above models.

### Comparison Results:
From the above models we got below Accuracy and Loss plots.

### CNN LOSS and ACCURACY




### LSTM LOSS AND ACCURACY




### Observations:
CNN has achieved good validation accuracy with high consistency , LSTM gave average performance but not consistent as CNN.
LSTM model architecture is not for deployment in production .
CNN outperformed LSTM in training time.
Objective:
To apply CNN Model on Image Dataset.

### Approach:
For CNN model training and testing. I had used the small CFIR-10 dataset. CNN Model take input image for classification and follow it definitions.

We used the keras and Tensorflow as backend . Loaded the inbuilt CIFR-10 and created the CNN model with multiple Conv2D layer, Maxpooling and dropout layer.

Compile the model with loss categorical_crossentropy and optimizer rmsprop. Fitted the model on tain and test data for training. Calculated score and accuracy plotted same on graph.

### Workflow:
First of all we have loaded the cifr-10 .The data, split between train and test sets,converts the vectors into binary class matrices.



Created and Compiled the model.



Fitted the model on train and test. Calculated the score, accuracy and plot the graph for loss and accuracy.



This Concludes the workflow.

### Dataset:
Used inbuilt dataset cifar
https://www.cs.toronto.edu/~kriz/cifar.html

### Parameters:
None

### Evaluation:
With 15 Epoch and batch size 32 we will give accuracy of 71 percent. We can improve the accuracy with more epochs.



### Conclusion:
We can see from below loss and Accuracy graph CNN performs very well on image datasets.

Accuracy:



Loss 



# References:  
1. https://medium.com/@ksusorokina/image-classification-with-convolutional-neural-networks-496815db12a8
1. https://towardsdatascience.com/recurrent-neural-networks-and-lstm-4b601dd822a5 
1. https://medium.com/@sabber/classifying-yelp-review-comments-using-lstm-and-word-embeddings-part-1-eb2275e4066b
