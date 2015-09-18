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
let buildDefault (tbl : DataTable) (numOfTrees : int) : Forest =
    // Body of buildC45
```

There is another function, called `RandomForest.buildWithParams` which accepts the following parameters:

```fsharp
let buildWithParams
    (tbl : DataTable)
    (numOfTrees : int)
    (sampleSize : SampleSize)
    (impurityFn : ImpurityFn)
    (splitStopCriterionOpt : option<SplitStopCriterion>)
    : Forest =
    // Body of buildWithParams
```

This function allows the user to better control the construction of the forest.

In either case the output is a `Forest`, which is just an alias for `list<RandomForest.Node>`.  This `RandomForest.Forest` can be used to make predictions:

```fsharp
let getPrediction
    (foerst : Forest)
    (inputMap : Map<DataType, DataType>)
    : list<int * DataType> =
    // Body of getPrediction
```

The parameter `inputMap` above the same as the one for `DecisionTree.getPrediction`.

## Usage

In the sample code below, we construct a random forest from the sample data file `SampleC45Data.txt` provided in the `Muster/SampleData/DecisionTree` directory.

```fsharp
let tbl =
    RandomForest.parseDataTableFromFile
        @"..\..\..\Muster\SampleData\CART\SampleC45Data.txt"
// Build a default forest with four trees
let forest = RandomForest.buildDefault tbl 4
let inputMap =
    seq[
        (
        DecisionTree.DataType.Cat(DecisionTree.CatType.Str "HUMIDITY"),
        DecisionTree.DataType.Cont(DecisionTree.ContType.Flt 65.0))
    ]
    |> Map.ofSeq
printfn "inputMap = %A" inputMap
let prediction = RandomForest.getPrediction forest inputMap
printfn "prediction = %A" prediction
```

## Issues

As noted above, `Muster.DecisionTree` currently implements only the C4.5 algorithm.  A goal of the project is to implement a few other decision tree learning algorithms and provide the user with greater choice.