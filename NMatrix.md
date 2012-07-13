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




