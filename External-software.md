This is a brief list of software packages or libraries which are not part of SciRuby, and may not even have Ruby bindings, but are nonetheless interesting. These are packages that are worth remembering as possible targets of future work for SciRuby. All the software in this list is open source.

### [ROOT](http://root.cern.ch/drupal/)

A highly advanced package for scientific visualization and data analysis, primarily in the area of particle physics. ROOT is developed by CERN and contains many features specific to high energy physics, though it is also used for astrophysics and data mining. One important property of ROOT is that it already contains [full Ruby bindings](http://root.cern.ch/root/HowtoRuby.html). ROOT is a somewhat overwhelming package, but it is very much keeping in mind for the future. ROOT is published under the LGPL license.

![Sample plot](http://upload.wikimedia.org/wikipedia/commons/thumb/6/6a/2D_ROI.jpg/300px-2D_ROI.jpg)

Features:

* Histogramming and graphing to view and analyze distributions and functions.
* Curve fitting (regression analysis) and minimization of functionals.
* Statistics tools used for data analysis.
* Matrix algebra.
* Four-vector computations, as used in high energy physics.
* Standard mathematical functions.
* Multivariate data analysis, e.g. using neural networks.
* Image manipulation, used, for instance, to analyze astronomical pictures.
* Access to distributed data (in the context of the Grid).
* Distributed computing, to parallelize data analyses.
* Persistence and serialization of objects, which can cope with changes in class definitions of persistent data,
access to databases.
* 3D visualizations (geometry).
* Creating files in various graphics formats, like PostScript, PNG and SVG.
* Interfacing Python and Ruby code in both directions.
* Interfacing Monte Carlo event generators.

### [HippoDraw](http://www.slac.stanford.edu/grp/ek/hippodraw/)

> HippoDraw provides a highly interactive data analysis environment. It is written in C++ with the Qt library from Trolltech. HippoDraw can be used as a stand-a-lone application or a Python extension module. In the latter case, Python is effectively the scripting language for HippoDraw.

![Sample plots](http://www.slac.stanford.edu/grp/ek/hippodraw/canvaswindow.png)