This wiki page documents the `RandomForest` module of `Muster`.

[Introduction](#introduction)

[Usage](#usage)

[Issues](#issues)

***

## Introduction

Random forests are an ensemble learning method for classification, regression and other tasks.  They operate by constructing a multitude of decision trees from the sampled subsets of the data in a master data set.  For more information, please see the [Wikipedia article](https://en.wikipedia.org/wiki/Random_forest).

The `RandomForest` module leverages most of the constructions of the `DecisionTree` module.  The forest is represented as a list of nodes, each of which is a `DecisionTree.Node`.  For more details, please see the `DecisionTree` module and its [wiki page](https://github.com/Shredderroy/Muster/wiki/decision-trees).

The master data table from which the random forest is built can be parsed from the same kind of CSV file from which data tables for the `DecisionTree` module are parsed.  The `RandomForest.parseDataTableFromFile` accepts the following parameters:

```fsharp
let parseDataTableFromFile (filePath : string) : DataTable =
    // Body of parseDataTableFromFile
```

Having acquired a data table, we may now build the random forest.  There are two ways to do so.  The first is to use `RandomForest.buildDefault`, which uses `RandomForest.entropy` as the impurity function, `RandomForest.defaultSplitStopCriterion` as the stopping criterion for further splitting, and generates a sample size proportional to the number of trees requested in the forest:

```fsharp
let buildDefault (tbl : DataTable) (numOfTrees : int) : list<Node> =
    // Body of buildC45
```

The output of the above function is a `DecisionTree.Node`.  This node can be passed to `DecisionTree.getPrediction`, which has the following signature:

```fsharp
let getPrediction
    (c45Tree : Node)
    (inputMap : Map<DataType, DataType>)
    : list<int * DataType> =
    // Body of getPrediction
```

The parameter `inputMap` above is the input specification for which we seek a prediction from the given C4.5 tree.

## Usage

In the sample code below, we construct a C4.5 decision tree from the sample data file `SampleC45Data.txt` provided in the `Muster/SampleData/DecisionTree` directory.

```fsharp
let tbl =
    DecisionTree.parseDataTableFromFile
        @"..\..\..\Muster\SampleData\CART\SampleC45Data.txt"
let impurityFn = DecisionTree.entropy
let splitStopCriterion = DecisionTree.defSplitStopCriterion
let c45Tree = DecisionTree.buildC45 tbl impurityFn (Some splitStopCriterion)
printfn "c45Tree = %A" c45Tree
let inputMap =
    seq[
        (
        DecisionTree.DataType.Cat(DecisionTree.CatType.Str "HUMIDITY"),
        DecisionTree.DataType.Cont(DecisionTree.ContType.Flt 65.0))
    ]
    |> Map.ofSeq
printfn "inputMap = %A" inputMap
let prediction = DecisionTree.getPrediction c45Tree inputMap
printfn "prediction = %A" prediction
```

## Issues

As noted above, `Muster.DecisionTree` currently implements only the C4.5 algorithm.  A goal of the project is to implement a few other decision tree learning algorithms and provide the user with greater choice.