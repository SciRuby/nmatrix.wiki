### Planned Features for NMatrix 0.1.0, our first beta release

* calculation of determinant (LAPACK-free), trace, and eigenvalues (characteristic polynomial) (0.1.0)
* exponentials and square roots
* matrix inversions (LAPACK-free)
* matrix decomposition/factorization
* calculation of norms
* tensor products
* principal component analysis (PCA)
* improved file I/O
  * compression of yale symmetries in I/O
* operation scheduling
* parallelization of some types of operations
* optimization of non-BLAS data types on BLAS-like operations (e.g., matrix multiplication for rational numbers)
* Ruby/GSL interoperability

Some questions:

- Is "principal component analysis (PCA)" really necessary here? I think it shouldn't be in NMatrix, but in a higher-level library. NMatrix should be the *core* of numerical computations.
- Both "operation scheduling" and "parallelization of some types of operations" sounds good, but I can't see why we'd need them for our beta release. Shouldn't we push them a bit more forward?
- I think that "Ruby/GSL interoperability" should be given **top priority** right now. It's important to be able to interface with the rest of SciRuby.

### Pages to write

We should write "SciRuby guides" to show how to use SciRuby in general. For the moment, while it's hard to create a more complex application using various subprojects (Statsample, NMatrix, distribution, etc), we should leave stuff here.

Also, we should have a `papers` section. I think that when people start using NMatrix for scientific work, it'd be good to have a place to point to the published papers. Of course, we should put it on sciruby.com eventually.

### NMatrix and NVector operations

We need to improve the supported operations not only in quantity, but they should be easy to remember and use. 


FIXME: I think that `a * a` should be matrix multiplication and component-wise multiplication should be another shortcut. The `dot` operation is extremely unfriendly to newcomers and very different from other packages without a *clear* reason. (agarie)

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