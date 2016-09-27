# Welcome to the automatic-test wiki!

The test creates a source, a team (splitter + peers), transmits a video and computes the number of lost chunks per round. A [Gnuplot](http://www.gnuplot.info) script is also provided for plotting the number of peers per round and the number of lost chunks per round. Peers stay in the team a random time modulated by the [Weibull distribution](https://en.wikipedia.org/wiki/Weibull_distribution). All the parameters of the simulation can be controlled using the command line invocation of the script.
