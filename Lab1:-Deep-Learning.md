# Lab 1: Deep Learning

<b>Objective:</b> There is one objective:
	The project is to implement the logistic regression with a data set that was not used in class. Change the hyperparameters and show the graph in TensorBoard with the best parameters. Compare the results and talk about what happened when the hyperparameters were increased or decreased.
<br>

<b>Features: </b>
	Logistic regression: The betas in the equation:
	log((p1(x))/(1-p1(x)))=B_0+B_1 x
	Are estimated using maximum likelihood estimate
<br>

<b>Configuration: </b>
	Save parameters in an Array, clear the file for the next run, and open the file to start writing
	Create a for loop to iterate through each parameter and apply logistic regression on the mnist data
	The logistic regression starts with creating placeholders for the features
	Initializes the weights and biases for the logistic regression and then predicts the model, defines the loss 
function using softmax cross entropy, and computes the mean cross entropy.
	Trains and tests on the model
	Calculate the accuracy, and then write the accuracy to the open file.

<b>Input:</b>
The input data was from the mnist data set. This dataset consists of hand written numbers from 0 to 9 that have been written by different people. Each set of 0-9 is written by a different person. Each image in this data set is 28x28, so an array of 1x784 is created with ten for each person because 0-9 is ten. There are 20 different people, so there are 200 images total.

<b>Output:</b> The numbers after run is the accuracy for each run. These numbers are printed to a text file after logistic regression is done on each parameter.

```
Run: 0.9095
    learning_rate = 0.01
    batch_size = 128
    n_epochs = 25
Run: 0.9228
    learning_rate = 0.15
    batch_size = 128
    n_epochs = 25
Run: 0.9203
    learning_rate = 1
    batch_size = 128
    n_epochs = 25
Run: 0.9244
    learning_rate = 0.01
    batch_size = 10
    n_epochs = 25
Run: 0.9061
    learning_rate = 0.01
    batch_size = 200
    n_epochs = 25
Run: 0.8443
    learning_rate = 0.01
    batch_size = 128
    n_epochs = 1
Run: 0.9186
    learning_rate = 0.01
    batch_size = 128
    n_epochs = 100
Run: 0.9153
    learning_rate = 0.15
    batch_size = 10
    n_epochs = 100
Run: 0.9247
    learning_rate = 0.15
    batch_size = 128
    n_epochs = 100
```

<b>Discussion of Results: </b>My best set of parameters out of the parameters I tried ended up being a learning rate of 0.15, a batch size of 128, and 100 epochs. For the project I used a learning rate of 0.01, batch size of 128, and epochs of 25 as my “control” to determine what happened when each parameter was changed. 

<b>Changing Learning Rate:</b>
When the learning rate was increased from 0.01 to 0.15 the accuracy improved by about 1%, however when it was further increased the accuracy started to drop again, showing that there is a sweet spot for to find the best learning rate. 

<b>Changing the Batch Size:</b>
When the batch size was decreased the program started to run slower, and when the batch size hit 10 it ran very slow; however the performance/accuracy increase as the batch size got lower. This obviously shows that there is a major time vs accuracy trade off, and the user would have to find a sweet spot depending on their application.

<b>Changing the number of epochs:</b>
Theoretically as the number of epochs increases the accuracy should also increase, which was demonstrated very well. With 1 epoch the accuracy was 84%, drastically improved to almost 91% with 25 epochs and then to about 92% with 100 epochs. However, the 100 epochs took much longer to run through the program than the 25 epochs, so there is also a major time vs accuracy trade off that the data scientist will have to consider based off of their intentions.

<b>Limitation: </b>There aren’t really any limitations besides the limitations that come with using logistic regression. The code could be altered to loop through thousands of times to find the best model, however I only used a handle of different samples, so it wouldn’t take a tremendous amount of time. I could not find anything that went above 92.5% accuracy after iterating through at least 20 different parameter configurations, so I feel like it’s a safe bet that even if I did take the time to loop through a million different configurations it would be a very minimal improvement.

