This wiki page documents the `CART` module of `Muster`.

[Introduction](#introduction)

[Usage](#usage)

[Issues](#issues)

***

## Introduction

CART, or classification and regression trees, are a machine learning technique that uses decision trees as predictive models for mapping observations about items to conclusions about their target value.  For more information, please see the [Wikipedia article on decision tree learning](https://en.wikipedia.org/wiki/Decision_tree_learning).

The `CART` module represents a decision tree as a `DecisionTreeNode`.  A trivial decision tree will have only a `Leaf` node, while a non-trivial one will be rooted at an `Internal` node.

The decision tree itself is constructed from a `DataTable`, which can be parsed from a CSV file.  The first line of the CSV file specifies the structure of the columns below.  The second line contains the column headers, while the subsequent lines contain the data.  The function `CART.parseDataTableFromFile` accepts the following parameters:

```fsharp
let parseDataTableFromFile (filePath : string) : DataTable =
    // Body of parseDataTableFromFile
```

There are several kinds of decision tree algorithms:

(a) ID3 (Iterative Dichotomiser 3)
(b) C4.5
(c) CART

Having built a data table, we need two additional parameters before we can construct a decision tree.  The signature of `CART.buildC45`

## Usage

## Issues

