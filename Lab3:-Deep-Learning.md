# Lab 3: Deep Learning
<br>

Code link: [Python Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab3DL%20(2).zip)

<br>
<b>Objective:</b> 1.	Use the same model to perform CNN, RNN, and LSTM and compare the results. Which model worked the best for your dataset?
<br>

<b>Features: </b>
 Creates a CNN, RNN, and LSTM with the Reuters newswire dataset.
<br>

<b>Configuration: </b>
<br>
	**1.** The CNN was created by organizing the data into multiple classes, creating filters, creating the embedding 
           layers, using convolution with the maxpool layers and combines the pooled features. The predictions are then 
           calculated after the dropout is added.
<br>
        **2.** The RNN was created in a separate file.  The LSTM has same process as the RNN with a change of one line.
<br>
        **3.** The RNN’s started out reading the data from the given text file, builds the dataset, initializes parameters and 
           weights and biases, generates minibatches and calculates the loss and accuracy.

<b>Input:</b>
The input data was from the Reuters newswire dataset. The Reuters dataset consists of five different subjects: exchanges, organizations, people, places, and topics for the CNN and the combine file combines them for both RNN’s.

<b>Output:</b> The output of the program is the accuracy and loss with the CNN parameters.

**<p>LSTM Results: </p>**

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab3DLImg/1.png)
<br>

**<p>RNN Results: </p>**

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab3DLImg/2.png)
<br>

**<p>CNN Results: </p>**

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab3DLImg/3.png)
<br>

**Parameters** The best parameters in previous projects
<br>
**CNN:**
  ```
embedding_dim: 128
  filter_sizes: 2,3,4
  dropout_keep_prob: 0.5
  l2_reg_lambda: 0.0
  num_epochs = 200
```

**RNN and LSTM:**
 ``` 
learning_rate = 0.001
  training_iters = 10000
  display_step = 1000
  n_input = 3
  hidden layers = 512
```



<b>Discussion of Results: </b>
<br>
**CNN vs RNN & LSTM**
<br>
CNN ended up doing the best out of RNN and LSTM because the accuracy of CNN ended up being 0.772727, however the loss was 89.946, which is very high. Whereas, both RNN’s had losses between 3.9 and 6 meaning the models may be better than the CNN model because the high loss of the CNN may mean that the model over fitted, and it may get a much lower accuracy on outside data. 
<br>
<br>
**CRNN vs LSTM**
<br>
On the other hand the accuracy of the RNN and LSTM were very bad. The RNN accuracy ranged between 10 and 18% and the LSTM ranged between 3 and 11%. The RNN is clearly a superior model for the dataset than the LSTM because not only does it get almost twice as much accuracy, it also has half the loss meaning the RNN does not overfit and it works better. Before running the program I was expecting the LSTM to work better than the RNN but according to this run that is not always the case.
<br>
<br>
**If I had to choose one model out of these three:**
<br>
This is not an easy choice because of the high loss on the CNN model. If I had to choose then it would be between the regular RNN and the CNN, but I think I would choose the CNN because I don’t believe the overfitting would make the accuracy lower than 20% like the RNN model is giving. Having the accuracy below 20% means that the RNN model is worse than just randomly choosing meaning it is a completely worthless model, but the CNN model still has some hope of being better than random and can still have some use, so I would have to say CNN created the best model out of the three.
<br>



<b>TensorBoard: 1524527775</b>

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2DLPics/1.png)
<br>

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2DLPics/2.png)
<br>

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2DLPics/3.png)
<br>

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2DLPics/4.png)
<br>

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2DLPics/5.png)
<br>


