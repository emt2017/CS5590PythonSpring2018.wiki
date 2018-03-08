# Lab 3: Assignment
<p>**Q.1**Pick any dataset from the dataset sheet in class sheet and make one prediction model using your imagination with Linear Discriminant Analysis*. Some examples are:</p>
<p>a.In the report provide convincible explanations about the difference of logisticregression and Linear Discriminant Analysis.</p>
<p>b.You can also pick dataset of your own.</p>
<br>

Answer to question (a):
<p>
Differences between logistic regression and discriminant analysis:
	<br>Logistic regression: The betas in the equation:
	<br>log((p1(x))/(1-p1(x)))=B_0+B_1 x
	<br>Are estimated using maximum likelihood estimate, while:
<br>Discriminant analysis: maximizes the difference by using the estimated mean/variance of the normal distribution
</p>

<br>

Screenshots:
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab3PythonPicures/1.png)
<br>


Code link: [Python Question 1 Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab3Python/Question1.py)
<br>
<b>Code that was run:</b>

```
#1)Pick any dataset from the dataset sheet in class sheet and make one
# prediction model using your imagination with Linear Discriminant Analysis*.
# Some examples are:
# a.In the report provide convincible explanations about the difference
# of logistic regression and Linear Discriminant Analysis.
# b.You can also pick dataset of your own.

from sklearn.datasets import *
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
from sklearn.model_selection import train_test_split
import numpy as np

iris = load_iris()

#extract data from iris dataset
data = iris.data #store the flower data
target = iris.target #store the target data

#apply cross validation to randomly create training and test data sets for better coverage
xTrain, xTest, yTrain, yTest = train_test_split(data, target, test_size=0.2)

#create a model using linear discriminant analysis, fit the training data in the model, predict test values.
model = LinearDiscriminantAnalysis(n_components=2).fit(xTrain,yTrain).predict(xTest)

#compare predicted test values with the test labels to calculate the accuracy.
error = np.mean(yTest != model) #calculate accuracy

#print value of error
print(error)

#logistic regression:
'''
The betas in the equation:
	log((p1(x))/(1-p1(x)))=B_0+B_1 x
	Are estimated using maximum likelihood estimate, while:
'''
#Discriminant analysis:
'''
maximizes the difference by using the estimated mean/variance of the normal distribution
'''
```

***
<p>**Q.2**Implement Support Vector Machineclassification, </p>
<p>
1)Choose one of the dataset using the datasets features in the scikit-learn
<br>2)Load the dataset
<br>3)According to your dataset, split the data to 20% testing data, 80% training data(you can also use any other number)
<br>4)Apply SVC with Linear kernel
<br>5)Apply SVC with RBF kernel
<br>6)Report the accuracy of the model on both models separately and report their differences if there is
<br>7)Report your view how can you increase the accuracy and which kernel is the best for your dataset and why
</p>

Answer to question 7):
<br>
<p>
** What I could do to increase the accuracy?: **
<br>You can increase the by normalizing the data, using the ensemble technique, which works like a democracy by taking votes from different sets of classifiers. You can also use a validation set, so instead of splitting the data into test and training, you would split the test into a test, training, and validation set and then do training, validation, and proceed to testing.
<br>** Which kernel is the best for the dataset?: **
<br>The radial basis function seemed to do better or equal to the liner kernel in 5/6 of the different models created. On the other hand they still yielded very similar results and the linear kernel takes less processing power. However, it is a small set of data, so I would still say that the rbf would be the best option for this dataset, but if the iris dataset was turned into “big data” then I would use the linear kernel.
</p>

Screenshots:
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab3PythonPicures/2.PNG)
<br>


Code link: [Python Question 2 Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab3Python/Question2.py)
<br>
<b>Code that was run:</b>

```
#2)Implement Support Vector Machineclassification,
# 1)Choose one of the dataset using the datasets features in the scikit-learn#####
# 2)Load the dataset##############################################################
# 3)According to your dataset, split the data to 20% testing data, 80% training data(you can also use any other number)#
# 4)Apply SVC with Linear kernel
# 5)Apply SVC with RBF kernel
# 6)Report the accuracy of the model on both models separately and report their differences if there is
# 7)Report your view how can you increase the accuracy and which kernel is the best for your dataset and why

from sklearn.datasets import *
from sklearn.svm import SVC
import numpy as np
from sklearn.model_selection import train_test_split

iris = load_iris()
data = iris.data
targets = iris.target

#apply cross validation to data
x_train, x_test, y_train, y_test = train_test_split(data, targets, test_size = 0.2, random_state = 5)

#create SVC model with linear kernel, fit the training data to the model, predict targets for test
model = SVC(kernel='linear').fit(x_train, y_train).predict(x_test)

#compare predicted test values with the test labels to calculate the accuracy.
error = np.mean(y_test != model) #calculate accuracy
print('linear kernel:')
print(error)

#create SVC model with radial basis function kernel, fit the training data to the model, predict targets for test
model = SVC(kernel='rbf').fit(x_train, y_train).predict(x_test)

#compare predicted test values with the test labels to calculate the accuracy.
error = np.mean(y_test != model) #calculate accuracy
print('rbf kernel:')
print(error)

#we can normalize the data and use ensembling to improve the accuracy
#determine if the model is linear or non-linear. If the model is non-linear then the radial basis function would be used.
#split into a test, training, and validation set.

```

