This wiki page documents the `DecisionTree` module of `Muster`.

[Introduction](#introduction)

[Usage](#usage)

[Issues](#issues)

***

## Introduction

Decision tree learning is a machine learning technique that uses decision trees as predictive models for mapping observations about items to conclusions about their target value.  For more information, please see the [Wikipedia article](https://en.wikipedia.org/wiki/Decision_tree_learning).

The `DecisionTree` module represents a decision tree as a `DecisionTree.Node`.  A trivial decision tree will have only a `DecisionTree.Node.Leaf` node, while a non-trivial one will be rooted at a `DecisionTree.Node.Internal` node.

The decision tree itself is constructed from a `DataTable`, which can be parsed from a CSV file.  The first line of the CSV file specifies the structure of the columns below.  The second line contains the column headers, while the subsequent lines contain the data.  The function `DecisionTree.parseDataTableFromFile` accepts the following parameters:

```fsharp
let parseDataTableFromFile (filePath : string) : DataTable =
    // Body of parseDataTableFromFile
```

There are several kinds of decision tree learning algorithms:

1.  ID3 (Iterative Dichotomiser 3)
2.  C4.5
3.  CART (Classification and Regression Trees)

among others.  **Currently the `Muster` module constructs only C4.5 trees.**

Having acquired a data table, we need two additional parameters before we can construct a C4.5 decision tree.  The signature of `DecisionTree.buildC45` is:

```fsharp
let buildC45
    (tbl : DataTable)
    (impurityFn : ImpurityFn)
    (splitStopCriterionOpt : option<SplitStopCriterion>)
    : Node =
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

In the sample code below, we construct a C4.5 decision tree from the sample data file `SampleC45Data.txt` provided in the `Muster/SampleData/DecisionTrees` directory.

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

As noted above, `Muster.DecisionTree` currently implements only the C4.5 algorithm.  A goal of the project is to implement a few other decision tree learning algorithms and provide the user of the library with greater choice.