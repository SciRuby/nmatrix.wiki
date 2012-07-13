NMatrix is an experimental linear algebra library for Ruby, written mostly in C. It can be used with or without SciRuby, but is part of the SciRuby project. NMatrix was inspired by and based heavily upon NArray, by Masahiro Tanaka.

## Features

In addition to dense matrices, NMatrix supports two types of sparse storage (list-of-list and Yale). We support the following data classes:

* Byte (unsigned 8-bit integer)
* Integer (8, 16, 32, and 64-bit)
* Floating point (32 and 64-bit)
* Complex (64 and 128-bit)
* Rational (32, 64, and 128-bit)
* Ruby objects

NMatrix makes use of and exposes the CBLAS API included in ATLAS. However, we have also written BLAS templates for NMatrix-supported data types that are not included in ATLAS or LAPACK (e.g., rationals).

## Installation

General users:  ``gem install nmatrix``

SciRuby developers: ``git clone git://github.com/SciRuby/nmatrix.git``

## Brief Tutorial

### Creating matrices

Currently, you create NMatrix objects with the ``NMatrix#new`` method. The first parameter is the dimensions of the matrix, and the second parameter contains the initial values. For example, the following creates a 3x4 matrix filled with zeros:

    >> n = NMatrix.new( [3, 4], 0)
    >> n.pretty_print
    0  0  0  0
    0  0  0  0
    0  0  0  0
    => nil

If the first parameter is an integer, ``NMatrix.new`` returns a square matrix.

    >> n = NMatrix.new( 4, 0)   # Same as NMatri.new( [4,4], 0 )
    >> n.pretty_print
    0  0  0  0
    0  0  0  0
    0  0  0  0
    0  0  0  0
    => nil

Matrices need not have only two dimensions:

    # Create a 3D matrix (4 x 4 x 4)
    b = NMatrix.new([4,4,4], 0)

NVector is a short-cut for a one-dimensional matrix. In addition, the second parameter to ``NMatrix.new`` can be an array which specifies all the values in the matrix:

    >> x = NVector.new(5, [1,2,3,4,5])
    >> x.pretty_print
    1  2  3  4  5
    => nil
    
    >> B = NMatrix.new([2,5], [1,2,3,4,5,6,7,8,9,0])
    >> B.pretty_print
    1 2 3 4 5
    6 7 8 9 0

If the array of values has fewer elements than the matrix requires, ``NMatrix.new`` will repeat the array as many times as required:

    >> q = NMatrix.new([3,6], [1,2,3])
    >> q.pretty_print
    1  2  3  1  2  3
    1  2  3  1  2  3
    1  2  3  1  2  3

### Mathematical operations

[TODO]

### Advanced features

NMatrix supports several data types. NMatrix will try to guess the dtype based on the first initial value you provide (e.g., NMatrix.new(4, [0.0, 1]) will be :float32), but you can choose to provide a dtype in addition to or in lieu of initial values:

    >> n = NMatrix.new(4, [0,1], :rational128)
    >> n.pretty_print
    0/1  1/1  0/1  1/1
    0/1  1/1  0/1  1/1
    0/1  1/1  0/1  1/1
    0/1  1/1  0/1  1/1
    >> m = NMatrix.new(4, :int64)  # no initialization of values


