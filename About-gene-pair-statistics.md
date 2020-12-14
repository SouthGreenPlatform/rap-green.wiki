Tree reconciliation with RapGreen produces a rooted and annotated tree, but also a complete statistics 
`.tsv`
 file specifying the evolutionary events separating each pair of genes in the tree. An example is provided here:
https://github.com/SouthGreenPlatform/rap-green/blob/master/example_files/example_rapgreen_statistics.tsv.txt



`git clone https://github.com/SouthGreenPlatform/rap-green.git`

## Step 1: java pattern matching daemon installation and configuration

The pattern matching daemon is a Java process that load the phylogenetic tree collection in RAM, and interact with the tree pattern editor using a client-server protocol, taking in charge the combinatory part of the method. So, the daemon should be installed in a server with enough RAM (count 3-5 Go for 1,000,000 terminal genes). The daemon server should be visible from the web server that will host the www facilites, and a logical port should be opened.

* Compile the RapGreen java package (mostly tested in Java 8, but compatible with newer of older versions):

`cd rap-green`