***

<p>**Q.3**Write a program  Take an Inputfile. Use the simple approach below to summarize a text file:</p>
<p>
-Read the file
<br>-Using Lemmatization, apply lemmatization on the words
<br>-Apply the bigram on the text
<br>-Calculate the word frequency (bi-gram frequency) of the words(bi-grams)
<br>-Choose top fivebi-grams that has been repeated most
<br>-Go through the original text that you had in the file
<br>-Find all the sentences with those most repeated bi-grams
<br>-Extract those sentences and concatenate
<br>-Enjoy the summarization
</p>

Screenshots:
<br>
Input text file:
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab3PythonPicures/3.PNG)
<br>
Output:
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab3PythonPicures/4.PNG)
<br>

Code link: [Python Question 3 Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab3Python/Question3.py)
<br>
<b>Code that was run:</b>

```
#3)Write a program  Take an Inputfile.
# Use the simple approach below to summarize a text file:
# -Read the file ################################################################################################
# -Using Lemmatization, apply lemmatization on the words ########################################################
# -Apply the bigram on the text #################################################################################
# -Calculate the word frequency (bi-gram frequency) of the words(bi-grams) ######################################
# -Choose top five bi-grams that has been repeated most #########################################################
# -Go through the original text that you had in the file ########################################################
# -Find all the sentences with those most repeated bi-grams #####################################################
# -Extract those sentences and concatenate ######################################################################
# -Enjoy the summarization

from nltk.stem import WordNetLemmatizer
from nltk.util import bigrams
from nltk.tokenize import sent_tokenize, word_tokenize

with open('readFile', 'r') as readFile: #open file we want to read
    text = readFile.read() #save text from file
    #text = text.split() #split text into a list of words
    #http://www.nltk.org/api/nltk.stem.html
    textSentence = sent_tokenize(text) #make tokenize sentence
    textWord = word_tokenize(text) #make tokenize words
    Lemmatize = WordNetLemmatizer() #prepare lemmatization
    lemmatizedText = [] #initialize new text list for lemmatized words

    #lemmatize words and append to new list
    for word in textWord:
        lemmatizedText.append(Lemmatize.lemmatize(word))

    #https://www.nltk.org/api/nltk.html
    lemTextBiGram = list(bigrams(lemmatizedText))

    bigramFreq = dict() #create a dicitonary to store a frequency next to a number
    for bigram in lemTextBiGram:  #run through dictionary
        if bigram not in bigramFreq: #check if bigram is already in dictionary
            bigramFreq.update({bigram:1}) #if it is not then add to dicitonary
        elif bigram in bigramFreq: #else if bigram in the dictionary
            # then add one to the frequency instead of adding it to the dictionary
            bigramFreq[bigram] = bigramFreq[bigram] + 1

    #https://www.pythoncentral.io/how-to-sort-python-dictionaries-by-key-or-value/
    sortedBigramFreq=sorted(bigramFreq, reverse = True, key = bigramFreq.__getitem__) #sort the dicitonary
    top5 = sortedBigramFreq[0:5] #get the top five bigrams


    #iterate through sentences
    #check for top 5 bigrams
    #if true append sentence
    #check for duplicate sentences/make duplicates impossible by deleting if found
    bigramSentences = [] #initialize list
    top5String = [] #initialize list

    #turn top 5 bigrams into strings instead of tuples
    for bigram in top5: #run through top 5 bigrams
        for sentence in textSentence: #run through original tokenized sentences
            newSentence = list(bigrams(word_tokenize(sentence))) #make a list of bigrams in the particular sentence
            if bigram in newSentence: #check if bigram is in the that sentence
                bigramSentences.append(sentence) #append to sentence if bigram is in sentence
                textSentence.remove(sentence) #remove to avoid duplicates

    #concatenate the list of sentences
    concatenate = " ".join(bigramSentences)

    print(bigramSentences)
    print(concatenate)
```

***

<p>**Q.4**Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy.
<br>a.	Provide a good justification about the changes of the accuracy when we change the amount of K.
<br>b.	For example: compare the accuracy when K=1 and K is a big number like 50, why the accuracy will change
</p>

Answer:
<br>
<p>
If we make K a giant number then it will look at a lot of nearest neighbors, take the majority of them and assign the most frequent class, so the accuracy would be very bad because it would label everything as the most frequent class, which would not be true.  
</p>
<p>
If we make K too small like K=1 then the model will become incredibly complex because it will look at its nearest neighbor and if that one neighbor is class 2 then it will be class 2, but then if we take one next to it and that one ended up being class 3 then you’ll have a class 2 and 3 next to it, and if that continues you could end up with a checkered like pattern, and a very complex model that won’t be able to generalize well.
</p>
<p>
What I learned through a couple classes is that K=10 was found through extensive experimentation to be the best number to use for KNN. Obviously, we can also find a good KNN for our specific model through trial and error.
</p>