<b>TensorBoard:</b>

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/1.png)
<br>

Code link: [Python Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1DL/Question2.py)
<br>
<b>Code that was run:</b>
``` 
import numpy as np
import matplotlib.pyplot as plt
import tensorflow as tf
import xlrd

#https://raw.githubusercontent.com/tensorflow/models/master/official/wide_deep/wide_deep_test.csv
DATA_FILE = 'data/wide_deep_test.csv'
#https://web.stanford.edu/class/cs20si/2017/lectures/notes_03.pdf


import time
import numpy as np
import tensorflow as tf
from tensorflow.examples.tutorials.mnist import input_data
#load the MNIST dataset
MNIST = input_data.read_data_sets("/data/mnist", one_hot=True)

# the arrays carry the parameters for each run
lr = [0.15] #.15 0.9238, .2 0.9241
bs = [128]
ne = [100]
# clear the file for next run
open('scratch1', 'w').close()
# open file to write in order to store results for each run
with open('scratch1', 'w') as f:
    # the for loop iterates through the parameter arrays and runs logistic regression on each set
    for i in range(0, 1):
        # the parameters are defined by iterating through the array of numbers
        learn_rate = lr[i]
        batch_siz = bs[i]
        epoch = ne[i]
        # this creates the placeholders for features
        # each one of this pictures are held in an array of 1x784 known as a tensor
        X = tf.placeholder(tf.float32, [batch_siz, 784])
        Y = tf.placeholder(tf.float32, [batch_siz, 10])
        # Creates and initializes the weights and the bias's for the logistic regression
        w = tf.Variable(tf.random_normal(shape=[784, 10], stddev=0.01), name="weights")
        b = tf.Variable(tf.zeros([1, 10]), name="bias")

        # predicts the model
        logits = tf.matmul(X, w) + b
        # defines the loss function using softmax cross entropy
        entropy = tf.nn.softmax_cross_entropy_with_logits(logits=logits, labels=Y)
        loss = tf.reduce_mean(entropy)  # computes mean cross entropy
        # Trains the model
        optimizer = tf.train.GradientDescentOptimizer(learning_rate=learn_rate).minimize(loss)
        init = tf.global_variables_initializer()
        with tf.Session() as sess:
            sess.run(init)
            batch = int(MNIST.train.num_examples / batch_siz)
            writer = tf.summary.FileWriter('./graphs/graph1', sess.graph)

            for i in range(epoch):
                for _ in range(batch):
                    X_batch, Y_batch = MNIST.train.next_batch(batch_siz)
                    sess.run([optimizer, loss], feed_dict={X: X_batch, Y: Y_batch})
            writer.close()
            # test the model
            batch = int(MNIST.test.num_examples / batch_siz)
            total_correct_preds = 0
            for i in range(batch):
                X_batch, Y_batch = MNIST.test.next_batch(batch_siz)
                _, loss_batch, logits_batch = sess.run([optimizer, loss, logits],
                                                       feed_dict={X: X_batch, Y: Y_batch})
                preds = tf.nn.softmax(logits_batch)
                correct_preds = tf.equal(tf.argmax(preds, 1), tf.argmax(Y_batch, 1))
                accuracy = tf.reduce_sum(
                    tf.cast(correct_preds, tf.float32))
                total_correct_preds += sess.run(accuracy)

        # calculate the accuracy
        finalAccuracy = format(total_correct_preds / MNIST.test.num_examples)

        # write accuracy to the file
        f.write('Run: ' + finalAccuracy + '\n    learn_rate = '
                + str(learn_rate) + '\n    batch_siz = ' + str(batch_siz)
                + '\n    epoch = ' + str(epoch) + '\n')
```

## References

[1] 	C. Huyen, "https://web.stanford.edu/class/cs20si/2017/lectures/notes_03.pdf," 2017. [Online]. Available: https://web.stanford.edu/class/cs20si/2017/lectures/notes_03.pdf. [Accessed 6 4 2018].


