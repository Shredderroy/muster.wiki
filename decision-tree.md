This wiki page documents the `DecisionTree` module of `Muster`.

[Introduction](#introduction)

[Usage](#usage)

[Issues](#issues)

***

## Introduction

Decision tree learning is a machine learning technique that uses decision trees as predictive models for mapping observations about items to conclusions about their target value.  For more information, please see the [Wikipedia article on decision tree learning](https://en.wikipedia.org/wiki/Decision_tree_learning).

The `DecisionTree` module represents a decision tree as a `DecisionTree.Node`.  A trivial decision tree will have only a `DecisionTree.Node.Leaf` node, while a non-trivial one will be rooted at an `DecisionTree.Node.Internal` node.

The decision tree itself is constructed from a `DataTable`, which can be parsed from a CSV file.  The first line of the CSV file specifies the structure of the columns below.  The second line contains the column headers, while the subsequent lines contain the data.  The function `DecisionTree.parseDataTableFromFile` accepts the following parameters:

```fsharp
let parseDataTableFromFile (filePath : string) : DataTable =
    // Body of parseDataTableFromFile
```

There are several kinds of decision tree learning algorithms:

(a) ID3 (Iterative Dichotomiser 3)
(b) C4.5
(c) CART (Classification and Regression Trees)

among others.  Currently this `Muster` module constructs only C4.5 trees.

Having built a data table, we need two additional parameters before we can construct a C4.5 decision tree.  The signature of `DecisionTree.buildC45` is:

```fsharp
let buildC45
    (tbl : DataTable)
    (impurityFn : ImpurityFn)
    (splitStopCriterionOpt : option<SplitStopCriterion>)
    : Node =
    // Body of buildC45
```

The output of the above function is a `DecisionTree.Node`.

## Usage

## Issues

