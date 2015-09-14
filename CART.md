This wiki page documents the `CART` module of `Muster`.

[Introduction](#introduction)

[Usage](#usage)

[Issues](#issues)

***

## Introduction

CART, or classification and regression trees, are a machine learning technique that use decision trees as predictive models mapping observations about items to conclusions about their target value.  For more information, plese see the [Wikipedia article on decision tree learning](https://en.wikipedia.org/wiki/Decision_tree_learning).

The `CART` module represents a decision tree as a `DecisionTreeNode`.  A trivial decision tree will have only a `Leaf` node, while a non-trivial one will be rooted at an `Internal` node.

There are three simple steps to using an artificial neural network:

1. Initialising the network
2. Training the network
3. Using the trained network to make predictions

We shall briefly examine each of these steps.

#### Initialising the network

The `ANN` module contains the `ANN.init` function which accepts the following parameters:

```fsharp
let init
    (layerConfig : list<int>)
    (inputActivation : (double -> double))
    (dInputActivation : (double -> double))
    (outputActivation : (double -> double))
    (dOutputActivation : (double -> double))
    (learningParam : double)
    : Network =
    // Initialisation code
```

The first parameter, `layerConfig`, describes the dimensions of the input, hidden, and output layers of the artificial neural network.  For example, in order to design a network with an input layer with three neurons, three hidden layers with five, 10 and four neurons respectively, and an output layer with two neurons, we would set `layerConfig = [3; 5; 10; 4; 2]`.

The second parameter, `inputActivation`, is the activation function at all the layers except the output layer.  It is a function that maps a `double` to a `double`.

The third parameter, `dInputActivation`, is the derivative of `inputActivation`.  (In a subsequent revision of the `ANN` module we shall eliminate the requirement for this parameter by using automatic differentiation from the [DiffSharp](http://gbaydin.github.io/DiffSharp/) library.  But at this time this function must be provided explicitly.)

The fourth parameter, `outputActivation`, is the activation function at the output layer.  It too maps a `double` to a `double`.

The fifth parameter, `dOutputActivation`, is the derivative of `outputActivation`.

The final parameter, `learningParam`, is typically a small number that determines the rate at which the artificial neural network learns.  A small value of `learningParam` makes the network learn at a slower rate, but also retain that learning for a longer period.  A larger value indicates the opposite--that the network will learn more quickly, but is also more likely to forget the knowledge.  Typical values of `learningParam` range from `0.01` to about `0.1`.

The `ANN.init` function returns an initialised `Network`, which must now be trained.

#### Training the network

The `ANN` module contains the `ANN.train` function, which accepts the following parameters:

```fsharp
let train
    (aNN : Network)
    (trainingSet : TrainingSet)
    (numOfEpochs : int)
    (trainingMode : TrainingMode)
    : Network =
    // Body of train
```

The first parameter, `aNN` is the initialised network, the result of the first of the three steps mentioned in the introduction.  The third parameter, `numOfEpochs`, is the number of passes over the training set that will be made in the course of the training.  One must choose this number carefully.  Too low, and we will have a poorly trained network, one which is unable to provide good predictions.  Too high, and we will have an over-fitted network, one that is very accurate on the training set itself, but is unable to make meaningful extensions to data outside of the training set.

The final parameter is `trainingMode`.  It will be explained more clearly once the L-BFGS algorithm has been implemented, but for now it is recommended that users choose `ANN.TrainingMode.Single` as the mode for training the network.

The second parameter, `trainingSet`, has the type `ANN.TrainingSet`, which has the following implementation:

```fsharp
type TrainingSet = {InputVecsMat : Matrix<double>; OutputVecsMat: Matrix<double>}
```

Frequently it will be convenient to import the labelled pairs of a training set from a CSV file.  The `ANN` module provides the function `ANN.importTrainingSetFromFile`, which takes the following parameters:

```fsharp
let importTrainingSetFromFile
    (filePath : string)
    (inputDim : int)
    (outputDim : int)
    : TrainingSet =
    // Body of importTrainingSetFromFile
```
The first parameter, `filePath`, is the location of the CSV file that contains the labelled pairs.  Each line of the CSV file is expected to contain a comma-separated sequence of numbers representing the input and output labels.  The first `inputDim` elements of the sequence belong to the input label, and the last `outputDim` elements belong to the output label.  Furthermore, each comma-separated element of a line is expected to parse to a `double`.  For example, if `inputDim` were `2` and `outputDim` were `1`, then a line of the CSV file might have been `0.1, 0.2, 0.3`, where the first two elements would have belonged to the input label and the last element to the output label.

As we would expect, we now have a network that has been trained on our training set.  This trained network may be used to make predictions.

#### Using the trained network to make predictions

Now that we have a trained network, we may use it to make meaningful predictions.  (At least that is the hope!)

The `ANN` module contains the `ANN.getPrediction` function for this purpose.  It accepts the following parameters:

```fsharp
let getPrediction
    (aNN : Network)
    (inputVec : Vector<double>)
    : Vector<double> =
    // Body of getPrediction
```

The first parameter, `aNN`, is the trained network from which we want the prediction.  The second parameter, `inputVec`, which is of type `Vector<double>` as provided in the `MathNet.Numerics` library, is the input for which we want the prediction.

The result is a vector that represents the output of the function inferred from the training set.

## Usage

We shall train an artificial neural network on the CSV file called `sineOfSum.txt`.

```fsharp
// Specify the configuration of the various layers of the network
let layerConfig = [3; 5; 10; 4; 1]
// Set a suitable learning parameter
let learningParam = 0.05
// Initialise a network
let aNN =
    ANN.init
    layerConfig
    ANN.defaultInputActivation
    ANN.defaultDInputActivation
    ANN.defaultOutputActivation
    ANN.defaultDOutputActivation
    learningParam
// Import a training set from an available CSV file
// We must indicate the dimensions of the input and output labels
let trainingSet = ANN.importTrainingSetFromFile "sineOfSum.txt" 3 1
// Specify the number of times to loop over the training set
let numOfEpochs = 10000
// Set the training mode
let trainingMode = ANN.TrainingMode.Single
// Obtain a trained network
let tANN = ANN.train aNN trainingSet numOfEpochs trainingMode
// Use the trained network to make predictions
let pred = ANN.getPrediction tANN (vector [1.0; 2.0; 3.0])
```

## Issues

The L-BFGS algorithm has not yet been implemented in `Muster`.  This shortcoming will be addressed soon.