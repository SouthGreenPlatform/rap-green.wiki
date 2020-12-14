Tree reconciliation with RapGreen produces a rooted and annotated tree, but also a complete statistics 
`.tsv`
 file specifying the evolutionary events separating each pair of genes in the tree. An example is provided here:

https://github.com/SouthGreenPlatform/rap-green/blob/master/example_files/example_rapgreen_statistics.tsv

Each line describes a gene pair relashionship, as follows:

* The first item
`GENE1`
 is the first gene of the pair.

* The second item
`kVALUE`
is quite prospective corresponds to the number of leaves under the last common ancestor of the considered gene pair.

* The next item
`DIST`
 corresponds to the total evolutive distance between the two genes, estimated using the sum of all branch lengths between them.

* The next item
`SPEC`
 is the number of speciation nodes between the two genes.

* The next item
`T-DUP`
 is the number of topological duplication between the two genes. A topological duplication is inferred in a node G of the gene tree by an incongruence between the species tree and the gene tree on G. G must not have any redundancy of species represented under its two sons.

* The next item
`I-DUP`
 is the number of intersection duplication between the two genes. An intersection duplication is inferred in a node G of the gene tree a redundancy of species represented under its two sons.

* The next item
`U-DUP`
 is the number of recent duplication between the two genes. An recent duplication specific to one species. It is not counted as an intersection duplication, but is in fact an intersection duplication with only one species represented under the duplication node.

* The next item
`ORTHO`
 is true if the two considered genes have diverged after a speciation event. (orthologs)

* The next item
`ULTRAP`
 is true if the two considered genes have diverged after a recent duplication (ultraparalogs).

* The next item
`GENE2`
 is the second gene of the pair.

* The last item
`FSCORE`
is a prospective score, tending to estimate the functional conservation between the two genes under consideration. It is initialized at 1 (perfect conservation), and is multiplied by a fixed factor for each type of event separating the two genes, and a factor weighted by the total evolutionary distance.

NB: genes that are neither orthologous nor ultraparalogous are simply paralogous.