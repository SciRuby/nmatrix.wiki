### Pages to write

We should write "SciRuby guides" to show how to use SciRuby in general. For the moment, while it's hard to create a more complex application using various subprojects (Statsample, NMatrix, distribution, etc), we should leave stuff here.

Also, we should have a `papers` section. I think that when people start using NMatrix for scientific work, we'd have a place to point to the published papers.

- How to solve linear systems.
- How to decompose a matrix.
- How to use NVector to write machine learning code, e.g. k-means, neural networks => I'm working on it! (agarie)
- How to input data from a {mat, csv, tsv, etc} file and store it into a NMatrix => Create a separate gem for this

### NMatrix and NVector operations

We need to improve the supported operations not only in quantity, but they should be easy to remember and use. 

    >> u = NMatrix.ones(2)
    >> 2 * u
    2 2
    2 2
    
    >> u + 3
    4 4
    4 4

FIXME: I think `a.mult` needs to be added as a shortcut.

FIXME2: I think that `a * a` should be matrix multiplication and component-wise multiplication should be another shortcut. (agarie)

### Functions that reduce the dimensionality of a matrix

NMatrix could borrow an idea from PDL and have two sets of functions:

    sum   vs   sumover
    avg   vs   average
    max   vs   maximum
    min   vs   minimum

Where the long-name versions act over only one dimension and the short-name versions act over an entire matrix. For example:

    >> a = NMatrix.new([3,3], 2)
    >> sum(a)
    => 54
    >> sumover(a).pretty_print
    18  18  18