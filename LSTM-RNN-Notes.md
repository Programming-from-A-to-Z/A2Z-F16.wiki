## Examples
  * Based on [RecurrentJS](https://github.com/karpathy/recurrentjs)
      * [RNN/LSTM with p5.js](https://github.com/shiffman/A2Z-F16/tree/gh-pages/week11-rnn-lstm/recurrent-p5-js) - [run in the browser](https://shiffman.github.io/A2Z-F16/week11-rnn-lstm/recurrent-p5-js/)
      * [RNN/LSTM node/express API](https://github.com/shiffman/A2Z-F16/tree/gh-pages/week11-rnn-lstm/recurrent-node-js)
  * Based on [Keras LSTM examples](https://github.com/fchollet/keras/tree/master/examples) and [LSTM IMDB Movie Review Tutorial](https://github.com/thenomemac/IMDB-LSTM-Tutorial/blob/master/imdbLSTM.ipynb) by Josiah Olson
      * [LSTM generator](https://github.com/shiffman/A2Z-F16/tree/gh-pages/week11-rnn-lstm/lstm_generator)
      * [LSTM sentiment analysis](https://github.com/shiffman/A2Z-F16/tree/gh-pages/week11-rnn-lstm/lstm_sentiment)

## Background Reading
  * [A Return to Machine Learning](https://medium.com/@kcimc/a-return-to-machine-learning-2de3728558eb#.q9kx12or4) by Kyle McDonald
  * [Nature of Code Neural Networks](http://natureofcode.com/book/chapter-10-neural-networks/)
  * [The Unreasonable Effectiveness of Recurrent Neural Networks](http://karpathy.github.io/2015/05/21/rnn-effectiveness/)
  * [Understanding LSTM Networks](http://colah.github.io/posts/2015-08-Understanding-LSTMs/)

## Tools and Resources
  * [RecurrentJS](https://github.com/karpathy/recurrentjs) (JavaScript)
  * [TensorFlow](https://www.tensorflow.org/) -- Google's open source machine learning framework (C++/python)
  * [Keras](https://keras.io/) -- High level wrapper for machine learning (works on top of tensorflow)
  * [Run Keras models in the browser](https://transcranial.github.io/keras-js/#/imdb-bidirectional-lstm)
  * [Torch-RNN](https://github.com/jcjohnson/torch-rnn) (Lua)
     * [Torch RNN Mac Install Guide](http://www.jeffreythompson.org/blog/2016/03/25/torch-rnn-mac-install/)

## Glossary
  * RNN: [Recurrent Neural Network](https://en.wikipedia.org/wiki/Recurrent_neural_network)
  * LSTM: [Long Short-Term Memory](https://en.wikipedia.org/wiki/Long_short-term_memory)
  * [Supervised Learning](https://en.wikipedia.org/wiki/Supervised_learning): training with "known" data
  * Epoch: single pass through the entire training set
  * Model: The results of a training process (can be saved for later use).
  * Word (or char) vector: You can’t feed a string as training input to a neural network.  A "word vector" is a way of representing text data that a neural network can understand.  There isn't one way of doing this, but the end result is typically a big array of values describing every word (or char) from a given corpus and it's likelihood of appearing with another word around it.  Here is a [JavaScript demo of "word2vec"](https://igliu.com/word2vec-json/) and more from [google's word2vec](https://code.google.com/archive/p/word2vec/).
  * Prediction: The output of a neural network with arbitrary inputs.
  * Learning Rate: This is a value that tells the neural network how fast to change its weights based on errors. When it is first training, it should learn fast but as it gets better that learning should "slow down."
  * Perplexity: A measurement of accuracy: how much is the model guessing?  A perplexity of 1 is no guessing, a perplexity of 10 is guessing between 10 options.
  * Temperature: Affects the randomness of predictions.  High temperatures (1.0+) will produce more unexpected outcomes but you'll see more "errors".  Low temperatures will produce expected outcomes, but include a lot of repetition or most common words.
  
## Installing Tensorflow and Keras

1) [Tensorflow installation](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/g3doc/get_started/os_setup.md#pip-installation) (below is for Python 2 on Mac OSX with CPU only, for other OS and GPU training, see this link) 
```
$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-0.11.0-py2-none-any.whl
$ sudo pip install --upgrade $TF_BINARY_URL
```

2) [Keras installation](https://keras.io/#installation)

```
$ sudo pip install keras
```