Code link: [Python Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab3DL%20(2).zip)
<br>
<b>Code that was run:</b>
train.py
``` 
#! /usr/bin/env python

import tensorflow as tf
import numpy as np
import os
import time
import datetime
import data_helpers
from text_cnn import TextCNN
from tensorflow.contrib import learn
from numpy import array

# Parameters
# ==================================================

# Data loading params
tf.flags.DEFINE_float("dev_sample_percentage", .1, "Percentage of the training data to use for validation")
#tf.flags.DEFINE_string("positive_data_file", "./data/rt-polaritydata/rt-polarity.pos", "Data source for the positive data.")
#tf.flags.DEFINE_string("negative_data_file", "./data/rt-polaritydata/rt-polarity.neg", "Data source for the negative data.")


tf.flags.DEFINE_string("positive_data_file", "./data/textCatCollection/all-exchanges-strings.lc.txt", "Data source for the positive data.")
tf.flags.DEFINE_string("negative_data_file", "./data/textCatCollection/all-orgs-strings.lc.txt", "Data source for the negative cool data.")
tf.flags.DEFINE_string("positive_data_file1", "./data/textCatCollection/all-people-strings.lc.txt", "Data source for the positive data.")
tf.flags.DEFINE_string("negative_data_file2", "./data/textCatCollection/all-places-strings.lc.txt", "Data source for the negative cool data.")
tf.flags.DEFINE_string("positive_data_file3", "./data/textCatCollection/all-topics-strings.lc.txt", "Data source for the positive data.")

# Model Hyperparameters
tf.flags.DEFINE_integer("embedding_dim", 128, "Dimensionality of character embedding (default: 128)")
tf.flags.DEFINE_string("filter_sizes", "2,3,4", "Comma-separated filter sizes (default: '3,4,5')")
tf.flags.DEFINE_integer("num_filters", 128, "Number of filters per filter size (default: 128)")
tf.flags.DEFINE_float("dropout_keep_prob", 0.5, "Dropout keep probability (default: 0.5)")
tf.flags.DEFINE_float("l2_reg_lambda", 0.0, "L2 regularization lambda (default: 0.0)")

# Training parameters
tf.flags.DEFINE_integer("batch_size", 207, "Batch Size (default: 64)")
tf.flags.DEFINE_integer("num_epochs", 200, "Number of training epochs (default: 200)")
tf.flags.DEFINE_integer("evaluate_every", 100, "Evaluate model on dev set after this many steps (default: 100)")
tf.flags.DEFINE_integer("checkpoint_every", 100, "Save model after this many steps (default: 100)")
tf.flags.DEFINE_integer("num_checkpoints", 5, "Number of checkpoints to store (default: 5)")

# Misc Parameters
tf.flags.DEFINE_boolean("allow_soft_placement", True, "Allow device soft device placement")
tf.flags.DEFINE_boolean("log_device_placement", False, "Log placement of ops on devices")

FLAGS = tf.flags.FLAGS
FLAGS._parse_flags()
print("\nParameters:")
for attr, value in sorted(FLAGS.__flags.items()):
    print("{}={}".format(attr.upper(), value))
print("")

# Data Preparation
# ==================================================

# Load data
print("Loading data...")
#assigns classes
x_text, y = data_helpers.load_data_and_labels(FLAGS.positive_data_file, FLAGS.negative_data_file,FLAGS.positive_data_file1, FLAGS.negative_data_file2,FLAGS.positive_data_file3)
f = open("xtraintext",'w')#make sure getting correct matrices
f.write(str(x_text))
f.close()
# Build vocabulary
max_document_length = max([len(x.split(" ")) for x in x_text])
vocab_processor = learn.preprocessing.VocabularyProcessor(max_document_length)
x = np.array(list(vocab_processor.fit_transform(x_text)))

# Randomly shuffle data
np.random.seed(10)
shuffle_indices = np.random.permutation(np.arange(len(y)))
x_shuffled = x[shuffle_indices]
y_shuffled = y[shuffle_indices]



# Split train/test set
# TODO: This is very crude, should use cross-validation
dev_sample_index = -1 * int(FLAGS.dev_sample_percentage * float(len(y)))
f = open("xtraintext", 'w')  # make sure getting correct matrices
f.write(str(x_shuffled))
f.close()

x_train, x_dev = x_shuffled[:dev_sample_index], x_shuffled[dev_sample_index:]
y_train, y_dev = y_shuffled[:dev_sample_index], y_shuffled[dev_sample_index:]

a=np.asarray(x_train)
np.savetxt("xtraintext.csv",a,delimiter=",")

x_train = x_train[:,:]
y_train = y_train[:,:]
print(x_train)
print("Vocabulary Size: {:d}".format(len(vocab_processor.vocabulary_)))
print("Train/Dev split: {:d}/{:d}".format(len(y_train), len(y_dev)))


# Training
# ==================================================


#y_train = np.transpose(y_train[:,:])

with tf.Graph().as_default():
    session_conf = tf.ConfigProto(
      allow_soft_placement=FLAGS.allow_soft_placement,
      log_device_placement=FLAGS.log_device_placement)
    sess = tf.Session(config=session_conf)
    with sess.as_default():
        cnn = TextCNN(
            sequence_length=x_train.shape[1],#changed this !!!!!!!
            num_classes=y_train.shape[1],
            vocab_size=len(vocab_processor.vocabulary_),
            embedding_size=FLAGS.embedding_dim,
            filter_sizes=list(map(int, FLAGS.filter_sizes.split(","))),
            num_filters=FLAGS.num_filters,
            l2_reg_lambda=FLAGS.l2_reg_lambda)

        # Define Training procedure
        global_step = tf.Variable(0, name="global_step", trainable=False)
        optimizer = tf.train.AdamOptimizer(1e-3)#ddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd
        grads_and_vars = optimizer.compute_gradients(cnn.loss)
        train_op = optimizer.apply_gradients(grads_and_vars, global_step=global_step)

        # Keep track of gradient values and sparsity (optional)
        grad_summaries = []
        for g, v in grads_and_vars:
            if g is not None:
                grad_hist_summary = tf.summary.histogram("{}/grad/hist".format(v.name), g)
                sparsity_summary = tf.summary.scalar("{}/grad/sparsity".format(v.name), tf.nn.zero_fraction(g))
                grad_summaries.append(grad_hist_summary)
                grad_summaries.append(sparsity_summary)
        grad_summaries_merged = tf.summary.merge(grad_summaries)

        # Output directory for models and summaries
        timestamp = str(int(time.time()))
        out_dir = os.path.abspath(os.path.join(os.path.curdir, "runs", timestamp))
        print("Writing to {}\n".format(out_dir))

        # Summaries for loss and accuracy
        loss_summary = tf.summary.scalar("loss", cnn.loss)
        acc_summary = tf.summary.scalar("accuracy", cnn.accuracy)

        # Train Summaries
        train_summary_op = tf.summary.merge([loss_summary, acc_summary, grad_summaries_merged])
        train_summary_dir = os.path.join(out_dir, "summaries", "train")
        train_summary_writer = tf.summary.FileWriter(train_summary_dir, sess.graph)

        # Dev summaries
        dev_summary_op = tf.summary.merge([loss_summary, acc_summary])
        dev_summary_dir = os.path.join(out_dir, "summaries", "dev")
        dev_summary_writer = tf.summary.FileWriter(dev_summary_dir, sess.graph)

        # Checkpoint directory. Tensorflow assumes this directory already exists so we need to create it
        checkpoint_dir = os.path.abspath(os.path.join(out_dir, "checkpoints"))
        checkpoint_prefix = os.path.join(checkpoint_dir, "model")
        if not os.path.exists(checkpoint_dir):
            os.makedirs(checkpoint_dir)
        saver = tf.train.Saver(tf.global_variables(), max_to_keep=FLAGS.num_checkpoints)

        # Write vocabulary
        vocab_processor.save(os.path.join(out_dir, "vocab"))

        # Initialize all variables
        sess.run(tf.global_variables_initializer())

        def train_step(x_batch, y_batch):
            """
            A single training step
            """

            feed_dict = {
              cnn.input_x: x_batch,
              cnn.input_y: y_batch,
              cnn.dropout_keep_prob: FLAGS.dropout_keep_prob
            }

            _, step, summaries, loss, accuracy = sess.run(
                [train_op, global_step, train_summary_op, cnn.loss, cnn.accuracy],
                feed_dict)
            time_str = datetime.datetime.now().isoformat()
            print("{}: step {}, loss {:g}, acc {:g}".format(time_str, step, loss, accuracy))
            train_summary_writer.add_summary(summaries, step)



        def dev_step(x_batch, y_batch, writer=None):
            """
            Evaluates model on a dev set
            """
            feed_dict = {
              cnn.input_x: x_batch,
              cnn.input_y: y_batch,
              cnn.dropout_keep_prob: 1.0
            }

            step, summaries, loss, accuracy = sess.run(
                [global_step, dev_summary_op, cnn.loss, cnn.accuracy],
                feed_dict)
            time_str = datetime.datetime.now().isoformat()
            print("{}: step {}, loss {:g}, acc {:g}".format(time_str, step, loss, accuracy))
            if writer:
                writer.add_summary(summaries, step)


        #x_train = np.transpose(x_train[:, :])

        # Generate batches
        batches = data_helpers.batch_iter(
            list(zip(x_train, y_train)), FLAGS.batch_size, FLAGS.num_epochs)
        #x_train = np.transpose(x_train[:, :])
        # Training loop. For each batch...
        for batch in batches:
            x_batch, y_batch = zip(*batch)
            #x_batch = ([6, 0, 0, 0],[37,  0,  0,  0], [67,  0,  0,  0],[68,  0,  0,  0], [31,  0,  0,  0], [82,  0,  0,  0],[24,  0,  0,  0], [40, 41,  0,  0],[21,  0,  0,  0], [15,  0,  0,  0],[18,  0,  0,  0],[55,  0,  0,  0],[83,  0,  0,  0], [77,  0,  0,  0],[32,  0,  0,  0],[96,  0,  0,  0],[53,  0,  0,  0],[54,  0,  0,  0], [44,  0,  0,  0],[84, 86,  0,  0], [20,  0,  0,  0], [60,  0,  0,  0], [94,  0,  0,  0],[73,  0,  0,  0], [47,  0,  0,  0],[13,  0,  0,  0],[64,  0,  0,  0], [91,  0,  0,  0], [84, 85,  0,  0], [95,  0,  0,  0], [28,  0,  0,  0], [3, 0, 0, 0], [45,  0,  0,  0], [34,  0,  0,  0],[46,  0,  0,  0], [43,  0,  0,  0], [52,  0,  0,  0], [81,  0,  0,  0], [51,  0,  0,  0], [23,  0,  0,  0], [39,  0,  0,  0],[58,  0,  0,  0],[38,  0,  0,  0],[22,  0,  0,  0],[8, 0, 0, 0],[48,  0,  0,  0],[19,  0,  0,  0],[65,  0,  0,  0],[57,  0,  0,  0],[12,  0,  0,  0],[70, 72,  0,  0],[49,  0,  0,  0],[79,  0,  0,  0],[40, 42,  0,  0],[92,  0,  0,  0],[5, 0, 0, 0],[59,  0,  0,  0], [17,  0,  0,  0],[4, 0, 0, 0], [26,  0,  0,  0], [7, 0, 0, 0],[33,  0,  0,  0], [74,  0,  0,  0], [25,  0,  0,  0])
            #x_batch = array(x_batch).reshape(1,64,4)

            #x_train = np.transpose(x_train[:, :])
            train_step(x_batch, y_batch)
            current_step = tf.train.global_step(sess, global_step)
            if current_step % FLAGS.evaluate_every == 0:
                print("\nEvaluation:")
                dev_step(x_dev, y_dev, writer=dev_summary_writer)
                print("")

            if current_step % FLAGS.checkpoint_every == 0:
                path = saver.save(sess, checkpoint_prefix, global_step=current_step)
                print("Saved model checkpoint to {}\n".format(path))
© 2018 GitHub, Inc.
```

