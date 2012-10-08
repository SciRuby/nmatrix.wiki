### Pages to write

This wiki should present lots of simple tutorials: how to do solve linear systems, how to decompose a matrix, how to use NMatrix to write more machine learning algorithms (e.g. k-means, some variant of neural networks), etc.

Also, I think that there should be some explanations about what are dtypes and stypes, what is yale matrix format, etc. Not everyone is acquainted with these things and it'd be great to learn them while browsing NMatrix's wiki.

So...

#### Tutorials

- How to solve linear systems.
- How to decompose a matrix.
- How to use NVector to write machine learning code, e.g. k-means, neural networks.
- How to input data from a {mat, csv, tsv, etc} file and store it into a NMatrix.

- What's a dtype? List all of them, explaining one at a time.
- What's a stype? Same thing.
- What's yale matrix format? Some links from wikipedia can help, but an explanation envolving NMatrix's implementation is mandatory.

- A `papers` section. I think that when people start using NMatrix for scientific work, we'd have a place to point to the published papers.

### NMatrix and NVector operations

We need to improve the supported operations not only in quantity, but they should be easy to remember and use. Also, working with anything from Integer and Numeric should be extremely straightforward:

    >> u = NMatrix.ones(2)
    >> 2 * u
    2 2 2
    2 2 2
    2 2 2
    
    >> u * 3
    3 3 3
    3 3 3
    3 3 3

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