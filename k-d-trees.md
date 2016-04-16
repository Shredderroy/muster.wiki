This wiki page documents the `KDTree` module of `Muster`.

[Introduction](#introduction)

[Usage](#usage)

[Issues](#issues)

***

## Introduction

_k_-d trees are space partitioning data structures that can be used for nearest-neighbour and range searches with multi-dimensional keys, and for ray tracing.  For more information, please see the [Wikipedia article] (http://en.wikipedia.org/wiki/K-d_tree).

The `KDTree` module constructs the tree from an array of vectors.  The array can come from any source, such as a database or a CSV file.  The library also provides random generators for arrays of vectors for use in performance testing and simulations.  The vectors can be of any generic type that satisfies the comparison constraint.

The `KDTree.build` function builds the tree by successively sorting and splitting the array of vectors.  It first sorts all the vectors by the values contained in the first coordinate.  Then it finds the first vector that has the median value along the sorted coordinate and roots a binary tree at this node.  All the sorted vectors that are less than the coordinate value of this chosen vector form the left child of this root, while the rest form the right child.  The process is then repeated for each of the two children, this time by sorting the collection of vectors by the values contained in the second coordinate.  If at any stage the sorting occurs along the last coordinate of the vectors, then in the next stage the sorting occurs once again along the first coordinate.  This process is continued recursively until there are no more sub-arrays to sort.  

This process results in a balanced tree, which in turn provides very good performance during nearest neighbour and range queries.

After we have built the _k_-d tree, we may run nearest-neighbour and range queries against it by invoking `KDTree.runNNQuery` and `KDTree.runRangeQuery` respectively.  The functions accept the following parameters:

```fsharp
let runNNQuery
    (kDT : Node<'A>)
    (distFunc : DistFunc<'A>)
    (diffFunc : DiffFunc<'A>)
    (query : Query<'A>)
    : Set<Node<'A>> =
    // Body of runNNQuery

let runRangeQuery
    (kDT : Node<'A>)
    (query : Query<'A>)
    : Set<Node<'A>> =
    // Body of runRangeQuery
```

We now examine the function `runNNQuery` more closely.

The first parameter, `kDT` is the _k_-d tree against which we wish to run the query.  The second and third are two functions that are needed for the computation of the distances between vectors.  The `KDTree` module accepts custom distance and difference functions because a vector space can have many different metrics.  The library provides distance and difference functions only for the `int`, `int16`, `char` and `double` data types.  Others can be constructed easily.  The signature of `KDTree.runRangeQuery` is simpler, since the function does not need a metric.

The query itself is built using the `KDtree.Query` discriminated union.  It has the following fields:

```fsharp
type Query<'A> =
    | Just of Vec<'A>
    | JustInRadius of Vec<'A> * int
    | ClosedBounds of Vec<'A> * Vec<'A>
    | ClosedOpenBounds of Vec<'A> * Vec<'A>
    | OpenClosedBounds of Vec<'A> * Vec<'A>
    | OpenBounds of Vec<'A> * Vec<'A>
    | And of list<Query<'A>>
    | Or of list<Query<'A>>
    | Diff of list<Query<'A>>
```

This structure allows us to pack different kinds of queries:

1. Given a _k_-d tree `kDT` and a test vector `testVec`, we may wish to find just those vectors in `kDT` that are have the shortest distance to `testVec`.
2. Given a _k_-d tree `kDT`, a test vector `testVec` and a radius `r`, we may wish to find those vectors in `kDT` that are within a radius of `r` from `testVec`.
3. Given a _k_-d tree `kDT` and bounding vectors `vecLowerBound` and `vecUpperBound`, we may wish to find all the vectors in `kDT` that lie between the closed, semi-open, or open bounds.
4. Given a list of queries, we may wish to compute the intersection of all of them.
5. Given a list of queries, we may wish to compute the union of all of them.
6. Given a list of queries, we may wish to compute the complement of the first one and the union of all the rest.

A test vector is an array of option values.  Imagine a three-dimensional test vector.  If it has values along all the coordinate slots, it will have the form `[|Some x1; Some x2; Some x3|]`, where the `x`'s have the appropriate type.  But if certain coordinates have no values, the array will contain `None` in those positions.  The `KDTree.runNNQuery` function handles such missing values by not constraining the search along those coordinates.  This ability of the test vector to contain `None` in certain positions gives the library greater flexibility (at a small cost to the performance).

## Usage

We now look at sample code that uses the library.  In the snippet below we set up parameters for use in the random generation of the collection of vectors, but as mentioned above, in real-world usage the vectors will come from a different source.

```fsharp
// Set the dimension of each vector to 8
let dim = 8
// Set the number of such vectors to 16 "million"
let numOfVecs = 1024000 * 16
// We are going to generate vectors of short integers
// Set the maximum value of a coordinate slot to 16s
let maxVal = 16s
// With the above parameters, generate the collection of vectors
let (vecsArr : array<int16>) = KDTree.genRandInt16VecsArr dim numOfVecs maxVal
// Use the default difference and distance functions provided in the library
let diffFunc = KDTree.int16DiffFunc
let distFunc = KDTree.euclDistFunc
// Build the k-d tree; the return value is an option type
let kDT = (KDTree.build vecsArr).Value
// The number b determines the probability that a slot of the vector will be None
// A value of 7 indicates a 30% probability
let b = 7
let testVec1 = KDTree.genRandTestInt16Vec dim maxVal b
// A little bit of massaging is necessary to ensure proper bounds
// This is once again an artifact of the randomised testing
let testVec2 =
    (Array.zip testVec1 (KDTree.genRandTestInt16Vec dim maxVal b))
    |> Array.map (fun s ->
        match s with
        | Some t, Some u -> Some(t + u)
        | None, Some t -> Some t
        | _ -> None)
let radius = 100
let matches1 =
    KDTree.runNNQuery
        kDT
        distFunc
        diffFunc
        (KDTree.Query.Just testVec1)
let matches2 =
    KDTree.runNNQuery
        kDT
        distFunc
        diffFunc
        (KDTree.Query.JustInRadius(testVec1, radius))
let matches3 =
    KDTree.runRangeQuery
        kDT
        (KDTree.Query.ClosedBounds(testVec1, testVec2))
printfn "Num of matches1 = %A" (Set.count matches1)
printfn "Num of matches2 = %A" (Set.count matches2)
printfn "Num of matches3 = %A" (Set.count matches3)
```

## Issues

`KDTree.build` can sometimes take a long time to return.  With the dimensions provided in the example above (i.e. with 16,384,000 vectors each of which is eight-dimensional), the function needs about 200 seconds to build the tree.  Improving the performance of `KDTree.build` is a priority of the project.

Somewhat counterintuitively, `KDTree.runRangeQuery` is quite a bit faster than `KDTree.runNNQuery`.  On average, it is about three times as fast.  It remains a task for the project to run a profiler and uncover the reasons.