***

text_cnn.py
``` 
import tensorflow as tf
import numpy as np


class TextCNN(object):
    """
    A CNN for text classification.
    Uses an embedding layer, followed by a convolutional, max-pooling and softmax layer.
    """
    def __init__(
      self, sequence_length, num_classes, vocab_size,
      embedding_size, filter_sizes, num_filters, l2_reg_lambda=0.0):

        # Placeholders for input, output and dropout
        self.input_x = tf.placeholder(tf.int32, [None, sequence_length], name="input_x")
        self.input_y = tf.placeholder(tf.float32, [None, num_classes], name="input_y")
        self.dropout_keep_prob = tf.placeholder(tf.float32, name="dropout_keep_prob")

        # Keeping track of l2 regularization loss (optional)
        l2_loss = tf.constant(0.0)

        # Embedding layer
        with tf.device('/cpu:0'), tf.name_scope("embedding"):
            self.W = tf.Variable(
                tf.random_uniform([vocab_size, embedding_size], -1.0, 1.0),
                name="W")
            self.embedded_chars = tf.nn.embedding_lookup(self.W, self.input_x)
            self.embedded_chars_expanded = tf.expand_dims(self.embedded_chars, -1)

        # Create a convolution + maxpool layer for each filter size
        pooled_outputs = []
        for i, filter_size in enumerate(filter_sizes):
            with tf.name_scope("conv-maxpool-%s" % filter_size):
                # Convolution Layer
                filter_shape = [filter_size, embedding_size, 1, num_filters]
                W = tf.Variable(tf.truncated_normal(filter_shape, stddev=0.1), name="W")
                b = tf.Variable(tf.constant(0.1, shape=[num_filters]), name="b")
                conv = tf.nn.conv2d(
                    self.embedded_chars_expanded,
                    W,
                    strides=[1, 1, 1, 1],
                    padding="VALID",
                    name="conv")
                # Apply nonlinearity
                h = tf.nn.relu(tf.nn.bias_add(conv, b), name="relu")
                # Maxpooling over the outputs
                pooled = tf.nn.max_pool(
                    h,
                    ksize=[1, sequence_length - filter_size + 1, 1, 1],
                    strides=[1, 1, 1, 1],
                    padding='VALID',
                    name="pool")
                pooled_outputs.append(pooled)

        # Combine all the pooled features
        num_filters_total = num_filters * len(filter_sizes)
        self.h_pool = tf.concat(pooled_outputs, 3)
        self.h_pool_flat = tf.reshape(self.h_pool, [-1, num_filters_total])

        # Add dropout
        with tf.name_scope("dropout"):
            self.h_drop = tf.nn.dropout(self.h_pool_flat, self.dropout_keep_prob)

        # Final (unnormalized) scores and predictions
        with tf.name_scope("output"):
            W = tf.get_variable(
                "W",
                shape=[num_filters_total, num_classes],
                initializer=tf.contrib.layers.xavier_initializer())
            b = tf.Variable(tf.constant(0.1, shape=[num_classes]), name="b")
            l2_loss += tf.nn.l2_loss(W)
            l2_loss += tf.nn.l2_loss(b)
            self.scores = tf.nn.xw_plus_b(self.h_drop, W, b, name="scores")
            self.predictions = tf.argmax(self.scores, 1, name="predictions")

        # CalculateMean cross-entropy loss
        with tf.name_scope("loss"):
            losses = tf.nn.softmax_cross_entropy_with_logits(logits=self.scores, labels=self.input_y)
            self.loss = tf.reduce_mean(losses) + l2_reg_lambda * l2_loss

        # Accuracy
        with tf.name_scope("accuracy"):
            correct_predictions = tf.equal(self.predictions, tf.argmax(self.input_y, 1))
            self.accuracy = tf.reduce_mean(tf.cast(correct_predictions, "float"), name="accuracy")

```

