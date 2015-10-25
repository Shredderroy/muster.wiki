This wiki page documents the `PCA` module of `Muster`.

[Introduction](#introduction)

[Usage](#usage)

[Issues](#issues)

***

## Introduction

Principal component analysis is a statistical procedure that uses an orthogonal transformation to convert a set of observations of possibly correlated variables into a set of linearly uncorrelated variables known as principal components.  For more information, please see the [Wikipedia article](https://en.wikipedia.org/wiki/Principal_component_analysis).

The `Muster.PCA` module is currently the simplest of all the modules of `Muster`.

The first function is `PCA.changeBasis`, which has the following signature:

```fsharp
let changeBasis (mat : Matrix<double>) : Matrix<double> =
    // Body of changeBasis
```

Effectively, given a matrix `mat`, this function returns a matrix whose columns are the eigenvalues of the symmetric matrix `(Matrix.transpose mat) * mat`.

The next function in the module is `reduceMatDim`, which has the following signature:

```fsharp
let reduceMatDim
    (eps : double)
    (basisMat : Matrix<double>)
    (mat : Matrix<double>)
    : Matrix<double> =
    // Body of reduceMatDim
```

The first parameter is a small positive number called `eps`, which determines the number of principal components to retain in the matrix product `mat * basisMat`.  If all the entries of a column of the product are less than `eps`, that column is effectively the zero vector and is discarded.  The resulting matrix contains the principal components such that the component with the highest variance is in the first column, the component with the next highest variance is in the second column, and so on.

The next function in the module is `reduceVecDim`, which has the following signature:

```fsharp
let reduceVecDim
    (numOfCoordsToSkip : int)
    (basisMat : Matrix<double>)
    (vec : Vector<double>)
    : Vector<double> =
    // reduceVecDim
```

This performs a similar function as `reduceMatDim`, but it accepts an integer called `numOfCoordsToSkip`.  The result is a vector of the same dimension as the number of columns in the result of `reduceMatDim`.

## Usage

```fsharp

// Set the dimensions of the matrix
let numOfRows, numOfCols = 7, 3
// Generate a matrix with a dependent (or correlated) column
let x =
    let y =
        DenseMatrix.init
            numOfRows
            numOfCols
            (fun _ _ ->
                let s = rnd.NextDouble()
                if rnd.Next() % 2 = 0 then s else -s)
    let z = y |> Matrix.toColSeq |> (vector << List.ofSeq << Seq.head)
    Matrix.insertCol (numOfCols - 2) (2.0 * z) y
// Get the change of basis matrix
let newBasisMat = PCA.changeBasis x
// Reduce the dimension of the original matrix
let rMat = PCA.reduceMatDim 0.01 newBasisMat x
printfn "rMat = %A" rMat
// Generate a random vector
let vec =
    DenseVector.init
        (Matrix.columnCount y)
        (fun _ ->
            let s = rnd.NextDouble()
            if rnd.Next() % 2 = 0 then s else -s)
let rVec =
    PCA.reduceVecDim
        ((Matrix.columnCount y) - (Matrix.columnCount t))
        newBasisMat
        vec
printfn "%A" rVec
```

## Issues

The function `reduceMatDim` assumes that the observation matrix being passed has column-wise zero empirical mean.  This requirement is not enforced anywhere in the function.