Functions that reduce the dimensionality of a matrix: NMatrix could borrow an idea from PDL and have two sets of functions:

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