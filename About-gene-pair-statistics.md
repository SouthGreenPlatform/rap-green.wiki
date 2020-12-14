Tree reconciliation with RapGreen produces a rooted and annotated tree, but also a complete statistics 
`.tsv`
 file specifying the evolutionary events separating each pair of genes in the tree. An example is provided here:

https://github.com/SouthGreenPlatform/rap-green/blob/master/example_files/example_rapgreen_statistics.tsv

Each line describes a gene pair relashionship, as follows:

* The first item
`GENE1`
 is the first sequence of the pair

* The second item
`kVALUE`
is quite prospective corresponds to the number of leaves under the last common ancestor of the considered gene pair.

* The next item
`DIST`
 corresponds to the total evolutive distance between the two genes, estimated using the sum of all branch lengths between them.

* The next item
`GENE1`
 is the first sequence of the pair