***


data_helpers.py
```
import numpy as np
import re
import itertools
from collections import Counter


def clean_str(string):
    """
    Tokenization/string cleaning for all datasets except for SST.
    Original taken from https://github.com/yoonkim/CNN_sentence/blob/master/process_data.py
    """
    string = re.sub(r"[^A-Za-z0-9(),!?\'\`]", " ", string)
    string = re.sub(r"\'s", " \'s", string)
    string = re.sub(r"\'ve", " \'ve", string)
    string = re.sub(r"n\'t", " n\'t", string)
    string = re.sub(r"\'re", " \'re", string)
    string = re.sub(r"\'d", " \'d", string)
    string = re.sub(r"\'ll", " \'ll", string)
    string = re.sub(r",", " , ", string)
    string = re.sub(r"!", " ! ", string)
    string = re.sub(r"\(", " \( ", string)
    string = re.sub(r"\)", " \) ", string)
    string = re.sub(r"\?", " \? ", string)
    string = re.sub(r"\s{2,}", " ", string)
    return string.strip().lower()

#changed this!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
def load_data_and_labels(positive_data_file, negative_data_file,positive_data_file1, negative_data_file2,positive_data_file3):
    """
    Loads MR polarity data from files, splits the data into words and generates labels.
    Returns split sentences and labels.
    """
    # Load data from files
    positive_examples = list(open(positive_data_file, "r").readlines())
    positive_examples = [s.strip() for s in positive_examples]
    negative_examples = list(open(negative_data_file, "r").readlines())
    negative_examples = [s.strip() for s in negative_examples]
    positive1_examples = list(open(positive_data_file1, "r").readlines())
    positive1_examples = [s.strip() for s in positive1_examples]
    negative2_examples = list(open(negative_data_file2, "r").readlines())
    negative2_examples = [s.strip() for s in negative2_examples]
    positive3_examples = list(open(positive_data_file3, "r").readlines())
    positive3_examples = [s.strip() for s in positive3_examples]

    # Split by words
    x_text = positive_examples + negative_examples + positive1_examples + negative2_examples + positive3_examples
    x_text = [clean_str(sent) for sent in x_text]
    # Generate labels
    #positive_labels = [[0, 1, 0, 0, 0] for _ in positive_examples]
    #negative_labels = [[1, 0, 0, 0, 0] for _ in negative_examples]
    #positive1_labels = [[0, 0, 0, 1, 0] for _ in positive_examples]
    #negative2_labels = [[0, 0, 1, 0, 0] for _ in negative_examples]
    #positive3_labels = [[0, 0, 0, 0, 1] for _ in positive_examples]
    positive_labels = [[0, 1] for _ in positive_examples]
    negative_labels = [[1, 0] for _ in negative_examples]
    positive1_labels = [[2, 1] for _ in positive_examples]
    negative2_labels = [[3, 2] for _ in negative_examples]
    positive3_labels = [[4, 3
                         ] for _ in positive_examples]

    y = np.concatenate([positive_labels, negative_labels, positive1_labels, negative2_labels, positive3_labels], 0)
    return [x_text, y]

'''    
    positive_labels = [[0, 0, 0, 0, 1] for _ in positive_examples]
    negative_labels = [[0, 0, 0, 1, 0] for _ in negative_examples]
    positive1_labels = [[0, 0, 1, 0, 0] for _ in positive_examples]
    negative2_labels = [[0, 1, 0, 0, 0] for _ in negative_examples]
    positive3_labels = [[1, 0, 0, 0, 0] for _ in positive_examples]
    
    positive_labels = [[1, 1, 1, 1, 0] for _ in positive_examples]
    negative_labels = [[1, 1, 1, 0, 1] for _ in negative_examples]
    positive1_labels = [[1, 1, 0, 1, 1] for _ in positive_examples]
    negative2_labels = [[1, 0, 1, 1, 1] for _ in negative_examples]
    positive3_labels = [[0, 1, 1, 1, 1] for _ in positive_examples]
    
    positive_labels = [[1, 0, 0, 0, 0] for _ in positive_examples]
    negative_labels = [[0, 1, 0, 0, 0] for _ in negative_examples]
    positive1_labels = [[0, 0, 1, 0, 0] for _ in positive_examples]
    negative2_labels = [[0, 0, 0, 1, 0] for _ in negative_examples]
    positive3_labels = [[0, 0, 0, 0, 1] for _ in positive_examples]
'''



def batch_iter(data, batch_size, num_epochs, shuffle=True):
    """
    Generates a batch iterator for a dataset.
    """
    data = np.array(data)
    data_size = len(data)

    num_batches_per_epoch = int((len(data)-1)/batch_size) + 1

    for epoch in range(num_epochs):
        # Shuffle the data at each epoch
        if shuffle:
            shuffle_indices = np.random.permutation(np.arange(data_size))
            shuffled_data = data[shuffle_indices]
        else:
            shuffled_data = data
        for batch_num in range(num_batches_per_epoch):
            start_index = batch_num * batch_size
            end_index = min((batch_num + 1) * batch_size, data_size)
            yield shuffled_data[start_index:end_index]
```


