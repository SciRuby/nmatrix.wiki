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