***

rnn_words.py

```
'''
A Recurrent Neural Network (LSTM) implementation example using TensorFlow..
Next word prediction after n_input words learned from text file.
A story is automatically generated if the predicted word is fed back as input.

Author: Rowel Atienza
Project: https://github.com/roatienza/Deep-Learning-Experiments
'''

from __future__ import print_function

import numpy as np
import tensorflow as tf
from tensorflow.contrib import rnn
import random
import collections
import time

start_time = time.time()


def elapsed(sec):
    if sec < 60:
        return str(sec) + " sec"
    elif sec < (60 * 60):
        return str(sec / 60) + " min"
    else:
        return str(sec / (60 * 60)) + " hr"


# Text file containing words for training
#.CNN/data/textCatCollection/combinedData.txt
training_file = './CNN/data/textCatCollection/combinedData'


def read_data(fname):
    with open(fname) as f:
        content = f.readlines()
    content = [x.strip() for x in content]
    content = [content[i].split() for i in range(len(content))]
    content = np.array(content)
    content = np.reshape(content, [-1, ])
    return content


training_data = read_data(training_file)
print("Loaded training data...")


def build_dataset(words):
    count = collections.Counter(words).most_common()
    dictionary = dict()
    for word, _ in count:
        dictionary[word] = len(dictionary)
    reverse_dictionary = dict(zip(dictionary.values(), dictionary.keys()))
    return dictionary, reverse_dictionary


dictionary, reverse_dictionary = build_dataset(training_data)
vocab_size = len(dictionary)

# Parameters
learning_rate = 0.001
training_iters = 10000
display_step = 1000
n_input = 3

# number of units in RNN cell
n_hidden = 512

# tf Graph input
x = tf.placeholder("float", [None, n_input, 1])
y = tf.placeholder("float", [None, vocab_size])

# RNN output node weights and biases
weights = {
    'out': tf.Variable(tf.random_normal([n_hidden, vocab_size]))
}
biases = {
    'out': tf.Variable(tf.random_normal([vocab_size]))
}


def RNN(x, weights, biases):
    # reshape to [1, n_input]
    x = tf.reshape(x, [-1, n_input])

    # Generate a n_input-element sequence of inputs
    # (eg. [had] [a] [general] -> [20] [6] [33])
    x = tf.split(x, n_input, 1)


    rnn_cell = rnn.MultiRNNCell([rnn.BasicLSTMCell(n_hidden),rnn.BasicLSTMCell(n_hidden)])

    # Uncomment line below to test but comment out the 2-layer rnn.MultiRNNCell above
    #rnn_cell = rnn.BasicLSTMCell(n_hidden)

    # generate prediction
    outputs, states = rnn.static_rnn(rnn_cell, x, dtype=tf.float32)

    # there are n_input outputs but
    # we only want the last output
    return tf.matmul(outputs[-1], weights['out']) + biases['out']


pred = RNN(x, weights, biases)

# Loss and optimizer
cost = tf.reduce_mean(tf.nn.softmax_cross_entropy_with_logits(logits=pred, labels=y))
optimizer = tf.train.RMSPropOptimizer(learning_rate=learning_rate).minimize(cost)

# Model evaluation
correct_pred = tf.equal(tf.argmax(pred, 1), tf.argmax(y, 1))
accuracy = tf.reduce_mean(tf.cast(correct_pred, tf.float32))

# Initializing the variables
init = tf.global_variables_initializer()

# Launch the graph
with tf.Session() as session:
    session.run(init)
    step = 0
    offset = random.randint(0, n_input + 1)
    end_offset = n_input + 1
    acc_total = 0
    loss_total = 0

    while step < training_iters:
        # Generate a minibatch. Add some randomness on selection process.
        if offset > (len(training_data) - end_offset):
            offset = random.randint(0, n_input + 1)

        symbols_in_keys = [[dictionary[str(training_data[i])]] for i in range(offset, offset + n_input)]
        symbols_in_keys = np.reshape(np.array(symbols_in_keys), [-1, n_input, 1])

        symbols_out_onehot = np.zeros([vocab_size], dtype=float)
        symbols_out_onehot[dictionary[str(training_data[offset + n_input])]] = 1.0
        symbols_out_onehot = np.reshape(symbols_out_onehot, [1, -1])

        _, acc, loss, onehot_pred = session.run([optimizer, accuracy, cost, pred], \
                                                feed_dict={x: symbols_in_keys, y: symbols_out_onehot})
        loss_total += loss
        acc_total += acc
        if (step + 1) % display_step == 0:
            print("Iter= " + str(step + 1) + ", Average Loss= " + \
                  "{:.6f}".format(loss_total / display_step) + ", Average Accuracy= " + \
                  "{:.2f}%".format(100 * acc_total / display_step))
            acc_total = 0
            loss_total = 0
            symbols_in = [training_data[i] for i in range(offset, offset + n_input)]
            symbols_out = training_data[offset + n_input]
            symbols_out_pred = reverse_dictionary[int(tf.argmax(onehot_pred, 1).eval())]
            print("%s - [%s] vs [%s]" % (symbols_in, symbols_out, symbols_out_pred))
        step += 1
        offset += (n_input + 1)
    print("Optimization Finished!")
    print("Elapsed time: ", elapsed(time.time() - start_time))
    print("Run on command line.")

    while True:
        prompt = "%s words: " % n_input
        sentence = input(prompt)
        sentence = sentence.strip()
        words = sentence.split(' ')
        if len(words) != n_input:
            continue
        try:
            symbols_in_keys = [dictionary[str(words[i])] for i in range(len(words))]
            for i in range(32):
                keys = np.reshape(np.array(symbols_in_keys), [-1, n_input, 1])
                onehot_pred = session.run(pred, feed_dict={x: keys})
                onehot_pred_index = int(tf.argmax(onehot_pred, 1).eval())
                sentence = "%s %s" % (sentence, reverse_dictionary[onehot_pred_index])
                symbols_in_keys = symbols_in_keys[1:]
                symbols_in_keys.append(onehot_pred_index)
            print(sentence)
        except:
            print("Word not in dictionary")

```

## References

[1] Lesson4SourceCode
<br>
[2] Lesson5SourceCode
